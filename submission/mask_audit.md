# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở mode `decision`, chỉ 37/1194 token (3.1%) mang loss: đúng một khối `<tool_call>{"name": "assign_vehicle", ...}</tool_call><|im_end|>`, tức quyết định cuối cùng của dòng, kể cả token dừng `<|im_end|>` để model học khi nào phải dừng. Toàn bộ phần còn lại bị loại khỏi loss: system prompt (luật + schema 6 tool), câu của người dùng, các tool_call ở bước trước, và nhất là các khối `<tool_response>` (template Qwen3 đặt chúng trong lượt `user`). Tool result không được tính loss vì đó là dữ liệu do thế giới (SQLite) trả về chứ không phải lời của model; nếu train lên nó, model sẽ học cách tự bịa observation (ví dụ tự viết ra danh sách xe) thay vì gọi tool rồi chờ kết quả thật. Nếu dùng mode `everything` thì 1194/1194 token (100%) mang loss, nghĩa là gradient bị chi phối bởi việc học thuộc lòng system prompt dài và các JSON kết quả tool, còn tín hiệu của quyết định thật chỉ chiếm ~3%. Ngoài ra kiểm tra prefix cho thấy render cả trajectory một lần chỉ có 1/4 lượt có prompt inference là prefix (template Qwen3 bỏ khối `<think>` rỗng ở các lượt cũ), nên tách "mỗi quyết định một dòng" là cần thiết để text lúc train khớp đúng prompt lúc inference.
