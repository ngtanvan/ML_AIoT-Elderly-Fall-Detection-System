# An Toàn AI - Hệ thống Cảnh báo Đột quỵ & Té ngã (Fall Detection System)

![System Overview](https://img.shields.io/badge/Status-Active-brightgreen)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![React](https://img.shields.io/badge/React-Vite-61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688)
![YOLO](https://img.shields.io/badge/YOLO-v8n-yellow)

Đây là đồ án môn học **Xây dựng và Triển khai Hệ thống Học máy Ứng dụng** (Đại học Khoa học Tự nhiên, ĐHQG-HCM). 
Dự án nhằm xây dựng một hệ thống **Thị giác máy tính (Computer Vision)** có khả năng tự động giám sát và phát hiện sự cố đột quỵ hoặc té ngã thông qua camera giám sát trong thời gian thực, đồng thời tự động gửi cảnh báo khẩn cấp cho người thân qua **Telegram**.

---

## 👨‍💻 Thành viên nhóm

| Họ và tên | MSSV | Phân công công việc |
| --- | --- | --- |
| **Nguyễn Tấn Văn** | 23127109 | Nghiên cứu kiến trúc mô hình (YOLOv8, YOLOv10, RT-DETR), Huấn luyện & Tinh chỉnh, Soạn Báo cáo Mô hình. |
| **Phan Hoàng Quang Nghị** | 23127436 | Tìm hiểu đề tài, Thu thập và Tiền xử lý dữ liệu, Soạn thảo Báo cáo Dữ liệu. |
| **Nguyễn Lê Quang** | 23127515 | Xây dựng ứng dụng Web Demo (React + FastAPI), Tích hợp Bot Telegram, Tổng hợp Slide báo cáo. |

**Giảng viên hướng dẫn:** Bùi Tiến Lên

---

## ✨ Tính năng nổi bật

1. **Nhận diện Té Ngã Thời gian thực:** Sử dụng camera giám sát liên tục luồng video để phân loại các tư thế: `Fall Detected`, `Walking`, `Sitting`.
2. **Cơ chế Cảnh báo Thông minh:** Loại bỏ báo động giả bằng cách đếm thời gian (State Machine):
   - `< 1s`: Giai đoạn xác nhận.
   - `1s - 5s`: Cảnh báo chờ (màu vàng).
   - `> 5s`: Báo động đỏ, gửi trực tiếp hình ảnh sự cố qua Telegram người thân.
3. **Quản lý qua Web Dashboard:** 
   - Xem livestream từ camera.
   - Quản lý lịch sử cảnh báo ngã (Hình ảnh hiện trường, thời gian).
   - Xác thực an toàn (JWT, Hash Password, Quên mật khẩu qua mã OTP gửi tới Telegram).
4. **Telegram Bot Tích hợp:** Bot đa năng vừa nhận cảnh báo khẩn cấp, vừa hỗ trợ gửi mã OTP để đặt lại mật khẩu.

---

## 🛠️ Công nghệ sử dụng

### 1. Học máy (Machine Learning)
- **Kiến trúc:** One-stage Object Detection
- **Mô hình thử nghiệm:** YOLOv8n, YOLOv10n, RT-DETR
- **Mô hình được chọn:** **YOLOv8n** (Đạt Recall `0.861` và mAP@50 `0.854`, cân bằng tốt nhất giữa độ chính xác và tốc độ).
- **Thư viện:** Ultralytics, OpenCV, NumPy.

### 2. Backend (Server)
- **Framework:** FastAPI
- **Real-time:** Socket.IO, Asyncio
- **Cơ sở dữ liệu:** SQLite
- **Xác thực:** JWT (JSON Web Tokens), Passlib (Bcrypt)
- **Cảnh báo:** Python-Telegram-Bot, Requests

### 3. Frontend (Client)
- **Framework:** React + Vite
- **UI Library:** Ant Design (AntD)
- **Trạng thái & HTTP:** Axios, Socket.IO-client

---

## 📁 Cấu trúc thư mục

```text
ML-Final-Project/
├── data/                       # Chứa dữ liệu (raw & processed), file cấu hình data.yaml
│   ├── eda.ipynb               # Phân tích khám phá dữ liệu (EDA)
│   ├── refactor.ipynb          # Script tái cấu trúc dữ liệu, tạo thư mục
│   └── test.ipynb              # Script đánh giá và tiền xử lý
├── documents/                  # Các báo cáo LaTeX (.tex, .pdf)
│   ├── ML_model_report/
│   └── ML_final_report/
├── model/                      # Trọng số mô hình đã train (best.pt, yolov8n.pt)
└── fall-detection-system/      # Mã nguồn chính của Hệ thống Web & Bot
    ├── backend/                # API Server (FastAPI) & Telegram Bot
    │   ├── app/                # Core logic, API, Services (detector, camera, notifier)
    │   ├── alert_images/       # Thư mục lưu hình ảnh cảnh báo
    │   ├── bot_listener.py     # Script chạy Bot Telegram
    │   └── requirements.txt    
    └── frontend/               # Web Application (ReactJS)
        ├── src/                # Components, Pages, Services
        └── package.json        
```

---

## 🚀 Hướng dẫn Cài đặt & Khởi chạy

### Bước 1: Yêu cầu hệ thống
- Python >= 3.9
- Node.js >= 16.x
- Webcam (Hoặc thay bằng URL RTSP Camera nếu có).

### Bước 2: Khởi chạy Backend & Telegram Bot

1. Mở terminal, di chuyển vào thư mục backend:
   ```bash
   cd fall-detection-system/backend
   ```
2. Tạo môi trường ảo và cài đặt thư viện:
   ```bash
   python -m venv venv
   source venv/Scripts/activate      # Trên Windows
   pip install -r requirements.txt
   ```
3. Tạo file `.env` tại `fall-detection-system/backend/` và thêm token Telegram:
   ```env
   TELEGRAM_TOKEN=your_telegram_bot_token_here
   ```
4. Khởi chạy API Server (FastAPI):
   ```bash
   python app/main.py
   # API sẽ chạy tại http://localhost:8000
   ```
5. Khởi chạy Bot Listener (Mở 1 terminal khác cùng thư mục `backend`):
   ```bash
   python bot_listener.py
   ```

### Bước 3: Khởi chạy Frontend

1. Mở terminal mới, di chuyển vào thư mục frontend:
   ```bash
   cd fall-detection-system/frontend
   ```
2. Cài đặt các gói phụ thuộc (Dependencies):
   ```bash
   npm install
   ```
3. Chạy môi trường phát triển:
   ```bash
   npm run dev
   # Ứng dụng sẽ mở tại http://localhost:5173
   ```

---

## 📱 Hướng dẫn Sử dụng Bot Telegram

1. Lên Telegram, tìm kiếm Bot mà bạn đã cung cấp Token (Ví dụ: `@canhbaodotquy_us_bot`).
2. Gõ lệnh `/start` để xem hướng dẫn.
3. Để liên kết tài khoản Web của bạn với Telegram (để nhận cảnh báo và OTP), gõ:
   ```
   /login <tên_đăng_nhập> <mật_khẩu>
   ```
   *Bot sẽ tự động xóa tin nhắn chứa mật khẩu của bạn để bảo mật.*
4. Sau khi kết nối thành công, mỗi khi hệ thống phát hiện hành vi NGÃ > 5 giây, Bot sẽ gửi tin nhắn kèm hình ảnh sự cố.

---

## 📊 Tóm tắt Kết quả Thực nghiệm

| Mô hình | Precision | Recall | mAP@50 | Tốc độ | Đặc điểm nổi bật |
| --- | --- | --- | --- | --- | --- |
| **YOLOv8n** | 0.774 | **0.861** | **0.854** | Nhanh | **Cân bằng nhất**, tỷ lệ bỏ sót thấp, ít báo động giả. |
| YOLOv10n | 0.799 | 0.707 | 0.804 | **Rất nhanh** | Không NMS, tuy nhiên tỷ lệ báo động giả trên lớp Nền lên tới 91%. |
| RT-DETR(L) | 0.730 | 0.811 | 0.781 | Chậm | Mô hình nặng, không đạt hiệu quả trên dữ liệu hiện tại do overfitting. |

**Kết luận:** YOLOv8n được chọn làm mô hình chính thức triển khai vào hệ thống `fall-detection-system`.

---

## 📜 Giấy phép
Dự án này là tài sản trí tuệ thuộc về nhóm sinh viên thực hiện tại trường Đại học Khoa học Tự nhiên, ĐHQG-HCM, phục vụ cho mục đích học tập và nghiên cứu.
