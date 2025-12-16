# BTL ML Project

Dự án này triển khai các mô hình học máy để phân tích và dự đoán dữ liệu trong bài toán CAFA6, bao gồm MLP, CNN1D, Mmseqs2, Seq2GO và mô hình kết hợp đa mô hình.

## Yêu cầu hệ thống
- Python 3.x
- Jupyter Notebook
- Các thư viện cần thiết: numpy, pandas, scikit-learn, tensorflow/keras, etc. (cài đặt qua pip nếu cần)

## Hướng dẫn chạy

Chạy các file theo thứ tự sau để đảm bảo dữ liệu được xử lý đúng cách:

1. **Chạy mlp.ipynb**: Triển khai mô hình MLP.
2. **Chạy predict-mmseqs.ipynb**: Dự đoán sử dụng Mmseqs2.
3. **Chạy cnn1d.ipynb**: Triển khai mô hình CNN1D.
4. **Chạy post-processing(cnn1d+seq2go).ipynb**: Xử lý hậu kỳ cho CNN1D và Seq2Go.
5. **Chạy post-processing(mlp+mmseqs).ipynb**: Xử lý hậu kỳ cho MLP và Mmseqs2.
6. **Chạy multi-model.ipynb**: Kết hợp 4 mô hình để đưa ra kết quả cuối cùng.

Để chạy từng notebook, mở file trong Jupyter Notebook hoặc VS Code, và thực thi các cell theo thứ tự.

## Lưu ý
- Đảm bảo dữ liệu đầu vào được chuẩn bị trước khi chạy.
- Kiểm tra các đường dẫn file và tham số trong code nếu cần điều chỉnh.

## Cấu hình tham số và đường dẫn