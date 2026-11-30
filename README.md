# Phân loại sắc thái cảm xúc phản hồi sinh viên tiếng Việt

**Dự án Nhập môn Trí tuệ nhân tạo · IT3160 · Nhóm 12 · Đại học Bách khoa Hà Nội**

Dự án xây dựng và so sánh bốn mô hình **TF-IDF + Logistic Regression, LSTM, BiLSTM và PhoBERT** trên bộ dữ liệu **UIT-VSFC**, nhằm phân loại phản hồi ngắn của sinh viên thành ba sắc thái: **tiêu cực, trung tính và tích cực**. Nhóm đồng thời xây dựng web thực nghiệm bằng Gradio để thử câu mới, dự đoán hàng loạt và đánh giá dữ liệu có nhãn.

📄 **[Đọc báo cáo đầy đủ](bao_cao_nhom12_IT3160.pdf)** · 📓 **[Xem bộ notebook](notebook_emo/)** · 🚀 **[Mở notebook tổng hợp trên Colab](https://colab.research.google.com/drive/1p5FNN0vs_s0257yRE7eq2SEtpZafOcT5?usp=sharing)**

> Đây là bài toán phân loại sắc thái (*sentiment analysis*) trong lĩnh vực giáo dục. Ba nhãn của dự án không tương ứng với các cảm xúc riêng biệt như vui, buồn, giận hoặc sợ.

## Mục tiêu

- Xây dựng quy trình từ khảo sát dữ liệu, tiền xử lý đến huấn luyện, đánh giá và lưu mô hình.
- So sánh mô hình tuyến tính, mạng nơ-ron tuần tự và mô hình ngôn ngữ tiền huấn luyện trên cùng tập Test.
- Phân tích mất cân bằng dữ liệu, đặc biệt là khả năng nhận diện lớp trung tính.
- Đối chiếu kết quả với bài báo giới thiệu UIT-VSFC và đưa mô hình vào giao diện thực nghiệm.

## Dữ liệu

**UIT-VSFC — Vietnamese Students’ Feedback Corpus** gồm **16.175 câu phản hồi tiếng Việt**. Dự án sử dụng nhãn sắc thái và giữ nguyên ba tập dữ liệu:

| Tập dữ liệu | Số câu | Vai trò |
|---|---:|---|
| Train | 11.426 | Học đặc trưng, từ vựng và huấn luyện |
| Validation | 1.583 | Chọn cấu hình và checkpoint |
| Test | 3.166 | Đánh giá cuối cùng |

Quy ước nhãn: **`0` = tiêu cực · `1` = trung tính · `2` = tích cực**.

Lớp trung tính chỉ chiếm khoảng **4,32%** toàn bộ dữ liệu. Vì vậy, nhóm sử dụng **Macro F1** làm tiêu chí chính khi lựa chọn mô hình và báo cáo thêm Accuracy, Precision, Recall, Weighted F1 cùng ma trận nhầm lẫn.

Nguồn tải dữ liệu trong notebook: [UIT-VSFC trên Kaggle](https://www.kaggle.com/datasets/lenhat543/uit-vsfc).

## Các mô hình

| Mô hình | Cách tiếp cận |
|---|---|
| **TF-IDF + Logistic Regression** | Biểu diễn văn bản bằng TF-IDF; thử 12 cấu hình để chọn mô hình theo Validation Macro F1. |
| **LSTM** | Học biểu diễn tuần tự từ văn bản đã tách từ và mã hóa thành chuỗi số. |
| **BiLSTM** | Học chuỗi theo hai chiều; dùng cấu hình đầu vào và huấn luyện chung với LSTM để đối chiếu. |
| **PhoBERT-base** | Tinh chỉnh mô hình tiền huấn luyện tiếng Việt; dùng VnCoreNLP để tách từ trước khi mã hóa. |

TF-IDF và Tokenizer của các baseline chỉ học từ tập Train. Mỗi mô hình sử dụng quy trình tiền xử lý tương ứng khi huấn luyện và dự đoán.

## Kết quả thực nghiệm

Kết quả trên **3.166 câu Test UIT-VSFC**, theo lần chạy **seed 42** được trình bày trong báo cáo. Các giá trị trong bảng có đơn vị **%**.

| Mô hình | Accuracy | Macro F1 | Weighted F1 | F1 trung tính |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 88,28 | 73,18 | 88,33 | 37,28 |
| LSTM | 87,56 | 73,41 | 87,99 | 38,86 |
| BiLSTM | 88,28 | 73,60 | 88,41 | 38,51 |
| **PhoBERT** | **94,22** | **83,77** | **93,90** | **59,71** |

**Nhận xét chính:**

- PhoBERT đạt điểm cao nhất trong lần chạy hiện có, nhưng nhận diện lớp trung tính vẫn là hạn chế rõ rệt.
- Ba baseline có Macro F1 gần nhau. BiLSTM nhỉnh hơn LSTM về Macro F1 nhưng chưa cải thiện F1 trung tính trong thiết lập này.
- Accuracy cao chưa phản ánh đầy đủ chất lượng ở lớp ít mẫu; cần xem thêm Macro F1 và kết quả từng lớp.
- Các kết quả chính mới có một seed cho mỗi phương án, nên chưa đủ để khẳng định những chênh lệch nhỏ luôn ổn định.

Xem [notebook đánh giá và so sánh](notebook_emo/06_danh_gia_va_so_sanh.ipynb) hoặc Chương 5 của [báo cáo](bao_cao_nhom12_IT3160.pdf) để theo dõi ma trận nhầm lẫn, các câu dự đoán sai và phần đối chiếu nghiên cứu gốc. Khi đối chiếu, cần phân biệt Macro F1 với F1 “Average” trong bài báo và lưu ý khác biệt về thiết lập thực nghiệm.

## Cấu trúc repository

```text
IT3160/
├── README.md
├── bao_cao_nhom12_IT3160.pdf
└── notebook_emo/
    ├── README.md
    ├── 01_du_lieu_va_tien_xu_ly.ipynb
    ├── 02_logistic_regression.ipynb
    ├── 03_lstm.ipynb
    ├── 04_bilstm.ipynb
    ├── 05_phobert.ipynb
    ├── 06_danh_gia_va_so_sanh.ipynb
    └── split_manifest.json
```

## Xem và chạy notebook

Bạn có thể đọc notebook trực tiếp trên GitHub để xem các output đã lưu, hoặc mở bằng Google Colab qua các liên kết dưới đây.

| Phần | Nội dung | Mở trên Colab |
|---|---|---|
| [01 — Dữ liệu và tiền xử lý](notebook_emo/01_du_lieu_va_tien_xu_ly.ipynb) | Tải dữ liệu, kiểm tra phân bố nhãn, chuẩn hóa và lưu CSV | [Mở notebook](https://colab.research.google.com/github/tranviethung1108/IT3160/blob/main/notebook_emo/01_du_lieu_va_tien_xu_ly.ipynb) |
| [02 — Logistic Regression](notebook_emo/02_logistic_regression.ipynb) | TF-IDF, tối ưu cấu hình, đánh giá và lưu mô hình | [Mở notebook](https://colab.research.google.com/github/tranviethung1108/IT3160/blob/main/notebook_emo/02_logistic_regression.ipynb) |
| [03 — LSTM](notebook_emo/03_lstm.ipynb) | Mã hóa chuỗi, huấn luyện, đánh giá và dự đoán | [Mở notebook](https://colab.research.google.com/github/tranviethung1108/IT3160/blob/main/notebook_emo/03_lstm.ipynb) |
| [04 — BiLSTM](notebook_emo/04_bilstm.ipynb) | Huấn luyện mạng hai chiều và phân tích kết quả | [Mở notebook](https://colab.research.google.com/github/tranviethung1108/IT3160/blob/main/notebook_emo/04_bilstm.ipynb) |
| [05 — PhoBERT](notebook_emo/05_phobert.ipynb) | Tách từ, fine-tuning và đánh giá PhoBERT-base | [Mở notebook](https://colab.research.google.com/github/tranviethung1108/IT3160/blob/main/notebook_emo/05_phobert.ipynb) |
| [06 — Đánh giá và so sánh](notebook_emo/06_danh_gia_va_so_sanh.ipynb) | Tổng hợp kết quả bốn mô hình, vẽ biểu đồ và đối chiếu bài báo | [Mở notebook](https://colab.research.google.com/github/tranviethung1108/IT3160/blob/main/notebook_emo/06_danh_gia_va_so_sanh.ipynb) |

**Để chạy lại thí nghiệm:**

1. Chạy notebook **01** và kết nối Google Drive. Dữ liệu dùng chung được lưu trong `/content/drive/MyDrive/Emo classification/data/`.
2. Chạy notebook **02–05** theo mô hình muốn thử. Các notebook mô hình có thể chạy ở phiên riêng sau khi đã chuẩn bị dữ liệu; BiLSTM không cần chạy LSTM trước.
3. Với **LSTM, BiLSTM và PhoBERT**, chọn GPU trong **Runtime → Change runtime type** nếu có sẵn. Notebook dữ liệu, LR và tổng hợp kết quả có thể dùng CPU.
4. Kiểm tra đường dẫn Drive trong notebook và điều chỉnh nếu tài khoản của bạn dùng cấu trúc thư mục khác.
5. Mở notebook **06** để xem bảng, biểu đồ từ kết quả đã ghi nhận. Khi huấn luyện lại, cần cập nhật dữ liệu tổng hợp `COMPARISON_RECORDS` để phần so sánh phản ánh lần chạy mới.

Các notebook được viết cho Colab, có sử dụng `google.colab.drive` và đường dẫn `/content`. Tại bước nhập câu tương tác của LR, gõ `exit` để kết thúc.

**Phạm vi tệp được chia sẻ:** repository hiện cung cấp báo cáo và notebook. Dữ liệu xử lý, checkpoint và tài nguyên mô hình được đọc/lưu trên Drive, không đi kèm repository. Output trong notebook là kết quả đã lưu; việc mở notebook không tự chạy lại huấn luyện.

Hướng dẫn chi tiết về đường dẫn đầu ra nằm trong [README của bộ notebook](notebook_emo/README.md).

## Web thực nghiệm Gradio

Web của dự án cung cấp ba chức năng:

1. **Thử một câu:** so sánh nhãn và xác suất của bốn mô hình trên cùng văn bản.
2. **Dự đoán CSV:** tải nhiều câu để dự đoán và tải kết quả về.
3. **Đánh giá CSV có nhãn:** tính các chỉ số và ma trận nhầm lẫn trên dữ liệu người dùng cung cấp.

Ứng dụng dùng lại checkpoint đã huấn luyện và quy trình tiền xử lý của từng mô hình. Chức năng tải dữ liệu để **huấn luyện mô hình mới** chưa được triển khai.

Mô tả và hình ảnh giao diện nằm trong **Chương 6 của [báo cáo](bao_cao_nhom12_IT3160.pdf)**. Mã nguồn web và checkpoint chưa được đưa vào repository này, nên các tệp hiện tại chưa đủ để khởi chạy web độc lập.

## Hạn chế và hướng phát triển

- Dữ liệu tập trung vào phản hồi sinh viên; chất lượng trên lĩnh vực khác cần được đánh giá bằng dữ liệu thật có nhãn.
- Câu trung tính, câu thiếu ngữ cảnh, mỉa mai hoặc vừa khen vừa chê vẫn khó phân loại.
- Xác suất đầu ra của mô hình không phải bảo đảm rằng dự đoán đúng.
- Hướng phát triển gồm chạy nhiều seed, bổ sung dữ liệu trung tính và đánh giá ngoài miền trước khi mở rộng ứng dụng.

## Nhóm thực hiện

**Nhóm 12 · Học phần IT3160 — Nhập môn Trí tuệ nhân tạo · Lớp 172887**

Giảng viên hướng dẫn: **Phạm Văn Hải**.

| STT | Thành viên |
|---|---|
| 1 | Trần Việt Hưng |
| 2 | Giang Trung Hiếu |
| 3 | Phạm Bảo Duy |
| 4 | Nguyễn Nhật Anh |
| 5 | Nguyễn Quang Việt |

## Tài liệu tham khảo

- Nguyen, K. V. và cộng sự (2018). *UIT-VSFC: Vietnamese Students’ Feedback Corpus for Sentiment Analysis*. KSE 2018, tr. 19–24. [DOI: 10.1109/KSE.2018.8573337](https://doi.org/10.1109/KSE.2018.8573337).
- Nguyen, D. Q. & Nguyen, A. T. (2020). *PhoBERT: Pre-trained language models for Vietnamese*. [Bài báo](https://aclanthology.org/2020.findings-emnlp.92/) · [Mã nguồn và hướng dẫn](https://github.com/VinAIResearch/PhoBERT).
- [Báo cáo dự án của Nhóm 12](bao_cao_nhom12_IT3160.pdf), gồm thiết lập thí nghiệm, phân tích kết quả và danh mục tài liệu tham khảo đầy đủ.
