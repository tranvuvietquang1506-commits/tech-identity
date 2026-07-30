# Tech Identity — Personal Portfolio & TechGear Store

> **Báo cáo đồ án Thiết kế Giao diện Web (Front-end Development)**  
> **Trường:** Viện Đào tạo Quốc tế NIIE — Trường Đại học Nguyễn Tất Thành  
> **Họ và tên sinh viên:** Trần Vũ Việt Quang  
> **Mã số sinh viên (MSSV):** 2400002814  

---

## 📌 1. Giới thiệu tổng quan Dự án

**Tech Identity** là dự án giao diện Web Front-end theo chuẩn thiết kế High-Fidelity, đáp ứng phong cách **Modern Minimalist**, **Glassmorphism** và cấu trúc **Bento Grid** hiện đại.

Dự án vừa là trang **Portfolio cá nhân** thể hiện năng lực lập trình web của sinh viên Công nghệ thông tin, vừa tích hợp cửa hàng **TechGear Store** với giao diện gọn gàng, hỗ trợ chọn sản phẩm và bật **Modal Đặt hàng nhanh (`⚡ Mua ngay`)** linh hoạt.

---

## 🌐 2. Cấu trúc Giao diện & Tính năng Nổi bật

1. **Trang Portfolio Cá nhân (`index.html`)**
   - **Thông tin sinh viên**: Trần Vũ Việt Quang (NIIE - ĐH Nguyễn Tất Thành - MSSV: `2400002814`).
   - **Màn hình chờ Preloader**: Khởi tạo mượt mà khi tải trang.
   - **Top Hero Section**: Chân dung thực tế, hiệu ứng gõ chữ Typewriter, 4 thẻ kỹ năng nổi (`HTML5`, `JavaScript`, `CSS3`, `Figma`) bay xung quanh avatar.
   - **Giới thiệu & Thống kê Bento**: 4 thẻ thông số ấn tượng (`🚀 03+`, `⚡ 08+`, `📅 01+`, `💪 100%`) và định hướng phát triển.
   - **Bảng kỹ năng chuyên môn**: Tích hợp các thanh Progress Bar tương tác.
   - **Học vấn & Lộ trình**: Cấu trúc Timeline theo từng năm học (2024 – 2028).
   - **Tech Store Spotlight & Form liên hệ**: Cung cấp thông tin kết nối và gửi thông điệp với thông báo Toast tự động.

2. **Trang Cửa hàng TechGear Store (`shop.html`)**
   - **Header & Navigation Sticky**: Menu hít chặt đầu trang, đồng bộ hoàn toàn link chuyển trang với trang Portfolio (`Giới thiệu`, `Kỹ năng`, `Học vấn`, `Tech Store`, `Liên hệ`).
   - **Hero Shop Banner**: Thẻ Banner Typographic Gradient tối giản, nổi bật tiêu đề cửa hàng.
   - **Bộ danh mục sản phẩm**: Lọc sản phẩm theo danh mục (`Laptop`, `Bàn phím`, `Chuột`, `Tai nghe`, `Màn hình`, `SSD`).
   - **Lưới 6 sản phẩm tiêu biểu**: Mỗi danh mục 1 sản phẩm chính hãng với hình ảnh Studio đơn giản, chân thực (*Keychron K8 Pro, Logitech G Pro X Superlight, HyperX Cloud III, ASUS TUF Gaming 27", Laptop ROG Zephyrus G14, SSD Samsung 990 Pro 1TB*).
   - **Modal Đặt hàng nhanh (`⚡ Mua ngay`)**: Nhấp nút **`⚡ Mua ngay`** ở bất kỳ sản phẩm nào để mở Modal nhập thông tin khách hàng (Họ tên, Số điện thoại, Địa chỉ, Phương thức thanh toán), tự động hiển thị Toast đặt hàng thành công và cập nhật giỏ hàng.
   - **Chế độ Sáng / Tối (Light & Dark Theme)**: Chuyển đổi giao diện Sáng / Tối linh hoạt với độ tương phản cao.

---

## 🛠️ 3. Công nghệ & Thư viện Sử dụng

- **HTML5 Semantic**: Cấu trúc ngữ nghĩa chuẩn SEO & Accessibility.
- **Bootstrap 5.3**: Grid System, Utilities, Modal System, Offcanvas Drawer.
- **Bootstrap Icons**: Bộ icon phẳng đồng bộ.
- **CSS3 Custom (Design System)**: 
  - CSS Variables hỗ trợ 2 chế độ Dark / Light Theme.
  - Glassmorphism hiệu ứng mờ kính `backdrop-filter: blur(20px)`.
  - Tối ưu Responsive vừa vặn khung hình từ Desktop đến Mobile (1400px down to 390px).
- **JavaScript Pure (ES6+)**:
  - Checkout & Quick View Modal Controller (tự động cập nhật tên, giá, ảnh sản phẩm vào modal).
  - Preloader controller & Sticky Navigation.
  - Dark / Light Theme Switcher lưu trạng thái vào `localStorage`.
  - Dynamic Typewriter Effect & Counter Animations.
  - Cart Badge Counter & Toast Notifications.
- **Google Fonts**: `Manrope` (Headings) & `Inter` (Body).

---

## 📂 4. Cấu trúc Thư mục Dự án

```
tech-identity/
├── index.html                  # Trang 1: Portfolio cá nhân
├── shop.html                   # Trang 2: Cửa hàng TechGear Store (Tích hợp Modal Mua ngay)
├── product.html                # Trang 3: Bảng xem chi tiết sản phẩm mẫu
├── README.md                   # Báo cáo chi tiết đồ án & MSSV
│
├── css/
│   ├── style.css               # Design system, biến CSS, layout chính & components
│   ├── animations.css          # Keyframes, floating motion & typewriter
│   └── responsive.css          # Media queries tối ưu 1400px down to 390px
│
├── js/
│   └── script.js               # Logic tương tác JavaScript thuần & Modal Controller
│
└── assets/
    └── images/
        ├── profile/            # Ảnh chân dung (avatar.png)
        ├── portfolio/          # Mockup giao diện minh họa (project-techgear.svg)
        └── products/           # Ảnh sản phẩm studio chân thực (PNG)
```

---

## 🚀 5. Hướng dẫn Chạy Dự án

1. Tải về hoặc clone kho mã nguồn về máy tính.
2. Mở thư mục `tech-identity` bằng **Visual Studio Code**.
3. Sử dụng extension **Live Server** bấm `Go Live` hoặc click đúp trực tiếp mở file `index.html` hoặc `shop.html` trên trình duyệt web bất kỳ.

---

## 🔗 6. Liên kết Tài nguyên & Demo

- **Figma Design Link:** [https://www.figma.com/design/dyRnKQUxfhz2VuZXditOS1/vietquang](https://www.figma.com/design/dyRnKQUxfhz2VuZXditOS1/vietquang?node-id=0-1&t=ZpRI04hb6yxurTyA-1) *(Bản vẽ thiết kế High-Fidelity Desktop & Mobile)*
- **Repository Link (GitHub):** [https://github.com/tranvuvietquang1506-commits/tech-identity](https://github.com/tranvuvietquang1506-commits/tech-identity) *(Xem mã nguồn & Báo cáo đồ án)*
- **Live Demo Link (GitHub Pages):** [https://tranvuvietquang1506-commits.github.io/tech-identity/](https://tranvuvietquang1506-commits.github.io/tech-identity/) *(Trải nghiệm website trực tuyến online)*

---

*© 2026 Trần Vũ Việt Quang — MSSV: 2400002814 — Viện Đào tạo Quốc tế NIIE, Đại học Nguyễn Tất Thành.*
