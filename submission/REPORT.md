# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Thị Hải Yến (cá nhân) · Máy: Colab T4 · Adapter: live (tự train)
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenThiHaiYen-2A202603567-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1AngvQ5tJ3kCUGLwXj8u3UMSUlSIPsz9Q?usp=sharing (thư mục Lab21: adapter `n21-lora/` và GGUF `n21-f16`, `n21-Q8_0`, `n21-Q4_K_M`) · Notebook: https://colab.research.google.com/drive/1xcrPcTb6Enk8bFB0UYWpTwViqDxS1cuR?usp=sharing · Công cụ AI đã dùng: Claude Code (kiểm tra bài nộp, hỗ trợ viết §1, §4, §5)

## 1 · Mask audit
Ở mode decision chỉ 37/1194 token (3,1%) được tính loss: lệnh `<tool_call>` cuối của dòng cùng `<|im_end|>`, để model học cả quyết định lẫn lúc dừng. System prompt, câu hỏi người dùng, các lượt trước và tool result đều bị loại; tool result là dữ liệu môi trường trả về, nếu tính loss model sẽ học bịa observation thay vì gọi tool. Prompt lúc inference là prefix của text training (True), còn render cả trajectory chỉ đúng prefix 1/4 lượt, nên mỗi quyết định được tách thành một dòng train.


## 2 · Train
Config: r=16, α=32, target all-linear (q,k,v,o,gate,up,down), lr 2e-4, 1 epoch, fp16 trên Colab T4 · rows: 1040 (từ 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng; tách theo task_id, task dev không vào train) · thời gian: 11.8 phút. Trainable params 10,092,544 / 606,142,464 (1.67%).
Loss giảm từ 0.65 xuống ~0.01 chỉ sau 30/130 step và dao động quanh 0.002–0.03 đến cuối (train_loss trung bình 0.059). Loss thấp chỉ cho thấy model tái tạo được lệnh gọi tool của expert khi có context đúng (teacher forcing), trên định dạng JSON rất khuôn mẫu; nó không đo được việc model tự làm đúng cả chuỗi quyết định trên task dev chưa thấy, nên chúng tôi không dùng loss để kết luận mà dựa vào bước 3.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few (4 ví dụ) | 0.35 | 11072 |
| adapted | zero | 0.95 | 3038 |
| regression: contract còn lại (sql, few) | base → adapted | 0.20 → 0.30 | |

Kết luận: Trên contract A (tool-call), adapter LoRA r=16 thắng rõ prompt mạnh nhất của base: pass^3 0.95 (19/20 task đạt cả 3 lượt; pass^1 0.98) so với 0.35, dù chỉ dùng prompt zero-shot. Token / task giải được giảm khoảng 3.6 lần (3038 so với 11072), vì prompt ngắn hơn (1034 so với 1920 token mỗi call) và gần như không có lượt hỏng. Trên contract B (SQL, không train) không thấy regression: pass^3 0.20 → 0.30, format 0.63 → 0.95. Mức +0.10 chỉ tương đương 2/20 task nên chúng tôi không kết luận adapter cải thiện SQL. Cái giá phải trả: thời gian train (11.8 phút trên T4) và một adapter cần quản lý thêm; model mới chỉ được chứng minh trên task cùng phân phối với dữ liệu train.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 |
| n21-f16.gguf | 1198.2 | 1.00 |
| n21-Q8_0.gguf | 639.4 | 1.00 |
| n21-Q4_K_M.gguf | 396.7 | 0.95 |

Export không làm mất điểm: cả ba file GGUF chạy lại trên cùng dev task IDs với k = 3 đều đạt pass^3 ≥ 0.95 và format 1.00; Q4_K_M nhỏ hơn f16 khoảng 3 lần mà vẫn bằng điểm HF. Chat template nằm trong GGUF (`template_in_gguf: true`). f16 và Q8_0 cao hơn HF (1.00 so với 0.95) chỉ chênh 1/20 task, nên chúng tôi coi đó là dao động do sampling chứ không phải export làm model tốt hơn.

## 5 · Điều chúng tôi chưa chắc
- Dev slice chỉ 20 task, k = 3: mỗi task tương ứng 0.05 pass^k, nên chênh lệch 0.05–0.10 (regression SQL +0.10, f16/Q8_0 so với HF +0.05) nằm trong vùng nhiễu.
- Chỉ train một seed với một config (r=16, lr 2e-4); chưa biết kết quả ổn định đến đâu khi đổi seed hoặc hyperparameter.
- Dev task cùng phân phối với dữ liệu train (cùng thế giới LogiX, cùng kiểu yêu cầu), nên 0.95 chưa nói lên khả năng tổng quát sang tool hay miền khác.
- Run HF chạy trên Colab T4, run GGUF chạy qua llama.cpp; khác backend và cách sampling có thể góp phần vào khác biệt nhỏ giữa các file.
- Regression chỉ đo một contract (SQL, few-shot); các năng lực khác của base model (hội thoại chung, ngôn ngữ) chưa được đo.
