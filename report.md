# Báo cáo Day 17 — MNIST

Mọi lượt phân loại dùng 55.000 ảnh train, 5.000 ảnh validation, 2 epoch trên CPU. Cấu hình được chọn bằng validation; các số test dưới đây chỉ dùng để báo cáo. Độ lệch chuẩn là độ lệch chuẩn mẫu qua ba seed.

## 1. MLP và CNN

MLP thô có 50.890 tham số, `val_acc` trung bình **95,23 ± 0,41%** và `test_acc` trung bình 95,83%. CNN gốc `w8-flatten` có 9.098 tham số (ít hơn 5,59 lần), `val_acc` **98,09 ± 0,12%** và `test_acc` 98,47%. CNN dùng cùng kernel ở mọi vị trí ảnh, nên học được nét chữ cục bộ với ít trọng số hơn; MLP phải học riêng trọng số cho từng pixel đầu vào.

## 2. Xáo pixel và dịch ảnh

Ở seed 0, MLP đạt `val_acc` 94,82% trên ảnh gốc và 95,28% khi cùng một hoán vị pixel được áp dụng cho train, val và test. CNN giảm từ **98,18% xuống 94,56%**. Hoán vị cố định vẫn giữ thông tin từng pixel nên MLP gần như không đổi; nó phá các vùng lân cận 3×3 mà convolution sử dụng. CNN gốc seed 0 giảm từ `val_acc` 98,18% xuống `val_shift4` 61,40% khi ảnh val dịch phải 4 pixel. Điều này cho thấy pooling và dùng chung kernel chưa đủ để mô hình bất biến hoàn toàn với dịch ảnh.

## 3. Thử cải tiến ở seed 0

| Model, cấu hình | val_acc | val_shift4 | Tham số | p95 (ms) | Train (s) |
|---|---:|---:|---:|---:|---:|
| CNN `w8-flatten` (mốc) | 98,18% | 61,40% | 9.098 | 0,539 | 38,5 |
| CNN `w8-flatten-aug2` | 97,96% | **90,64%** | 9.098 | 0,613 | 35,6 |
| CNN `w8-flatten-bn` | 98,16% | 64,16% | 9.146 | 0,793 | 39,1 |
| LSTM `default` | 96,98% | 49,82% | 24.714 | 0,575 | 11,6 |

Augmentation dịch độc lập từng ảnh train tối đa 2 pixel giúp CNN nhận dạng ảnh dịch 4 pixel tốt hơn nhiều, dù `val_acc` giảm 0,22 điểm phần trăm. BatchNorm chỉ cải thiện nhẹ `val_shift4` và thêm chi phí. LSTM đọc ảnh theo 28 hàng, train nhanh hơn CNN trên máy này nhưng độ chính xác và độ chịu dịch đều thấp hơn. Các số thời gian phụ thuộc máy và có dao động giữa lượt đo.

## 4. Cấu hình chọn và giới hạn

Ngưỡng chọn ở seed 0 là `val_acc` ≥ 98,18% − 0,50 điểm = **97,68%**. CNN augmentation đạt 97,96%, qua ngưỡng, và có `val_shift4` cao nhất trong các cấu hình đã thử. Chọn **CNN `w8-flatten-aug2`** và chạy lại seed 1, 2.

Qua ba seed, cấu hình chọn đạt `val_acc` **97,98 ± 0,07%**, `val_shift4` **89,75 ± 1,38%**, `test_acc` trung bình **98,51%**, và `shift4_acc` trên test trung bình **91,17%**. CNN gốc tương ứng đạt 98,09 ± 0,12%, 60,33 ± 1,40%, 98,47% và 62,82%. Chênh lệch `val_acc` nhỏ; lợi ích chính là độ chịu dịch. Rủi ro còn lại: dữ liệu chỉ gồm chữ số MNIST, nên các kiểu chữ, nhiễu, xoay hoặc ảnh chụp thực tế khác phân phối chưa được kiểm chứng.
