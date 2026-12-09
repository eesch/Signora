# Signora
Đồ án: AI đọc thủ ngữ

Đề tài: nhận diện bảng chữ cái Latin bằng ngôn ngữ ký hiệu bằng tay.

Tên: Signora

Slogan: Signs speak your aura




Nhận diện bảng chữ cái ngôn ngữ ký hiệu Mỹ (Signora) bằng camera, chạy hoàn toàn trên trình duyệt
(MediaPipe Hands + TensorFlow.js).

## Cấu trúc thư mục

```
Signora-ai/
├── index.html              # Khung HTML, nạp CSS/JS
├── README.md
├── css/
│   ├── base.css            # Biến màu, reset, nền, vệt sáng chuột
│   ├── navbar.css          # Thanh điều hướng + viên trạng thái
│   ├── layout.css          # main, tiêu đề mục, thẻ .card, footer
│   ├── buttons.css         # Nút bấm + công tắc
│   ├── camera.css          # Khung camera, banner, thanh thông báo
│   ├── prediction.css      # Kết quả, độ tự tin, top-3, ô văn bản
│   ├── sections.css        # Giới thiệu, hướng dẫn, "AI sai khi nào?"
│   ├── team.css            # Thẻ thành viên nhóm
│   └── responsive.css      # Media query chung (nạp cuối cùng)
├── js/
│   ├── config.js           # Hằng số: CLASSES, ngưỡng, đường dẫn model
│   ├── dom.js              # Tham chiếu phần tử DOM
│   ├── ui.js               # setStatus, setCam, showIdle, renderTop3
│   ├── sentence.js         # Văn bản ghép được: xóa / sao chép / đọc
│   ├── hand-utils.js       # handGeometry, buildFeatures
│   ├── model.js            # Tải mô hình MLP và dự đoán
│   ├── recognizer.js       # onResults: logic nhận diện mỗi khung hình
│   ├── camera.js           # Bật/tắt camera, khởi tạo MediaPipe Hands
│   └── main.js             # Điểm khởi động
├── mlp_web_model/          # (bạn tự thêm) model.json + các file .bin
└── avatars/                # (bạn tự thêm) ảnh thành viên, vd: nhan.jpg
```

## Chạy thử

Trình duyệt chỉ cho dùng camera và tải model khi trang chạy qua `https` hoặc `localhost`:

```bash
cd Signora-ai
python3 -m http.server 8000
# mở http://localhost:8000
```

## Lưu ý

- Các file JS là script thường (không phải ES module), nên thứ tự `<script>` trong `index.html` rất quan trọng.
- Thư mục `mlp_web_model/` không nằm trong bản tách này, hãy copy từ dự án cũ vào cùng cấp với `index.html`.
