# 🚗 I-94 Traffic Analysis Project

## 📊 Tổng Quan Dự Án

Dự án phân tích dữ liệu giao thông (Exploratory Data Analysis – EDA) nhằm **xác định những yếu tố gây ra tình trạng giao thông đông đúc** trên tuyến cao tốc **Interstate 94 (I-94)** tại Hoa Kỳ.

**Mục tiêu chính:** Xác định được những chỉ báo (indicators) giúp dự đoán khi nào giao thông có khả năng quá tải cao, từ đó hỗ trợ việc lập kế hoạch và ra quyết định cho các cơ quan quản lý giao thông.

## 🎯 Mục Tiêu Phân Tích

- ✅ Làm sạch và xử lý dữ liệu giao thông thô
- ✅ Phân tích các yếu tố ảnh hưởng đến mật độ giao thông
- ✅ Xác định các mẫu hình (patterns) trong dữ liệu:
  - Theo thời gian (giờ trong ngày, ngày trong tuần, tháng, mùa)
  - Theo điều kiện thời tiết (nhiệt độ, mưa, tuyết, mây)
  - Theo các ngày lễ
- ✅ Xây dựng insights và khuyến nghị cho việc quản lý giao thông

## 📁 Cấu Trúc Dự Án

```
I94_Traffic_Analysis/
│
├── data/
│   ├── raw/                          # Dữ liệu gốc
│   │   └── Metro_Interstate_Traffic_Volume.csv
│   └── processed/                    # Dữ liệu đã xử lý
│       └── traffic_cleaned_2024.csv
│
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb       # Notebook làm sạch dữ liệu
│   └── 02_EDA_Analysis.ipynb        # Notebook phân tích EDA
│
├── images/                           # Hình ảnh biểu đồ và visualizations
│
├── requirements.txt                  # Các thư viện Python cần thiết
└── README.md                         # Tài liệu dự án
```

## 📊 Về Dữ Liệu

### Nguồn Dữ Liệu
Dữ liệu giao thông trên cao tốc I-94 bao gồm thông tin về:

### Các Trường Dữ Liệu
- **date_time**: Thời gian ghi nhận (timestamp)
- **traffic_volume**: Số lượng phương tiện (chỉ số chính cần phân tích)
- **temp**: Nhiệt độ (Kelvin)
- **rain_1h**: Lượng mưa trong 1 giờ qua (mm)
- **snow_1h**: Lượng tuyết trong 1 giờ qua (mm)
- **clouds_all**: Độ phủ mây (%)
- **weather_main**: Loại thời tiết chính (Clouds, Clear, Rain, etc.)
- **weather_description**: Mô tả chi tiết thời tiết
- **holiday**: Ngày lễ (nếu có)

### Quy Trình Xử Lý Dữ Liệu
1. **Làm sạch dữ liệu**:
   - Loại bỏ các giá trị nhiệt độ = 0 (dữ liệu bất thường)
   - Xử lý giá trị thiếu (missing values)
   - Loại bỏ dữ liệu trùng lặp
   - Chuyển đổi định dạng thời gian

2. **Phân nhóm dữ liệu**:
   - **Ban ngày vs Ban đêm**: 7h-19h (ngày), 19h-7h (đêm)
   - **Mùa**: Mùa hè (tháng 4-9), Mùa đông (tháng 10-3)
   - **Ngày trong tuần**: Ngày thường vs Cuối tuần

## 🔧 Cài Đặt và Sử Dụng

### Yêu Cầu Hệ Thống
- Python 3.8+
- Jupyter Notebook hoặc JupyterLab

### Cài Đặt Package

1. **Clone repository**:
```bash
git clone <repository-url>
cd I94_Traffic_Analysis
```

2. **Cài đặt các thư viện cần thiết**:
```bash
pip install -r requirements.txt
```

3. **Khởi chạy Jupyter Notebook**:
```bash
jupyter notebook
```

### Thứ Tự Thực Hiện

1. **Bước 1 - Data Cleaning**: 
   - Mở và chạy `notebooks/01_Data_Cleaning.ipynb`
   - Notebook này sẽ xử lý dữ liệu thô và tạo file clean data

2. **Bước 2 - EDA Analysis**:
   - Mở và chạy `notebooks/02_EDA_Analysis.ipynb`
   - Phân tích dữ liệu đã được làm sạch và tạo các biểu đồ

## 📈 Kết Quả Chính

### Các Insights Quan Trọng

1. **Theo Thời Gian**:
   - Giao thông đông nhất vào giờ cao điểm (7-9h sáng, 16-18h chiều)
   - Lượng giao thông giảm đáng kể vào ban đêm
   - Chênh lệch rõ rệt giữa ngày thường và cuối tuần

2. **Theo Thời Tiết**:
   - Điều kiện thời tiết xấu (mưa, tuyết) ảnh hưởng đến mật độ giao thông
   - Nhiệt độ có tương quan với lượng phương tiện

3. **Theo Mùa**:
   - Sự khác biệt giữa mùa hè và mùa đông
   - Ảnh hưởng của các ngày lễ đến lưu lượng giao thông

### Chỉ Báo Dự Đoán Tắc Nghẽn

Các yếu tố chính giúp dự đoán giao thông đông:
- ⏰ Giờ trong ngày (7-9h, 16-18h)
- 📅 Ngày trong tuần (thứ 2-6)
- 🌦️ Điều kiện thời tiết tốt
- 📆 Không phải ngày lễ

## 🛠️ Công Nghệ Sử Dụng

- **Python 3.x**: Ngôn ngữ lập trình chính
- **Pandas**: Xử lý và phân tích dữ liệu
- **Matplotlib**: Tạo biểu đồ và visualization
- **Seaborn**: Visualization nâng cao
- **Jupyter Notebook**: Môi trường phát triển tương tác

## 📝 Tác Giả

Dự án được phát triển như một phần của phân tích dữ liệu giao thông để hiểu rõ hơn về các yếu tố ảnh hưởng đến tình trạng tắc nghẽn trên cao tốc I-94.

## 📄 Giấy Phép

Dự án này được phát hành dưới giấy phép MIT License. Xem file `LICENSE` để biết thêm chi tiết.

## 🙏 Đóng Góp

Mọi đóng góp đều được chào đón! Vui lòng:
1. Fork repository
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên branch (`git push origin feature/AmazingFeature`)
5. Mở Pull Request

## 📧 Liên Hệ

Nếu có bất kỳ câu hỏi hoặc đề xuất nào, vui lòng tạo issue trong repository này.

---

**⚠️ Lưu Ý**: Dự án này chỉ sử dụng cho mục đích học tập và nghiên cứu. Dữ liệu có thể không phản ánh đầy đủ tình hình giao thông hiện tại.
