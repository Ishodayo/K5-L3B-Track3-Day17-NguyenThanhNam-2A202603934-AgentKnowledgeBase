# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Nguyễn Thành Nam · **MSSV:** 2A202603934 · **Provider / model:** `LLM_PROVIDER=openai` (endpoint OpenAI-compatible của Gemini), `MODEL_STRONG=gemini-3.5-flash`, `MODEL_FAST=gemini-3.1-flash-lite` · Giá (USD/1M token vào/ra): strong 1.50/9.00, fast 0.25/1.50.

## 0. Đọc repo (mục 0.1)

1. **Công bằng:** mọi hệ thống gọi chung `llm.chat()` và `generate()`/`ANSWER_SYSTEM` với cùng model theo tầng, chỉ khác ngữ cảnh. Cache hit vẫn cộng `calls`, token và **latency gốc**, nên chạy lại không bị báo rẻ hơn hay nhanh hơn thật. **Token song song:** `Usage` nằm trong `threading.local` và được reset theo từng câu; `llm.imap` `_merge` bộ đếm của từng worker (có `_lock`) vào bộ đếm của thread cha, nên chi phí index được tính đủ.
2. **Metadata:** `url, title, section, prev, next, links, symbols` (+ `slug`, `markdown`). `links`/`next` dùng cho `follow_links` (Part 3) và `LINKS_TO`/`NEXT` (Part 5); `section` dùng cho `IN_SECTION` và lọc near-duplicate (Part 4); `symbols` dùng cho `MENTIONS`/`MEMBER_OF` (Part 5).
3. **Loại câu:** single_hop 13, multi_hop 4, cross_component 3, aggregation 2, conflict 1 (q11), unanswerable 2 (q24, q25). **Dự đoán:** flat thua ở multi_hop/cross_component (cần ≥ 2 trang), conflict (chỉ thấy một phía) và aggregation.

## 1. Khám phá corpus

| Section | timeline-js | timeline-react | examples | features | installing | basics | best-practices | integrations | about | graph-nexus | site |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Số trang | 24 | 21 | 13 | 12 | 10 | 8 | 7 | 6 | 5 | 3 | 1 |

Dài nhất / ngắn nhất: `timeline-js-api` 41 246 ký tự / `examples-teammessages` 105 ký tự (tổng ≈ 111 K token) · Cặp gần trùng (Jaccard shingle-5 ≥ 0.5): **17**, trong đó 16 cặp `timeline-js` ↔ `timeline-react` · Top symbol: `Chart.load` (12 trang), `Chart.layout` (10), `Chart.foreground` (8); chỉ 34/110 trang có symbol.

Nhận xét: khoảng 30% số trang là bản sao JS/React, nên top-k dễ bị hai bản gần giống nhau chiếm chỗ. Riêng cặp `migration` chỉ giống nhau 0.32, và đó là gold của q14. 9/23 câu có gold cần 2–3 trang (q11 cần 3). Độ dài trang lệch khoảng 400 lần; `graph-nexus-api` là hub (37 trang link tới).

## 2. Chunking, BM25, flat RAG

BM25 top-6; ô = số trang gold tìm được / tổng gold, r = hạng chunk gold đầu tiên. `fixed`: 499 chunk; `heading`: 808 chunk (trung vị 386 ký tự).

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| q06 (multi_hop) | self-links, graph-centrality | 2/2, r2 | 2/2, **r1** |
| q09 (cross_component) | map-mode, combos | 1/2, r2 | 1/2, **r1** |
| q10 3D + map mode | map-mode, 3d-view | 1/2, r3 | 1/2, **r1** |
| q11 PDF (conflict) | pdf-export, security, third-party-libraries | 2/3, r2 | **3/3**, r1 |
| q13 (single_hop) | timeline-js-migration | 1/1, r2 | 1/1, **r1** |
| q07 / q18 | graph-centrality / deprecation + upgrading | **r1** / 1/2 **r2** | r2 / 1/2 r4 |
| **23 câu có gold** | | recall 0.92 · MRR 0.86 | recall 0.93 · MRR **0.95** |

Recall ngang nhau; `heading` thắng ở thứ hạng và ở độ phủ q11. **Breadcrumb** đưa tên trang và tên mục vào mọi chunk: chunk `PDF Export > Dependencies` chỉ có câu "None. The PDF writer is built in…", nếu không có breadcrumb thì không khớp được "PDF". Bỏ breadcrumb làm MRR giảm 0.95 → 0.89 (q10: r1 → r5). **Tokenizer** tách `GraphNexus.webGLSupport` thành `webglsupport`/`web`/`gl`/`support`: truy vấn "web gl support function" vẫn tìm đúng trang WebGL, còn tokenizer thường trả về 3 trang sai. Tuy vậy, trên 25 câu ngôn ngữ tự nhiên, tokenizer thường có recall nhỉnh hơn (0.96 so với 0.93, chỉ khác ở q10).

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q01 (dừng ngay bước 1) | 1 | search → `answer` | judge: đủ (21/25 câu như vậy) |
| q07 (phải `follow_links`) | 3 | search → `follow_links(graph-centrality)` +1 → `open_page(graph-centrality)` +1 → `answer` | judge: đủ sau khi đọc cả trang |
| q24 (unanswerable) | 3 | search → search ×3 ("commercial license pricing", đổi cách viết) +2, +3, +0 | kẹt → "The documentation does not cover this." |

| Trung bình/câu | Lời gọi LLM | Token vào / ra | Thời gian LLM | Chi phí | Recall |
|---|---|---|---|---|---|
| flat | 1.00 | 1 057 / 77 | 2.0 s | $0.00228 | 0.93 |
| agentic | 2.32 | 2 170 / 127 | 2.9 s | $0.00230 | 0.92 |

Agentic gọi LLM gấp 2.32 lần và chậm hơn 45%, nhưng **chi phí gần bằng flat** (+1%): judge chạy trên model fast (rẻ hơn 6 lần), còn search ban đầu chỉ lấy 4 chunk. Agentic **không tăng recall** vì judge quá tự tin: báo đủ ở q09, q10, q18 khi mới có 1/2 trang gold, và ở q11 chỉ có 2/3 trang (flat có 3/3).

## 4. Compiled wiki

- 110 trang → 22 bài, 16 trang `timeline-react-*` được gộp vào bản JS. Mỗi gạch đầu dòng có nguồn `[slug]`. `_lint.md` có **15 dòng CONFLICT**. Mâu thuẫn "không phụ thuộc thư viện ngoài" và "cần Leaflet/PDFKit" lặp lại ở 6 chủ đề; 2 dòng là báo nhầm (`map-mode`, `layouts`).
- **Mâu thuẫn PDF** (`export.md`): `CONFLICT: PDF export requires no external dependencies [graph-nexus-features-pdf-export] vs PDF export requires the PDFKit library [graph-nexus-integrations-third-party-libraries]`. **Kiểm chứng trên trang gốc:** `features-pdf-export` mục *Dependencies*: "None. The PDF writer is built into Nexus…"; `integrations-third-party-libraries`: "PDF export uses PDFKit and can also use SVG-to-PDFKit"; `about-security`: "Using PDF chart export requires importing PDFKit…". Mâu thuẫn có thật.
- Chi phí index: **132 lời gọi** (110 notes fast + 22 compile strong), 188 709 token vào / 45 428 token ra, **≈ $0.37**. `out/index_costs.json` chỉ ghi phần compile ($0.30), vì notes được dùng lại từ `page_notes.json`.

## 5. Knowledge graph

Graph đầy đủ: **779 node / 3 421 cạnh** (`--no-llm`: 398 / 1 398). Chi phí index: 110 lời gọi strong, **≈ $0.68**.

| Lớp | Node | Cạnh |
|---|---|---|
| (a) deterministic | Page 110, Section 11, Symbol 266, Object 11 | MENTIONS 434, LINKS_TO 347, MEMBER_OF 256, IN_SECTION 110, NEXT 95 |
| (b) LLM | Option 121, Feature 82, Method 48, Component 32, Library 30, Value 27, Event 26, Mode 15 | PART_OF 236, CONFIGURED_BY 173, REQUIRES 88, DEFAULT_IS 52, ALTERNATIVE_TO 47, IGNORES 32, INCOMPATIBLE_WITH 24, REPLACED_BY 20 |
| (c) derived | — | MENTIONED_IN 841, RELATED 666 (chỉ có lớp (a) thì 156) |

- **Triple bị loại:** 683 triple được đề xuất, sai ontology **11 (1.6%)**, sai evidence **0 (0%)**. 0% không có nghĩa là đúng hết: `evidence_ok` chỉ kiểm tra câu trích *có trong trang*, không kiểm tra câu đó *chứng minh được quan hệ*.
- **3 triple hữu ích:** `3D view -INCOMPATIBLE_WITH-> map mode` (trả lời thẳng q10); `PDF export -REQUIRES-> PDFKit` (third-party-libraries, security: một phía của q11); `bind -REPLACED_BY-> chart.on` (kiến thức "API cũ → mới").
- **Triple sai lọt lưới:** `click -REPLACED_BY-> key-down`, evidence "overview | --- | Removed. Use the click event…". Thực ra *sự kiện `overview` bị bỏ và được thay bằng `click`*: model đọc sai một dòng bảng, nhưng câu trích là nguyên văn nên lọt. Lỗi tương tự: `pdfkit.standalone.cjs -REQUIRES-> PDF export` bị ngược chiều; thực thể vô nghĩa `e`, `w`, `t` lấy từ tên trường viết tắt.

## 6. GraphRAG

- **q11:** seed = `ent:pdf export`, `ent:library`, `ent:nexus` (hai seed sau là nhiễu) + 3 trang BM25. Subgraph 236 node / 570 cạnh chạm tới **đủ 3 trang gold**, nhưng ngữ cảnh (6 trang xếp theo số fact trích dẫn) chỉ giữ pdf-export và security; **third-party-libraries bị rơi** dù là seed. Top-6 của flat có đủ 3/3. **Cả hai đều trả lời một phía** ("cần PDFKit"). Lý do: ontology chỉ có quan hệ khẳng định, nên "Dependencies: None" không thành triple nào, và đoạn văn chọn từ trang pdf-export là phần *Introduction*. Wiki bắt được mâu thuẫn vì notes dạng câu giữ được "needs no dependency".
- **Bỏ hub cut-off** (`HUB_DEGREE` 40 → ∞, 25 câu): subgraph trung bình tăng từ 251 lên 455 node và từ 666 lên 1 430 cạnh (đi xuyên `api-signatures` bậc 200, `graph-nexus-api` 128). Nhưng ngữ cảnh chỉ đổi ở 3/25 câu, số token giữ khoảng 2 750 (bị chặn bởi `MAX_FACTS`/`MAX_PAGES`), recall không đổi (0.84), q11 cho cùng câu trả lời. Hub cut-off ở đây chủ yếu tiết kiệm thời gian duyệt graph.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 30% | 0% | 2.30 | 1.0 | 41 / 111 | 0.0011 | 0 |
| flat | 94% | 93% | 1.99 | 1.0 | 1057 / 77 | 0.0023 | 0 |
| agentic | 94% | 92% | 2.92 | 2.3 | 2170 / 127 | 0.0023 | 0 |
| wiki | 64% | 92% | 1.55 | 1.0 | 2127 / 54 | 0.0037 | 0 |
| graph | 86% | 86% | 1.75 | 1.0 | 3012 / 68 | 0.0051 | 0 |
| hybrid | **96%** | **98%** | 1.71 | 1.0 | 3182 / 73 | 0.0054 | 0 |

| Theo loại (n) | closed_book | flat | agentic | wiki | graph | hybrid |
|---|---|---|---|---|---|---|
| single_hop (13) | 27% | **100%** | 96% | 58% | 92% | **100%** |
| multi_hop (4) | 25% | 88% | 88% | 62% | 88% | **100%** |
| cross_component (3) | 67% | **100%** | **100%** | 67% | 67% | **100%** |
| aggregation (2) | 25% | 75% | **100%** | 50% | 75% | 75% |
| conflict (1) | 0% | 50% | 50% | **100%** | 50% | 50% |
| unanswerable (2) | 25% | **100%** | **100%** | **100%** | **100%** | **100%** |

1. **Thắng theo loại câu.** single_hop: flat và hybrid (đáp án nằm trong 1 trang). multi_hop: hybrid. Ví dụ q18: hybrid nêu đủ "major release + 6 tháng báo trước + major ra mỗi năm" (1.0), flat thiếu ý thứ ba (0.5). aggregation: agentic, vì ở q07 nó đọc cả trang graph-centrality nên nêu đủ 3 độ đo, còn flat bỏ sót betweenness (0.5). conflict: chỉ wiki được 1.0 ở q11, nhờ dòng `CONFLICT:` biên dịch sẵn. unanswerable: mọi hệ có retrieval đều từ chối đúng, còn closed_book bịa giá license (q24). **So với dự đoán:** flat không thua ở multi_hop/cross_component (88–100%), chỉ thua ở conflict. **Bonus:** nhóm multi_hop + cross_component + conflict (8 câu): hybrid 94% so với flat 88% (+6 điểm %), **chưa đạt** ngưỡng +15.
2. **Recall không giải thích được accuracy ở wiki:** recall 92% nhưng accuracy 64%. Ở q03, q08, q15, wiki trả lời "does not cover" dù recall = 1.0, vì chi tiết bị rơi khi ghi chú ≤ 10 fact/trang ("1500 world units" của q15 không có trong `page_notes.json`), hoặc có trong wiki nhưng BM25 trên bài wiki không lấy ra được (q08: "1.3.4" có trong `map-mode.md`). Graph ở q14: recall 0.5 nhưng trả lời "not covered". Hybrid khớp nhất (recall 98%, accuracy 96%).
3. **Điểm hoà vốn:** hoà vốn khi `N × (cost_flat − cost_X) = index_X`. Cost/câu của wiki ($0.0037), graph ($0.0051) và hybrid ($0.0054) đều **cao hơn** flat ($0.0023), vì ngữ cảnh dài gấp 2–3 lần. Mỗi câu tốn thêm chứ không tiết kiệm, nên **không bao giờ hoà vốn**. Với 1 000 câu: flat $2.3, hybrid $5.4 + $0.68 index.
4. **Kiểm tra tay 5 câu: đồng ý với judge 3/5.** Đồng ý: flat q11 = 0.5 (chọn một phía), agentic q12 = 0.5 (thiếu cách export SVG), wiki q16 = 0.5 (thiếu cách khôi phục). Không đồng ý: closed_book q24 = 0.5, đúng luật phải là 0 vì bịa "$1,000–5,000/seat"; closed_book q10 = 1.0, nên là 0.5 (chỉ đoán "No", thiếu ý view3d bị bỏ qua). Cả hai đều **chấm dễ** cho câu trả lời dài và tự tin không có ngữ cảnh, khớp với thiên lệch ưu tiên câu dài và trôi chảy (Zheng et al. 2023). Judge cùng model với generator còn có thể ưu tiên văn phong của chính mình (Panickssery et al. 2024).
5. **Bootstrap** (1 000 lần, CI 95% của hiệu accuracy): hybrid − flat = +2 điểm % [0, +6]; agentic − flat = 0 [−6, +6]; flat − graph = +8 [0, +20]; flat − wiki = **+30 [+10, +48]**; flat − closed_book = **+64 [+50, +78]**. Chỉ hai khác biệt chắc chắn: có retrieval tốt hơn không retrieval, và flat tốt hơn wiki. Giữa flat, agentic và hybrid chưa xếp hạng được.

**Giới hạn:** 25 câu (conflict chỉ 1 câu), một lần chạy, judge cùng model với generator và chấm dễ (mục 4). **Sửa hạ tầng** `kb/llm.py` (nhánh `openai`): (1) áp sàn `LLM_MIN_MAX_TOKENS=8192`, vì token "thinking" của Gemini nằm trong `max_completion_tokens` và đã làm bài wiki bị cắt cụt (`finish_reason=length`); (2) tính token ra = tổng − prompt, vì Gemini không đưa token thinking vào `completion_tokens`; (3) thêm `LLM_REASONING_EFFORT=minimal` (có trong cache key), làm token ra giảm từ 839 xuống 173 trong lần thử. Mục 3–7 chạy với (1)+(2)+(3) trên cache sạch; riêng page notes (model fast, gần như không thinking) được tạo trước khi có (3).

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn **flat RAG (heading chunk + BM25) làm mặc định, cộng thêm một bước lint kiểu wiki để phát hiện mâu thuẫn**, vì flat đạt 94% với chi phí thấp nhất ($0.0023/câu), còn hybrid chỉ hơn +2 điểm % (CI [0, +6]) mà tốn gấp 2.3 lần mỗi câu."*

Graph/hybrid không hoà vốn về token. Chúng chỉ đáng làm khi câu hỏi đa bước chiếm tỉ lệ lớn và đã được chứng minh trên một bộ câu hỏi lớn hơn 25. Wiki không nên dùng để trả lời (64%, mất chi tiết khi nén), nhưng đáng $0.37 ở vai trò linter: tìm ra 15 mâu thuẫn, trong đó có mâu thuẫn PDF mà mọi hệ khác bỏ qua. Agentic hữu ích ở câu cần đọc cả trang (q07); nên dùng làm phương án dự phòng, với một judge khắt khe hơn model fast hiện tại.
