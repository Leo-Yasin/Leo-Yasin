# 一次成功的 PDF 解析，为什么仍然是个 bug？

[RAGFlow #24089](https://github.com/infiniflow/ragflow/pull/24089) 已合并到 [main](https://github.com/infiniflow/ragflow/commit/18cea14b44ffc0161245a09d18ca9597af8f9640)。这次改动处理了 [#23476](https://github.com/infiniflow/ragflow/issues/23476) 中的 Go 后端路由问题，也处理了模型组自动切换时可能发生的重复上传。

## 把默认模型设成 B，再选 A

同一租户有两套 PaddleOCR 部署。两套都能识别同一份 PDF，返回的文字甚至可能完全一致。只断言解析成功，测不出系统把文件发给了谁。

```json
{"parse_method": "paddleocr", "layout_recognizer": "model-a"}
```

这里有两个选择。前一个字段指定引擎，后一个字段在这个例子中指定租户模型。模型关联到具体实例，实例决定请求地址和凭据。

旧代码匹配到引擎后，就跳过了模型 ID 探测。传给 PaddleOCR 的模型引用因此变成空字符串，后续按供应商默认模型解析。选择 A 时，测试里实际解析到 B。只测默认模型恰好被选中的情况，很容易放过这个问题。

我让[显式指定的引擎和模型 ID](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_setup.go#L83-L90)一起进入[专用路由](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route.go#L186-L216)，再由[已有的模型解析逻辑](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_vision_dispatch.go#L1703-L1750)处理租户权限、启用状态和 OCR 类型。解析之后还要核对模型和实例的供应商，并检查实际驱动。

| 输入 | 回归测试检查什么 |
| --- | --- |
| 轮流选择 A、B | [两种单字段写法和显式双字段写法](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L60-L90)都保留所选 ID |
| 云端或本地驱动，选择 B | [测试服务](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L123-L139)收到 B 的测试凭据和原始 PDF 字节 |
| 其他租户的模型或不存在的模型 | [两者返回相同错误](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L141-L160)，不查询实例，也不发送 OCR 请求 |
| 只指定引擎 | [保留原有默认选择](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L92-L106) |
| 显式指定 PaddleOCR，ID 却指向 SoMark 或 OpenDataLoader | [上传前拒绝](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L188-L199)，需要将引擎和模型配置为同一类型 |

评审中还有一个容易混淆的问题。迁移数据里出现的实例 ID 能否直接当成模型 ID 使用？[用同一份 SQLite 夹具对比基线和修改版](https://github.com/infiniflow/ragflow/pull/24089#discussion_r5030571591)，两版都拒绝了这个实例 ID，也都没有发出 OCR 请求。这个 PR 没有改写存量配置。

## 服务端收完文件，再返回 503

模型组允许一次调用失败后换一个成员继续。问题在于，网关返回错误时，上游有可能已经接收文件。两个驱动都没有提交幂等键，直接切换成员可能再上传一遍。

[测试服务](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_vision_dispatch_test.go#L399-L436)先读完整个请求体并计数，再返回错误。模拟的模型组第一次选 A，第二次可以选 B。[开发过程中的对照测试](https://github.com/infiniflow/ragflow/pull/24089#discussion_r5040899905)显示，在 429 和 503 用例中，云端和本地驱动都曾出现两次上传。修复后，[28 个失败场景](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_vision_dispatch_test.go#L453-L495)每个都只解析一次成员、上传一次。这个计数只描述本地测试。

[提交逻辑](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/entity/models/paddleocr_common.go#L33-L56)用 Go 的 `httptrace.WroteHeaders` 记录请求头是否已写出。

- 写请求头前连接失败，交给原有重试策略判断。
- 写出请求头后失联、提交返回非 200 或响应体读取失败，保留原始错误并附上 `ErrPaddleOCRNoReplay`。调用方据此停止自动换成员重传。
- 云端已有任务 ID 时，[轮询或下载失败](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/entity/models/paddleocr.go#L220-L252)也不能成为重新上传的理由。

这个边界偏保守。即便某次 429 确实发生在供应商接收之前，也可能放弃一次本可成功的切换。想安全地恢复自动重提，需要供应商支持幂等键或提供可靠的任务查询接口。当前策略约束的是一次调用中的组内重传，无法保证跨调用只处理一次。

## 我会保留的两条测试习惯

当两个后端都能返回正确文本时，把请求发给谁也要写进断言。当失败可能留下外部副作用时，让模拟服务先执行副作用，再制造错误。对发送通知、创建工单这类 Agent 工具，这两个检查同样有用。
