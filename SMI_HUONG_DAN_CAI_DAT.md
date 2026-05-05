# 🏭 SUMITECH — Hệ thống Quản lý Đề nghị Mua hàng
**Safety · Master · Innovation**

---

## 📋 Tổng quan hệ thống

Hệ thống được xây dựng trên nền tảng **EduCore (Laravel 11 + Livewire 3 + AdminLTE 3 + Bootstrap 4)**, được tùy chỉnh hoàn toàn theo màu sắc và nghiệp vụ của Công ty SUMITECH.

### 🎨 Màu sắc thương hiệu
| Màu | Mã hex | Dùng cho |
|-----|--------|----------|
| Xanh lá đậm | `#3a6b35` | Header, sidebar, tiêu đề |
| Xanh lá | `#4e8c45` | Nút bấm chính, active menu |
| Cam | `#d4763b` | Accent, nhấn mạnh, logo "S" |
| Sidebar nền | `#2c3e2d` | Nền sidebar |

### 👥 4 Phân quyền (Roles)

| Role | Code | Chức năng |
|------|------|-----------|
| Nhân viên kinh doanh | `kinh_doanh` | Tạo & quản lý dự án, xem đề nghị của dự án mình |
| Kỹ sư | `ky_su` | Tạo & gửi đề nghị mua hàng, quản lý vật tư |
| Thư ký | `thu_ky` | Kiểm tra, phê duyệt / từ chối đề nghị, xem đơn hàng |
| Nhân viên mua hàng | `mua_hang` | Tạo & theo dõi đơn hàng, quản lý nhà cung cấp |
| Quản trị viên | `admin` | Toàn quyền + quản lý người dùng |

### 📦 7 Chức năng chính

1. **Quản lý người dùng** — Đăng nhập/xuất, phân quyền theo role
2. **Quản lý dự án** — Tạo, sửa, xem dự án với chủ đầu tư
3. **Quản lý đề nghị mua hàng** — Tạo đề nghị kèm danh sách vật tư, luồng duyệt
4. **Quản lý vật tư** — Danh mục vật tư dùng trong đề nghị & đơn hàng
5. **Quản lý nhà cung cấp** — Danh sách nhà cung cấp, liên kết vật tư
6. **Quản lý mua hàng** — Tạo đơn hàng từ đề nghị đã duyệt, theo dõi trạng thái
7. **Báo cáo & Thống kê** — Dashboard biểu đồ theo tháng/năm

### 🔄 Quy trình xử lý đề nghị

```
Kỹ sư          →  Thư ký (KT)    →  Thư ký (PD)   →  Mua hàng
Tạo đề nghị       Kiểm tra           Phê duyệt         Thực hiện
[Nháp]         →  [Chờ KT]      →  [Chờ PD]       →  [Đã duyệt] → [Đã mua]
                  ↓ Từ chối         ↓ Từ chối
               [Từ chối]           [Từ chối]
```

---

## 🚀 Hướng dẫn cài đặt

### Bước 1: Clone / copy project
```bash
cp -r EduCore /var/www/sumitech
cd /var/www/sumitech
```

### Bước 2: Cài đặt dependencies
```bash
composer install
npm install
```

### Bước 3: Cấu hình môi trường
```bash
cp .env.example .env
php artisan key:generate
```

Chỉnh sửa `.env`:
```env
APP_NAME="SUMITECH - Quản lý Mua hàng"
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sumitech
DB_USERNAME=root
DB_PASSWORD=your_password
```

### Bước 4: Tạo database và chạy migration
```bash
# Tạo database trước
mysql -u root -p -e "CREATE DATABASE sumitech CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Chạy migration (chỉ chạy migration SMI, bỏ qua EduCore cũ nếu cần)
php artisan migrate --path=database/migrations/0001_01_01_000000_create_users_table.php
php artisan migrate --path=database/migrations/2025_08_01_000001_update_users_for_smi.php
php artisan migrate --path=database/migrations/2025_08_01_000002_create_smi_tables.php

# HOẶC chạy toàn bộ (nếu muốn giữ EduCore)
php artisan migrate
```

### Bước 5: Seed dữ liệu demo
```bash
php artisan db:seed --class=SmiSeeder
```

### Bước 6: Build assets
```bash
npm run build
# hoặc development:
npm run dev
```

### Bước 7: Tạo symbolic link storage
```bash
php artisan storage:link
```

### Bước 8: Chạy server
```bash
php artisan serve
```

Truy cập: **http://localhost:8000**

---

## 🔑 Tài khoản demo (mật khẩu: `123456`)

| Vai trò | SĐT | Email |
|---------|-----|-------|
| Nhân viên kinh doanh | `0911000001` | kinh_doanh@smi.vn |
| Kỹ sư | `0911000002` | ky_su@smi.vn |
| Thư ký | `0911000003` | thu_ky@smi.vn |
| Nhân viên mua hàng | `0911000004` | mua_hang@smi.vn |

---

## 📁 Cấu trúc file đã thêm/sửa

```
EduCore/
├── app/
│   ├── Livewire/Smi/
│   │   ├── Dashboard/Home.php
│   │   ├── DuAn/Index.php, Show.php
│   │   ├── DeNghi/Index.php, Show.php
│   │   ├── DonHang/Index.php, Show.php
│   │   ├── VatTu/Index.php
│   │   ├── NhaCungCap/Index.php
│   │   ├── BaoCao/Index.php
│   │   └── Users/Index.php
│   └── Models/
│       ├── DuAn.php, ChuDauTu.php
│       ├── DeNghi.php, DonHang.php
│       ├── VatTu.php, NhaCungCap.php
│       └── SmiNotification.php
├── database/
│   ├── migrations/
│   │   ├── 2025_08_01_000001_update_users_for_smi.php
│   │   └── 2025_08_01_000002_create_smi_tables.php
│   └── seeders/SmiSeeder.php
├── resources/
│   ├── css/app.css              ← Thêm SMI theme CSS
│   └── views/
│       ├── auth/login.blade.php ← Thay bằng giao diện SMI
│       ├── components/layouts/
│       │   └── dash-smi.blade.php  ← Layout SMI mới
│       └── smi/
│           ├── dashboard/home.blade.php
│           ├── du-an/{index,show}.blade.php
│           ├── de-nghi/{index,show}.blade.php
│           ├── don-hang/{index,show}.blade.php
│           ├── vat-tu/index.blade.php
│           ├── nha-cung-cap/index.blade.php
│           ├── bao-cao/index.blade.php
│           └── users/index.blade.php
└── routes/web.php               ← Thêm SMI routes
```

---

## 🗄️ Cấu trúc CSDL chính

| Bảng | Mô tả |
|------|-------|
| `users` | Tài khoản người dùng (role mới) |
| `chu_dau_tus` | Chủ đầu tư / khách hàng |
| `du_ans` | Dự án |
| `nhan_vien_du_ans` | Phân công nhân viên - dự án |
| `vat_tus` | Danh mục vật tư |
| `nha_cung_caps` | Nhà cung cấp |
| `vat_tu_nha_cung_caps` | Vật tư - Nhà cung cấp |
| `de_nghis` | Đề nghị mua hàng |
| `de_nghi_vat_tus` | Chi tiết vật tư trong đề nghị |
| `don_hangs` | Đơn hàng |
| `don_hang_vat_tus` | Chi tiết vật tư trong đơn hàng |
| `tai_lieus` | Tài liệu đính kèm |
| `smi_notifications` | Thông báo nội bộ |

---

## ⚠️ Lưu ý

- File `auth/login_educore_backup.blade.php` là bản backup trang login cũ của EduCore
- Middleware `role:` đã hỗ trợ nhiều role cách nhau dấu phẩy: `role:mua_hang,thu_ky,admin`
- Hệ thống thông báo nội bộ (`smi_notifications`) tự động gửi khi đề nghị chuyển trạng thái
- Để chạy song song với EduCore, giữ nguyên routes cũ và thêm prefix `/smi/`
