# LAB 21 · Báo cáo (1 trang)

> **Bản nộp đầu (23h, ngày lab).** CP1 đã xong. CP2 (train đầy đủ) đang chạy trên máy cá nhân; CP3–CP4 sẽ chạy ngay sau đó.
> Mục 2–4 dưới đây chưa có số: không có con số nào được điền trước khi `results/` có dữ liệu thật.

Nhóm: Phạm Công Dũng (cá nhân) · Máy: laptop, GPU NVIDIA GTX 1650 4GB (Windows) · Adapter: live do nhóm train (đang train)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-PhamCongDung-2A202603428-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: chưa có (sẽ cập nhật sau khi train và export xong) · Công cụ AI đã dùng: Claude Code (cài môi trường, chạy script, sửa lỗi chạy trên Windows)

## 1 · Mask audit
Ở mode `decision` chỉ 37/1194 token (3.1%) mang loss: đúng khối `<tool_call>…</tool_call><|im_end|>` của quyết định cuối. System prompt, câu user, các tool_call trước và mọi `<tool_response>` đều bị loại, vì tool result là lời của thế giới (SQLite) chứ không phải của model; train lên nó dạy model tự bịa observation. Mode `everything` tính loss trên 100% token, nên tín hiệu quyết định thật bị pha loãng.

## 2 · Train
Config: r=16, α=32, target all-linear, dropout 0.05, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8 (batch 1 × accum 8), max_length 1536, seed 21 · rows: 1040 (contract tool; pool 1058 → lọc verdict 782 → khử trùng 727 trajectory) · thời gian: đang chạy.
Ghi chú máy: trên GTX 1650 này phép nhân ma trận fp16 đo được chậm hơn fp32 (~0.17 vs ~0.79 TFLOPS), nên train ở fp32 (`N21_PRECISION=fp32`, cờ thêm vào `labkit/device.py`); config LoRA không đổi. Smoke run (32 dòng) chạy hết không lỗi.

## 3 · Base vs adapted trên cùng dev task IDs
Chưa chạy (chờ adapter). Sẽ chạy `python steps/3_compare.py --adapter adapters/n21-lora` với k = 3.

## 4 · Export
Chưa chạy. llama.cpp b12977 (bản win-cpu-x64) đã được chuẩn bị; `labkit/export.py` được bổ sung nhánh tải bản Windows.

## 5 · Điều chúng tôi chưa chắc
Máy yếu (GPU 4GB, laptop) nên mọi bước chậm; bản cuối sẽ nói rõ nếu phải dùng `--limit` cho bước 3–4. Một seed, một config.
