# LAB 21 · Báo cáo (1 trang)

Nhóm: Phạm Công Dũng (cá nhân) · Máy: laptop Windows, GPU NVIDIA GTX 1650 4GB (train) + CPU i5-10300H (đánh giá) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-PhamCongDung-2A202603428-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: adapter https://huggingface.co/dungpham108/n21-lora-qwen3-0.6b-logix · GGUF (f16, Q8_0, Q4_K_M) https://huggingface.co/dungpham108/n21-qwen3-0.6b-logix-GGUF · Công cụ AI đã dùng: Claude Code (cài môi trường, chạy script, sửa lỗi chạy trên Windows/GPU 4GB; mọi số liệu lấy từ `results/`)

## 1 · Mask audit
Ở mode `decision` chỉ 37/1194 token (3.1%) mang loss: đúng khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối (row A-0002, decision 3/4). System prompt, câu user, các tool_call trước và mọi `<tool_response>` đều bị loại, vì tool result là lời của thế giới (SQLite) chứ không phải của model; train lên nó dạy model tự bịa observation. Mode `everything` tính loss trên 1194/1194 token, tín hiệu quyết định thật bị pha loãng còn ~3%. Prompt lúc inference là prefix của text train (True); render cả trajectory một lần chỉ đúng 1/4 lượt, nên phải tách mỗi quyết định thành một dòng.

## 2 · Train
Config: r=16, α=32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8 (batch 1 × accum 8), max_length 1536, seed 21 · rows: 1040 (contract tool; pool 1058 → lọc verdict 782 → khử trùng 727 trajectory → 1040 dòng quyết định; 3.1% token mang loss; 10,092,544 tham số train = 1.67%) · thời gian: 90.6 phút (tổng các đoạn chạy thành công, `train_meta.json`; tính cả 2 lần OOM phải resume thì ~110 phút thực).
Loss giảm từ 0.6412 (step 5) xuống 0.0040 (step 130), gần 0 từ step ~30. Loss gần 0 chỉ nói model chép lại được các quyết định trong train; nó không nói model đúng trên task dev chưa gặp, không nói gì về SQL (contract không train), nên không dùng loss để chọn hay đánh giá adapter: bước 3 mới trả lời.
Điều chỉnh vì máy (không đổi config LoRA): GTX 1650 nhân ma trận fp16 chậm hơn fp32 (đo ~0.17 vs ~0.79 TFLOPS) nên train ở fp32 (`N21_PRECISION=fp32`); `--sliced-logits` chỉ chạy lm_head trên vị trí mang loss (cùng công thức loss, giảm bộ nhớ); `--save-every 5` để resume sau OOM (Trainer khôi phục thứ tự dữ liệu, optimizer, RNG).

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

20 dev task đầu mỗi contract (`--limit 20`, máy chậm), temperature 0.7. Base và adapted chấm trên cùng 20 task ID, cùng k, cả hai đều chạy trên CPU fp32 (base chạy trước với `--phase base` trong lúc GPU train; `--phase adapted` kiểm lại task ID và k trước khi so).

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10878 |
| adapted | zero | 1.00 | 3052 |
| regression: contract còn lại (SQL, few) | base → adapted | 0.15 → 0.35 | |

Base zero-shot chỉ đạt 0.15 (tokens/solved 9581); few-shot (4 ví dụ) nâng lên 0.35 nhưng prompt gấp đôi (1917 vs 947 token/call). Lỗi chính của base: không gửi tin nhắn/ticket, huỷ hoặc đổi xe mà không gọi `get_shipment` trước (vi phạm luật 1).
Kết luận: trên contract A (tool-call), adapter LoRA thắng rõ prompt mạnh nhất của chính base: pass^k 0.35 → 1.00 (20/20 task đều PASS cả 3 lượt), và rẻ hơn ~3.6 lần về token / task giải được (10878 → 3052) vì không cần ví dụ trong prompt. Trên contract B (SQL, không train) không thấy regression: pass^k 0.15 → 0.35, chủ yếu do format tốt lên (0.65 → 1.00: base hay viết sai khối ```sql```); số câu sai kết quả vẫn nhiều ở cả hai bên, nên đây là cải thiện format chứ không phải adapter giỏi SQL hơn. Cái giá: một adapter riêng, ~1.5 giờ train trên GPU yếu.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

Cùng 20 task tool, k = 3, llama.cpp b12977 (bản win-cpu-x64) `llama-server --jinja`. f16 và Q8_0 không mất điểm (cùng tokens/solved 3052). Q4_K_M mất 2/20 task (pass^1 0.93; lỗi: chọn sai loại xe truck thay vì van, một lô không đổi trạng thái xe, một câu trả lời nói "đã huỷ" mà state không đổi). Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và server dùng nó với `enable_thinking=false`.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 20/60 dev task mỗi contract và k = 3: khoảng tin cậy rộng; 1.00 trên 20 task không có nghĩa là 100% trên toàn bộ dev. Một seed train, một config.
- Dev task cùng phân phối với train (cùng 6 tool, cùng 5 luật, cùng sinh từ một generator), nên 1.00 đo khả năng làm đúng dạng task này, chưa nói gì về câu hỏi lạ hơn.
- Base/adapted đo trên CPU fp32, export đo trên llama.cpp CPU: khác backend nên so sánh trước/sau export có thể lệch nhẹ do sampling khác.
- Regression SQL tăng chủ yếu nhờ format; 20 task SQL quá ít để kết luận adapter "tốt hơn" ở SQL.
- Chưa thử `--no-template-kwargs` và các thí nghiệm bonus.
