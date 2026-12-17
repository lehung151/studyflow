# 🌊 StudyFlow VN — Không Gian Học Tập & Kỷ Luật Thực Tế

> **“Làm được, phải làm được, chắc chắn làm được.”**

**StudyFlow VN** là ứng dụng web hỗ trợ học tập và xây dựng kỷ luật hàng ngày dành cho sinh viên Việt Nam, đồng bộ dữ liệu đám mây qua **Supabase** và chạy trực tiếp từ một tệp `index.html` duy nhất (dễ dàng triển khai trên GitHub Pages, Vercel hoặc Netlify).

---

## ✨ Tính năng nổi bật

- **⏱️ Bàn học & Pomodoro Khoa Học:**
  - Đồng hồ đếm ngược SVG trực quan với các nhịp `50/10`, `25/5`, `45/15`.
  - **Strict Lock Mode:** Cảnh báo khi rời tab quá 15 giây và yêu cầu lý do khi dừng giữa phiên.
  - **Zen Focus Mode & Brain Dump:** Không gian tối toàn màn hình kèm ghi chú nhanh.
  - **Bộ trộn âm thanh không gian:** Tiếng mưa rơi / Brown Noise tạo bằng Web Audio API (chạy offline) và trình phát YouTube Lo-fi.
- **📋 Kế hoạch & Đếm ngược kỳ thi:**
  - Quản lý danh sách nhiệm vụ theo mức năng lượng, tự động dời việc chưa xong sang ngày mai và xuất lịch chuẩn `.ICS`.
- **📚 Công Cụ Học Tập & AI:**
  - Đọc và trích xuất văn bản từ tệp `.PDF` / `.TXT` bằng **PDF.js**, tạo trắc nghiệm ôn tập và Flashcard tức thì.
  - **Luyện giảng Feynman & Điểm mù kiến thức:** Tự giải thích bằng chữ hoặc giọng nói, chấm độ mạch lạc và theo dõi điểm mù cần vá.
  - **Mô phỏng GPA:** Tính điểm thi cuối kỳ tối thiểu cần đạt theo trọng số quá trình.
- **🔥 Nhóm Học Tập & Phòng Call Video:**
  - Hệ thống chuỗi kỷ luật mở rộng vô hạn + lá chắn bảo vệ tuần.
  - Kiểm tra Mic/Camera/Chia sẻ màn hình trực tiếp và kết nối **Call Video nhóm qua Jitsi Meet**.
- **📈 Bảng Nhiệt 365 Ngày & Thẻ Thành Tích PNG:**
  - Heatmap 365 ngày, biểu đồ 14 ngày gần nhất (Chart.js) và xuất thẻ thành tích đồ họa `1200×630` định dạng `.png`.
- **☁️ Đồng Bộ Supabase & Quản Trị Viên:**
  - Đồng bộ tự động qua bảng `studyflow_store` trên Supabase, hỗ trợ sao lưu/khôi phục `.json` và trang Quản trị viên (kiểm toán, phiếu hỗ trợ, điều hành hệ thống).

---

## 🚀 Cách chạy & Triển khai (Deploy)

### 1. Chạy trên GitHub Pages
1. Đưa tệp `index.html` và `README.md` lên nhánh `main` của repository GitHub.
2. Vào **Settings → Pages → Build and deployment**: chọn Source là **Deploy from a branch**, Branch là `main` (`/ (root)`).
3. Lưu lại và truy cập đường dẫn GitHub Pages của bạn.

### 2. Chạy thử trên máy cá nhân (Local)
Mở trực tiếp `index.html` bằng trình duyệt hoặc chạy một web server tĩnh bất kỳ tại thư mục dự án:

```bash
python -m http.server 8080
```

Sau đó mở trình duyệt tại `http://localhost:8080`.
