# Buổi 7 – AI hoạt động như thế nào? (Code & Data)

Bộ bài thực hành gồm 14 chương trình Python độc lập, dữ liệu mẫu và báo cáo kiểm thử.

## Cấu trúc
- `code/`: 14 script, đánh số từ `01` đến `14` theo thứ tự slide.
- `data/`: dữ liệu Iris, điểm thi và khách hàng.
- `gen_data.py`: tạo lại dữ liệu tự sinh với seed cố định.
- `requirements.txt`: thư viện cần cài.
- `REPORT.md`: kết quả chạy thử và nhận xét.

## Cài đặt
```bash
pip install -r requirements.txt
```

## Tạo dữ liệu và chạy
Trước tiên, chạy từ thư mục gốc để sinh các CSV trong `data/`:
```bash
python gen_data.py
```
Sau đó chạy các bài, ví dụ:
```bash
python code/01_linreg.py
python code/02_gradient_descent.py
```
Lần lượt chạy đến `code/14_regularization.py`.
