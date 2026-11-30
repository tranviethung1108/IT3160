# Phân loại cảm xúc tiếng Việt trên UIT-VSFC

Bộ sáu notebook cho dự án phân loại phản hồi sinh viên thành **tiêu cực, trung tính, tích cực**. Ba baseline gồm TF-IDF + Logistic Regression, LSTM, BiLSTM; mô hình mở rộng là PhoBERT.

## Các notebook

| File | Nội dung | Thiết bị đề xuất |
|---|---|---|
| [01_du_lieu_va_tien_xu_ly.ipynb](01_du_lieu_va_tien_xu_ly.ipynb) | Tải dữ liệu, kiểm tra, chuẩn hóa và lưu CSV | CPU |
| [02_logistic_regression.ipynb](02_logistic_regression.ipynb) | TF-IDF, huấn luyện, tối ưu, đánh giá và lưu LR | CPU |
| [03_lstm.ipynb](03_lstm.ipynb) | Chuẩn bị đầu vào, huấn luyện và đánh giá LSTM | GPU T4 |
| [04_bilstm.ipynb](04_bilstm.ipynb) | Chuẩn bị đầu vào, huấn luyện và đánh giá BiLSTM | GPU T4 |
| [05_phobert.ipynb](05_phobert.ipynb) | Tách từ VnCoreNLP, fine-tune và đánh giá PhoBERT | GPU T4 |
| [06_danh_gia_va_so_sanh.ipynb](06_danh_gia_va_so_sanh.ipynb) | Đối chiếu bốn mô hình và bài báo, vẽ biểu đồ | CPU |

## Cách chạy trên Google Colab

1. Đưa thư mục này lên GitHub. Mở từng file bằng Colab: **File → Open notebook → GitHub**, rồi chọn repository và notebook.
2. Chạy notebook **01** từ trên xuống dưới. Cho phép kết nối Drive; dữ liệu được lưu vào `/content/drive/MyDrive/Emo classification/data/{train,val,test}.csv`.
3. Mở **02–05** trong những phiên chạy riêng. Mỗi notebook tự nạp thư viện và dữ liệu từ Drive. Với **03–05**, chọn **Runtime → Change runtime type → T4 GPU** trước khi chạy. BiLSTM không cần huấn luyện LSTM trước.
4. Mở **06** để xem hoặc tạo lại biểu đồ từ các kết quả đã xác minh. Notebook này không cần tải trọng số hay chạy lại huấn luyện.

Các notebook nhắm tới Colab vì mã gốc dùng `google.colab.drive` và đường dẫn `/content`. Nếu tài khoản Drive dùng thư mục khác, đổi đường dẫn tương ứng trong notebook. Bước nhập câu LR ở cuối dùng vòng lặp tương tác; gõ `exit` để kết thúc và cho thao tác **Run all** hoàn tất.

## Dữ liệu và đầu ra

- Giữ nguyên phân chia UIT-VSFC: **11.426 Train / 1.583 Validation / 3.166 Test**. Tokenizer/TF-IDF chỉ học từ Train, chọn mô hình bằng Validation.
- CSV dùng chung nằm trong `Emo classification/data` trên Drive. Bước lưu dữ liệu ở notebook 01 đã được chuyển từ ổ tạm Colab sang Drive để các phiên chạy sau đọc được.
- LR lưu pipeline trong `Emo classification/models/logistic_regression` và kết quả trong `Emo classification/results/logistic_regression`.
- LSTM/BiLSTM lưu tại `Emo classification/experiments/rnn_thong_nhat_v1/seed_42/`, gồm `models` và `results`.
- PhoBERT tạo thư mục `Emo classification/experiments/phobert_v1/seed_42/run_<mã>/` cho mỗi lần chạy.
- Notebook 06 lưu bảng và biểu đồ trong `Emo classification/evaluation`.

LSTM và BiLSTM giữ cùng cấu hình, quy trình tách từ, cách học Tokenizer và trọng số lớp. Notebook BiLSTM có bản sao hai ô chuẩn bị từ LSTM để chạy độc lập; các biến vẫn giữ tên gốc nhằm hạn chế thay đổi. Khi đổi cấu hình thí nghiệm, cần cập nhật cả hai notebook nếu muốn tiếp tục so sánh theo cùng cấu hình.

## Kết quả đang trình bày

| Mô hình | Accuracy (%) | Macro F1 (%) | Weighted F1 (%) |
|---|---:|---:|---:|
| TF-IDF + Logistic Regression | 88,28 | 73,18 | 88,33 |
| LSTM | 87,56 | 73,41 | 87,99 |
| BiLSTM | 88,28 | 73,60 | 88,41 |
| PhoBERT | 94,22 | 83,77 | 93,90 |

Output được giữ từ notebook nguồn để người đọc GitHub xem kết quả sẵn. Các ô được thêm hoặc thay đường dẫn không có output mới. Việc tách file không huấn luyện lại mô hình. Nếu thực nghiệm lại với kết quả khác, cập nhật cả `COMPARISON_RECORDS`, bảng Markdown và nhận xét trong notebook 06; các giá trị hiện tại là kết quả đã ghi nhận, không tự đọc lại từ checkpoint.

Phần “Average F1” 87,94% của MaxEnt trong bài báo được đối chiếu theo Weighted F1; Macro F1 của bài báo chỉ là giá trị suy ra xấp xỉ từ F1 từng lớp. Chênh lệch điểm không chứng minh tái lập cùng quy trình thí nghiệm. Phần benchmark 6.8 đã được bỏ theo phạm vi dự án hiện tại.

## Nguồn

- [Notebook Colab của dự án](https://colab.research.google.com/drive/1p5FNN0vs_s0257yRE7eq2SEtpZafOcT5?usp=sharing).
- [UIT-VSFC trên Kaggle](https://www.kaggle.com/datasets/lenhat543/uit-vsfc), nguồn tải đang dùng trong mã gốc.
- Nguyen và cộng sự (2018), *UIT-VSFC: Vietnamese Students’ Feedback Corpus for Sentiment Analysis*, KSE 2018, tr. 19–24.

Thư mục này chỉ chứa notebook và hướng dẫn; trọng số mô hình và dữ liệu vẫn được đọc/lưu trên Drive. Giữ số mục 1–6 của notebook gốc để đối chiếu với báo cáo. `split_manifest.json` ghi nhận notebook nguồn và các ô được tách.
