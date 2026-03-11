# Nhận Diện Gian Lận Giao Dịch Tài Chính (Financial Fraud Detection)

Dự án này sử dụng tập dữ liệu **"Fraud Detection Dataset"** (được cung cấp từ [Kaggle](https://www.kaggle.com/datasets/amanalisiddiqui/fraud-detection-dataset)) với hơn **6.3 triệu bản ghi** dữ liệu lịch sử lịch sử giao dịch. Thông qua quy trình Khai phá dữ liệu (EDA), Xử lý đặc trưng (Feature Engineering), Huấn luyện Mô hình Học máy (Machine Learning) và Triển khai Giao diện Web, dự án giúp tự động phát hiện các giao dịch đáng ngờ và cảnh báo rủi ro gian lận theo thời gian thực.

---

## 🛠️ Công Nghệ & Thư Viện Sử Dụng (Tech Stack)

Dự án được xây dựng toàn diện từ khâu phân tích dữ liệu cho đến khi triển khai thành công ứng dụng web. Dưới đây là các công cụ và thư viện được sử dụng:

### 1. Phân Tích & Xử Lý Dữ Liệu (Data Analysis & Manipulation)
* **`Pandas` & `NumPy`**: Phân tích, làm sạch dữ liệu (cleansing), xử lý NaN và tính toán ma trận thống kê.
* **`Matplotlib` & `Seaborn`**: Trực quan hóa dữ liệu (Data Visualization) để vẽ biểu đồ phân phối (distribution) và ma trận tương quan (Heatmap).

### 2. Mô Hình Học Máy & Kỹ Thuật Feature Engineering (Machine Learning)
* **`Scikit-learn`**: Xây dựng toàn bộ hệ thống Machine Learning.
  * `StandardScaler`: Chuẩn hóa các biến dạng số liệu về cùng thang đo (Scale).
  * `OneHotEncoder`: Chuyển đổi các biến phân loại (Categorical variables) sang dạng số.
  * `Pipeline`: Kết nối mượt mà từ khâu Preprocessing (tiền xử lý) thẳng đến khâu Dự đoán (Model).
  * `Logistic Regression`: Thuật toán phân loại nền tảng được chọn để huấn luyện phát hiện gian lận.
* **`Imbalanced-learn` (SMOTE)**: Kỹ thuật sinh mẫu thiểu số hoặc **Undersampling** nhằm giải quyết vấn đề dữ liệu bị mất cân bằng trầm trọng (0.13% gian lận).
* Các hàm toán học nâng cao: Sử dụng hàm **`log1p`** (Logarithmic transformation) để giảm thiểu độ lệch chuẩn của các giá trị giao dịch cực lớn.

### 3. Lưu Trữ & Triển Khai Ứng Dụng Web (Deployment)
* **`Joblib`**: Mật mã hóa (Serialize) lưu trữ mô hình và pipeline đã được train vào tệp `.pkl` để tái sử dụng.
* **`Streamlit`**: Xây dựng giao diện Web App mã nguồn mở bằng Python, cho phép trực tiếp điền thông tin và dự đoán rủi ro gian lận siêu tốc mà không cần front-end rườm rà.

---

## 📊 Phân Tích Hệ Thống & Cấu Trúc Dữ Liệu

Tập dữ liệu chứa các dạng giao dịch tài chính bao gồm:
- **CASH-IN**: Nạp tiền mặt vào tài khoản (tăng số dư).
- **CASH-OUT**: Rút tiền mặt từ merchant (giảm số dư).
- **DEBIT**: Chuyển tiền từ dịch vụ tiền di động sang tài khoản ngân hàng.
- **PAYMENT**: Thanh toán hàng hoá hoặc dịch vụ cho merchant.
- **TRANSFER**: Chuyển khoản nội bộ giữa các nền tảng tiền di động.

### � Quy Trình Thuật Toán & Kỹ Thuật Phân Tích Chuyên Sâu

#### Bước 1: Khai Phá Dữ Liệu Khám Phá (EDA - Exploratory Data Analysis)
* **Xử lý Mất Cân Bằng (Imbalanced Data)**: 
  Tỉ lệ giao dịch gian lận (`isFraud`) so với tổng giao dịch rất thấp (~0.13%). Nếu mô hình đoán **mọi giao dịch đều bình thường** thì Accuracy (Độ chính xác) cũng đã đạt 99.87%. Bài toán chuyển hướng ưu tiên dùng các kỹ thuật cân bằng dữ liệu như **SMOTE** (Synthetic Minority Over-sampling Technique) để sinh thêm dữ liệu nội suy cho lớp gian lận.
* **Phân Tích Bivariate & Trực Quan Hóa**: 
  Sử dụng Boxplot và Scatter plot để phân tích mối quan hệ giữa số tiền giao dịch (`amount`) với xác suất bị đánh dấu gian lận. Các giá trị tiền tệ lớn được thu gọn bằng phân phối chuẩn (`log1p`).
* **Khai Phá Hành Vi Bất Thường**: 
  - Đánh giá chênh lệch số dư trước và sau: nếu sai lệch theo bài toán logic số học sẽ tạo thêm Features đặc trưng mới (ví dụ: rút sạch toàn bộ quỹ thành **0đ** là dấu hiệu bị tẩu tán tài sản/hack).
  - Phân tích thời gian (`step`, mỗi step = 1 giờ): Kiểm duyệt hoạt động của bot cày tự động bằng cách xem mật độ giao dịch ban đêm.

#### Bước 2: Huấn Luyện Mô Hình ML (Training the Model)
* **Xây Lập Feature Pipeline**: 
  Dữ liệu chia Train/Test 70-30 qua Stratify nhằm bảo toàn tỷ lệ số nhãn. Sau đó thiết lập một `sklearn.pipeline.Pipeline`, đẩy dữ liệu Categorical qua `OneHotEncoder` và dữ liệu Numeric qua `StandardScaler`.
* **Logistic Regression**: 
  Mô hình dự đoán Xác suất Hồi quy Logistic được áp dụng. Nó nhận giá trị từ tiền xử lý và tìm ra biên quyết định tối ưu.
* **Ma Trận Nhầm Lẫn (Confusion Matrix - The Reality)**:
  - **Recall (Độ nhạy) đạt 94%**: Trong thực tế, hệ thống tóm được đến 94% các vụ lừa đảo diễn ra. Đây là chỉ số quan trọng nhất đối với hệ thống Security Bank.
  - **Precision (Độ chính xác) 2%**: Hàng rào cảnh báo rất chặt nên có hiện tượng phòng vệ quá mức (bắn nhầm False Positive), nhưng đảm bảo không lọt tội lừa đảo. Thay vì chạy theo chỉ số **Accuracy** ảo (94%), hệ thống tối ưu hóa **Recall**.

#### Bước 3: Triển Khai Streamlit (Web Application)
* Khởi chạy ứng dụng Web cục bộ tại thiết bị bằng `streamlit run fraud_detection.py`.
* **Tính năng App**: Người dùng điền số dư gốc (Sender), số dư thụ hưởng (Receiver), lượng tiền chuyển và hình thức giao dịch; mô hình Load file thuật toán huấn luyện sẵn (`fraud_detection_pipeline.pkl`) và phản hồi lập tức nguy cơ lừa đảo.

---

## 📁 Cấu Trúc Thư Mục Dự Án

```text
fraud-detection/
│
├── AIML Dataset.csv                  # Dữ liệu gốc Kaggle (~500MB)
├── analysis-model.ipynb              # Notebook Jupyter EDA và Training ML Pipeline
├── fraud_detection_pipeline.pkl      # File mô hình đã Export (Trained Model)
├── fraud_detection.py                # Source code giao diện ứng dụng Streamlit
└── README.md                         # Báo cáo kỹ thuật chi tiết của dự án
```

---

## ⚙️ Hướng Dẫn Cài Đặt và Chạy Ứng Dụng (Installation & Usage)

Để chạy dự án ở môi trường cục bộ, vui lòng cài đặt các Dependencies nền tảng:

**1. Khởi tạo môi trường ảo (Tùy chọn nhưng nên làm):**
```bash
python -m venv venv
# Hệ điều hành Windows
venv\Scripts\activate
# Hệ thống macOS/Linux
source venv/bin/activate
```

**2. Cài đặt các thư viện yêu cầu:**
Dự án được viết bằng Python. Cài đặt toàn bộ các packages thông qua pip:
```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn streamlit joblib
```

**3. Khởi chạy Ứng Dụng Test Web (Streamlit):**
```bash
streamlit run fraud_detection.py
```
Sau khi dòng lệnh biên dịch, trình duyệt sẽ tự động bật ứng dụng tại cổng mạng ở Local (thường là `http://localhost:8501`). Bạn có thể nhập thông tin các cuộc giao dịch mẫu để mô hình dự báo trực tiếp hệ số an toàn bằng công nghệ học máy!
