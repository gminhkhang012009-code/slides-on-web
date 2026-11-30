# 🌿 Slides on Web – Bảo vệ môi trường không khí

Website trình chiếu bài thuyết trình được xây dựng bằng HTML, CSS và JavaScript, triển khai thông qua GitHub Pages.

## 📌 Giới thiệu

Dự án gồm giao diện mở đầu, trang lựa chọn và trang trình chiếu với chủ đề **Bảo vệ môi trường không khí**.

Mục tiêu là tạo ra một bài trình chiếu trực tuyến có giao diện đẹp, hiệu ứng chuyển trang mượt mà, nội dung dễ hiểu và hình ảnh minh họa phù hợp.

## ✨ Tính năng

- Giao diện mở đầu riêng biệt.
- Trang lựa chọn nội dung trình chiếu.
- Hệ thống trình chiếu nhiều slide.
- Hiệu ứng chuyển trang và chuyển slide.
- Hiệu ứng đồng bộ logo.
- Hỗ trợ điều hướng qua các slide.
- Hình ảnh minh họa theo chủ đề.
- Video được nhúng trực tiếp.
- Có trang thông điệp và trang cảm ơn riêng.
- Hỗ trợ giảm hiệu ứng chuyển động theo cài đặt của hệ điều hành.

## 📁 Cấu trúc dự án

```text
slides-on-web/
│
├── index.html    # Trang mở đầu
├── ui.html       # Trang lựa chọn
├── slide.html    # Nội dung trình chiếu
└── README.md     # Tài liệu dự án
```

## 🌐 Website

[Truy cập website tại đây](https://gminhkhang012009-code.github.io/slides-on-web/slide.html)

## 🛠️ Công nghệ sử dụng

- HTML5
- CSS3
- JavaScript
- GitHub Pages

---

# 📋 LỊCH SỬ CẬP NHẬT (UPDATE HISTORY)

## Version 1 – 24/11/2026

### 1. Cấu trúc dự án
- Tổ chức website thành 3 file riêng biệt: `index.html`, `ui.html` và `slide.html`.
- Phân chia nhiệm vụ từng trang để dễ quản lý và chỉnh sửa.
- Chuẩn bị cấu trúc để triển khai trên GitHub Pages.

### 2. Cải thiện hiệu ứng chuyển trang
- Bổ sung hiệu ứng chuyển trang giữa các giao diện.
- Thiết lập thời gian chuyển cảnh khoảng 420ms.
- Sử dụng View Transitions API để tạo hiệu ứng chuyển tiếp.
- Đồng bộ hiệu ứng chuyển động của logo giữa các trang.
- Bổ sung cơ chế dự phòng cho trình duyệt không hỗ trợ View Transitions API.
- Sử dụng `view-transition-name` để liên kết thành phần giữa các trang.

### 3. Tối ưu chuyển động
- Điều chỉnh cách xử lý chuyển động bằng transform.
- Sửa các vấn đề liên quan đến thời gian và nhịp chuyển cảnh.
- Bổ sung hỗ trợ `prefers-reduced-motion` để hạn chế hiệu ứng khi người dùng yêu cầu giảm chuyển động.

### 4. Cập nhật tên nhóm
- Thay đổi tên nhóm từ **Tổ 4** thành **Tổ 3**.
- Đồng bộ thông tin tên nhóm trên cả 3 file.
- Cập nhật thông tin liên quan đến logo và hiệu ứng giao diện.

### 5. Kiểm tra dự án
- Kiểm tra cú pháp các file sau khi chỉnh sửa.
- Kiểm tra cấu trúc và khả năng hoạt động của các trang.
- Chuẩn bị gói file để triển khai trên GitHub Pages.

---

## Version 2 – 30/11/2026

### 1. Làm mới nội dung trình chiếu
- Chỉnh sửa nội dung trong `slide.html`.
- Viết lại phần giải thích theo cách diễn đạt dễ hiểu hơn.
- Điều chỉnh nội dung để tránh quá giống tài liệu Canva tham khảo.
- Tập trung vào chủ đề **bảo vệ môi trường không khí**, không biến bài trình chiếu thành bài chỉ nói về ô nhiễm không khí.
- Bổ sung các ví dụ gần gũi với cuộc sống hằng ngày.

### 2. Cập nhật nội dung các slide
- Làm mới phần giới thiệu về không khí quanh chúng ta.
- Bổ sung nội dung về vai trò của không khí đối với con người, động vật và thực vật.
- Làm mới phần nói về thiên nhiên và những không gian xanh.
- Bổ sung lợi ích của việc gìn giữ bầu không khí trong lành.
- Thêm các hành động thiết thực như trồng cây, chăm sóc cây xanh, lựa chọn phương tiện thân thiện với môi trường và tiết kiệm năng lượng.
- Viết lại phần thông điệp kết thúc.

### 3. Bổ sung hình ảnh
- Thêm hình ảnh minh họa liên quan đến thiên nhiên và môi trường.
- Bổ sung hình ảnh rừng cây, không gian xanh và cây trồng.
- Thêm hình ảnh hoạt động trồng cây và các hành động xanh.
- Tổng cộng có 7 vị trí hình ảnh minh họa được bổ sung trong các slide nội dung.

### 4. Giữ lại các thành phần cũ
- Giữ nguyên danh sách thành viên.
- Giữ lại 2 video được nhúng từ phiên bản trước.
- Giữ lại hệ thống điều hướng.
- Giữ lại hiệu ứng chuyển slide.
- Giữ lại cấu trúc trình chiếu và các thành phần cần thiết khác.
- Không chỉnh sửa `index.html` và `ui.html` trong đợt cập nhật nội dung này.

### 5. Tách riêng trang cảm ơn
- Tách phần cảm ơn khỏi slide thông điệp.
- Giữ slide thông điệp thành một trang độc lập.
- Tạo slide mới dành riêng cho lời cảm ơn.
- Thiết kế nội dung cảm ơn với tiêu đề nổi bật.
- Cập nhật tổng số slide từ 10 lên 11.

---

## 📌 Thông tin phiên bản hiện tại

| Thành phần | Trạng thái |
|---|---|
| Tổng số slide | 11 |
| Video nhúng | 2 |
| Vị trí hình ảnh bổ sung | 7 |
| Trang thông điệp | Riêng |
| Trang cảm ơn | Riêng |
| Điều hướng slide | Giữ lại |
| Hiệu ứng chuyển slide | Giữ lại |
| Số file giao diện chính | 3 |

## 👥 Thực hiện

**Tổ 3**

## 💚 Thông điệp

Bảo vệ môi trường không khí bắt đầu từ những hành động nhỏ trong cuộc sống hằng ngày. Hãy cùng nhau gìn giữ không gian xanh và bầu không khí trong lành!

---

© 2026 – Slides on Web | Bảo vệ môi trường không khí.
