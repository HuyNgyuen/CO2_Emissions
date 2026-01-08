# 🚗 Phân Tích Dữ Liệu Khí Thải CO2 Từ Phương Tiện

## 📋 Giới thiệu
Dự án phân tích dữ liệu khí thải CO2 từ các phương tiện giao thông. Sử dụng các kỹ thuật phân tích dữ liệu và Machine Learning để khám phá mối quan hệ giữa các đặc tính của xe và lượng khí thải CO2.

## 📊 Tập dữ liệu
- **Tên file**: `CO2 Emissions.csv`
- **Số lượng mẫu**: 7,385 dòng
- **Số lượng đặc trưng**: 12 cột

### Các đặc trưng chính:
| Cột | Mô tả |
|-----|-------|
| Make | Nhà sản xuất xe |
| Model | Mẫu xe |
| Vehicle Class | Loại phương tiện |
| Engine Size(L) | Kích thước động cơ (lít) |
| Cylinders | Số xy-lanh |
| Transmission | Loại hộp số |
| Fuel Type | Loại nhiên liệu |
| Fuel Consumption City (L/100 km) | Tiêu thụ nhiên liệu trong thành phố |
| Fuel Consumption Hwy (L/100 km) | Tiêu thụ nhiên liệu trên đường cao tốc |
| Fuel Consumption Comb (L/100 km) | Tiêu thụ nhiên liệu kết hợp |
| Fuel Consumption Comb (mpg) | Tiêu thụ nhiên liệu kết hợp (mpg) |
| CO2 Emissions(g/km) | Lượng khí thải CO2 (g/km) - **Biến mục tiêu** |

## 🎯 Mục tiêu
1. **Phân tích khám phá dữ liệu (EDA)**: Tìm hiểu đặc điểm của dữ liệu, phân bố và mối quan hệ giữa các biến
2. **Trực quan hóa dữ liệu**: Tạo các biểu đồ để hiểu rõ hơn về dữ liệu
3. **Xây dựng mô hình dự đoán**: Sử dụng Machine Learning để dự đoán lượng khí thải CO2

## 📈 Các biểu đồ phân tích

### 1. Phân tích nhà sản xuất
- Các nhà sản xuất xe hàng đầu chiếm 50% số xe trong tập dữ liệu
- So sánh hiệu suất nhiên liệu giữa các nhà sản xuất
- So sánh lượng khí thải CO2 giữa các nhà sản xuất

### 2. Phân tích loại phương tiện
- Phân bố các loại phương tiện
- So sánh hiệu suất nhiên liệu và khí thải CO2 giữa các loại xe
- Tỷ lệ hộp số tự động vs hộp số sàn trong từng loại xe

### 3. Phân tích loại nhiên liệu
- Loại nhiên liệu phổ biến nhất
- So sánh hiệu suất nhiên liệu và khí thải CO2 theo loại nhiên liệu

### 4. Phân tích mối tương quan
- Mối quan hệ giữa kích thước động cơ và hiệu suất nhiên liệu
- Mối quan hệ giữa khí thải CO2 và tiêu thụ nhiên liệu
- Ma trận tương quan (Heatmap) giữa các biến số

## 🤖 Mô hình Machine Learning

### Các mô hình được sử dụng:
| Mô hình | Mô tả |
|---------|-------|
| **Linear Regression** | Hồi quy tuyến tính |
| **Random Forest Regressor** | Rừng ngẫu nhiên |
| **Decision Tree Regressor** | Cây quyết định |

### Các chỉ số đánh giá:
- **R² Score**: Hệ số xác định (càng gần 1 càng tốt)
- **MAE (Mean Absolute Error)**: Sai số tuyệt đối trung bình
- **RMSE (Root Mean Squared Error)**: Căn bậc hai sai số bình phương trung bình

## 🛠️ Yêu cầu cài đặt

### Thư viện Python:
```bash
pip install pandas matplotlib seaborn scikit-learn numpy
```

### Danh sách thư viện:
- `pandas` - Xử lý và phân tích dữ liệu
- `matplotlib` - Trực quan hóa dữ liệu
- `seaborn` - Trực quan hóa thống kê
- `scikit-learn` - Machine Learning
- `numpy` - Tính toán số học

## 🚀 Hướng dẫn chạy

1. **Clone dự án về máy**

2. **Cài đặt các thư viện cần thiết:**
   ```bash
   pip install pandas matplotlib seaborn scikit-learn numpy
   ```

3. **Chạy file Python:**
   ```bash
   python CO2_Emissions.py
   ```

4. **Kết quả:**
   - Các biểu đồ sẽ được hiển thị lần lượt (đóng từng cửa sổ để xem biểu đồ tiếp theo)
   - Kết quả đánh giá mô hình sẽ được in ra console
   - File `random_forest_regressor_predictions.csv` chứa kết quả dự đoán tốt nhất

## 📁 Cấu trúc thư mục
```
CO2_Emissions/
├── CO2 Emissions.csv                          # Tập dữ liệu
├── CO2_Emissions.py                           # Code Python chính
├── random_forest_regressor_predictions.csv    # Kết quả dự đoán
├── ppt.pptx                                   # File PowerPoint
├── Đồ án.pdf                                  # Tài liệu đồ án
└── README.md                                  # File hướng dẫn này
```

## 📊 Kết quả dự kiến

Sau khi chạy code, bạn sẽ nhận được:
1. **13+ biểu đồ trực quan** phân tích các khía cạnh khác nhau của dữ liệu
2. **Đánh giá 3 mô hình Machine Learning** với các chỉ số R², MAE, RMSE
3. **Biểu đồ so sánh** giá trị thực tế vs dự đoán cho từng mô hình
4. **File CSV** chứa kết quả dự đoán tốt nhất (Random Forest)

## 👨‍💻 Tác giả
- **Sinh viên**: Nguyễn Đỗ Huy
- **Trường**: Đại học Sài Gòn (SGU)
- **Môn học**: Phân tích dữ liệu
- **Học kỳ**: HK II

## 📝 Ghi chú
- Code sử dụng `random_state=42` để đảm bảo kết quả có thể tái tạo
- Tỷ lệ chia dữ liệu: 80% training, 20% testing
- Biến mục tiêu: `CO2 Emissions(g/km)`
