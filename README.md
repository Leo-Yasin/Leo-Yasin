# Yasin Liu

I build AI agents that search documents and call tools. I write regression tests for bugs that can hide behind a successful response.

### RAGFlow · [PaddleOCR model routing in Go](https://github.com/infiniflow/ragflow/pull/24089) · Merged

A PDF could parse successfully on the wrong OCR instance. I traced the selection back to a dropped model ID, kept tenant access checks in the request path, and verified which credentials reached the OCR server.

I also changed how the drivers handle an ambiguous upload. In [28 simulated failure cases](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_vision_dispatch_test.go#L453-L495), the test server received the PDF once per case, even when it read the file and then returned a 503.

[Read the regression tests](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L60-L185) · [中文技术笔记 · 一次成功的 PDF 解析，为什么仍然是个 bug？](https://github.com/Leo-Yasin/Leo-Yasin/blob/main/ragflow-paddleocr.md)

### LlamaIndex · Proposed Python changes

- [Async query tools · #25138](https://github.com/run-llama/llama_index/pull/25138) — Consume streaming responses on the caller’s event loop and keep the original response available for source attribution.
- [Multimodal tools · #25123](https://github.com/run-llama/llama_index/pull/25123) — Preserve images and captions in their original order when a tool returns its result directly to the user.

### Team project · [Review rating prediction](https://github.com/Leo-Yasin/comp5434-project/tree/main/task2)

We combined title embeddings with review text and investigated why scores changed across inference environments. The [comparison code](https://github.com/Leo-Yasin/comp5434-project/blob/main/task2/title10.py#L115-L133) measures how differences in embeddings affect the final prediction.
