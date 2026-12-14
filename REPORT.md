# Báo cáo kiểm thử – Buổi 7

Đã chạy thử 14 chương trình Python trong môi trường kiểm thử. Cả 14 script đều kết thúc với mã thoát 0.

| Script | Kết quả chính |
|---|---|
| 01 Linear Regression | RMSE 0.71; R² 0.897 |
| 02 Gradient Descent | MSE giảm từ 30.053 xuống khoảng 0.652 |
| 03 Logistic Regression | Accuracy 0.867; P(đậu khi học 6 giờ) 0.976 |
| 04 k-NN tự cài đặt | Accuracy 0.978 |
| 05 Decision Tree | Accuracy 0.933 |
| 06 K-means tự cài đặt | Hội tụ sau 8 vòng; kích thước cụm 50, 60, 40 |
| 07 Q-learning | Tìm được chính sách đi đến trạng thái đích G |
| 08 Perceptron | AND 1.00; OR 1.00; XOR 0.50 |
| 09 Forward/Backward | Tính được đầu ra, loss và gradient |
| 10 MLP tự cài đặt | Loss khoảng 0.0006; dự đoán XOR gần [0,1,1,0] |
| 11 Make Moons | Logistic 0.908; k-NN 0.950; Tree 0.908; MLP 0.942 |
| 12 Digits | 1.797 mẫu, 64 đặc trưng, 10 lớp; accuracy 0.976 |
| 13 Convolution | Ảnh 8×8 tạo feature map 6×6 |
| 14 Regularization | Accuracy test: không điều chuẩn 0.850; weight decay 0.858; early stopping 0.800 |

Kết quả có thể chênh lệch nhẹ theo phiên bản thư viện/môi trường. Chạy `python gen_data.py` tại thư mục gốc trước khi chạy các bài cần CSV.
