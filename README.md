# Yasin Liu

### RAGFlow · [Preserving search terms that start with `user`](https://github.com/infiniflow/ragflow/pull/24538) · Merged

Searching for `user_id` sent `_id` to the retrieval service. The Go adapter treated any leading `user` as a chat role, even when it was part of the query.

I made the role marker require a colon. The [13 regression cases](https://github.com/infiniflow/ragflow/blob/df5bdae8a5caee09263db87bc28ff8810cd68377/internal/agent/tool/retrieval_nlp_test.go#L245-L265) cover ordinary search terms, both `:` and `：`, and Unicode whitespace around the delimiter.

### RAGFlow · [Routing PDFs to the selected MonkeyOCR instance](https://github.com/infiniflow/ragflow/pull/24212) · Merged

I used two local HTTP servers to reproduce a routing bug. Selecting one MonkeyOCR instance in the parser settings could send the PDF to the other server.

I carried the selected model ID from the React form through the Go dispatcher. The [regression tests](https://github.com/infiniflow/ragflow/blob/4105cee2a5dc0a1a7aa36ad23fcfc6e1be0374da/internal/ingestion/component/pdf_parser_model_test.go#L329-L418) check that a missing, disabled or inaccessible model stops the request before the PDF leaves the application.

### RAGFlow · [Keeping images with their table rows](https://github.com/infiniflow/ragflow/pull/24387) · Merged

I fixed a Go parser bug that could pair one row’s text with another row’s image. The parser counted rows inside nested HTML tables when locating images, even though it folded the nested text into the outer cell.

I made images inherit that cell’s coordinates and added a [regression test for three image positions](https://github.com/infiniflow/ragflow/blob/eeff7515af8c85eee69bdc068b3a9f2fa4d3fb47/internal/parser/parser/html_media_test.go#L194-L235). In a separate local test, splitting a table into two chunks swapped their images before the fix. Afterward, each chunk kept its own image.

### RAGFlow · [OvisOCR3 for PDFs and images](https://github.com/infiniflow/ragflow/pull/24184) · Merged

I connected RAGFlow’s model selector to a Go OCR driver. When a user requests just page 2 of a PDF, the extracted text and tables still point to page 2 in the original document.

In a local test with a two-page inventory report, OvisOCR3 returned only the items on the requested page. The [regression tests](https://github.com/infiniflow/ragflow/blob/6daeed7154240598f1c9b3f14b110b99628ee91f/internal/ingestion/component/ovisocr3_dispatch_test.go#L35-L116) also check that nine invalid selections, including a model belonging to another tenant, send zero requests to the OCR server.

### RAGFlow · [PaddleOCR model routing in Go](https://github.com/infiniflow/ragflow/pull/24089) · Merged

A PDF could parse successfully on the wrong OCR instance. I traced the selection back to a dropped model ID, kept tenant access checks in the request path, and verified which credentials reached the OCR server.

I also changed how the drivers handle an ambiguous upload. In [28 simulated failure cases](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_vision_dispatch_test.go#L453-L495), the test server received the PDF once per case, even when it read the file and then returned a 503.

[Read the regression tests](https://github.com/infiniflow/ragflow/blob/18cea14b44ffc0161245a09d18ca9597af8f9640/internal/ingestion/component/pdf_backend_route_test.go#L60-L185) · [中文技术笔记 · 一次成功的 PDF 解析，为什么仍然是个 bug？](https://github.com/Leo-Yasin/Leo-Yasin/blob/main/ragflow-paddleocr.md)

### Team project · [Review rating prediction](https://github.com/Leo-Yasin/comp5434-project/tree/main/task2)

We combined title embeddings with review text and investigated why scores changed across inference environments. The [comparison code](https://github.com/Leo-Yasin/comp5434-project/blob/main/task2/title10.py#L115-L133) measures how differences in embeddings affect the final prediction.
