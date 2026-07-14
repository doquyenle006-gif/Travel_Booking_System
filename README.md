<h1 align="center">
  <br>
  ✈️ Travel Booking System
  <br>
</h1>

<p align="center">
  <b>Hệ thống Quản lý và Đặt Tour Du lịch trực tuyến</b><br>
  Công ty Vận tải Du lịch <b>Tấn Tài</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-10.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Sanctum-API_Auth-FF2D20?style=flat-square" />
  <img src="https://img.shields.io/badge/Breeze-Auth-FF2D20?style=flat-square" />
  <img src="https://img.shields.io/badge/Vite-4.x-646CFF?style=flat-square&logo=vite" />
</p>

---

## 📋 Mô tả dự án

Hệ thống cho phép **khách hàng** xem, tìm kiếm và đặt tour du lịch; **nhân viên** tạo và quản lý tour; **quản trị viên** giám sát toàn bộ hệ thống qua dashboard thống kê. Ngoài giao diện web, hệ thống cung cấp **RESTful API** đầy đủ tích hợp **Laravel Sanctum** để xác thực token.

---

## 👥 Thành viên nhóm & Phân công

| Họ tên | MSSV | Phân công |
|--------|------|-----------|
| *(Thêm tên thành viên)* | *(MSSV)* | Database, Models, Migrations, Seeders |
| *(Thêm tên thành viên)* | *(MSSV)* | Controllers, Blade Views, Authorization |
| *(Thêm tên thành viên)* | *(MSSV)* | RESTful API, Sanctum, Testing |

---

## 🖥️ Yêu cầu hệ thống

| Công nghệ | Phiên bản tối thiểu |
|-----------|---------------------|
| PHP | 8.2+ |
| MySQL / MariaDB | 8.0+ |
| Composer | 2.x |
| Node.js & npm | 18+ |
| Laravel | 10.x |

---

## 🚀 Hướng dẫn cài đặt

### Bước 1: Clone repository

```bash
git clone https://github.com/<your-username>/travel-booking-system.git
cd travel-booking-system
```

### Bước 2: Cài đặt dependencies PHP

```bash
composer install
```

### Bước 3: Cấu hình môi trường

```bash
cp .env.example .env
php artisan key:generate
```

Mở file `.env` và cập nhật thông tin database:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=travel_booking_system
DB_USERNAME=root
DB_PASSWORD=
```

### Bước 4: Tạo database & chạy migration + seeder

```bash
php artisan migrate --seed
```

> Seeder sẽ tự động tạo: **3 Admin**, **10 Nhân viên**, **50 Khách hàng**, **8 Danh mục**, **60 Tour**, **8 Tags**.

### Bước 5: Cài đặt dependencies Frontend & Build assets

```bash
npm install
npm run build
```

> Trong môi trường phát triển, dùng `npm run dev` thay thế.

### Bước 6: Tạo symbolic link cho storage (ảnh upload)

```bash
php artisan storage:link
```

### Bước 7: Khởi động server

```bash
php artisan serve
```

Truy cập: **http://localhost:8000**

---

## 🔑 Tài khoản test mặc định

| Vai trò | Email | Mật khẩu |
|---------|-------|-----------|
| **Admin** | `admin@travel.com` | `password` |
| **Nhân viên** | `staff@travel.com` | `password` |
| **Khách hàng** | `customer@travel.com` | `password` |

---

## 🗺️ Sơ đồ Database

```
users           categories      tags
├── id          ├── id          ├── id
├── name        ├── name        ├── name
├── email       ├── slug        └── slug
├── password    └── description
├── role (admin/staff/customer)
├── phone       tours                   bookings
├── avatar      ├── id                  ├── id
└── timestamps  ├── name                ├── user_id → users
                ├── slug                ├── tour_id → tours
                ├── description         ├── status (pending/confirmed/cancelled)
                ├── location            ├── quantity
                ├── banner_image        ├── note
                ├── price               └── timestamps
                ├── start_time
                ├── end_time            tour_tag (pivot)
                ├── capacity            ├── tour_id → tours
                ├── status              └── tag_id → tags
                ├── user_id → users
                ├── category_id → categories
                └── softDeletes
```

---

## 📁 Cấu trúc thư mục chính

```
travel-booking-system/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/                    # API Controllers (TourController, BookingController, AuthController)
│   │   │   ├── Auth/                   # Breeze Auth Controllers
│   │   │   ├── TourController.php      # Web tour management
│   │   │   ├── BookingController.php   # Booking management
│   │   │   ├── AdminUserController.php # Admin user management
│   │   │   └── DashboardController.php # Admin dashboard stats
│   │   ├── Requests/
│   │   │   └── TourRequest.php         # Validation FormRequest
│   │   └── Resources/
│   │       ├── TourResource.php        # API JSON resource
│   │       └── BookingResource.php
│   ├── Models/
│   │   ├── User.php, Tour.php, Booking.php, Category.php, Tag.php
│   └── Policies/
│       ├── TourPolicy.php              # Authorization policy
│       └── BookingPolicy.php
├── database/
│   ├── migrations/                     # 6 migration files
│   ├── factories/                      # UserFactory, TourFactory
│   └── seeders/                        # DatabaseSeeder, CategorySeeder
├── resources/views/
│   ├── layouts/app.blade.php           # Master layout
│   ├── tours/                          # index, show, create, edit
│   ├── bookings/                       # index, my_bookings
│   └── admin/
│       ├── dashboard.blade.php         # Admin statistics dashboard
│       └── users/index.blade.php       # User management
└── routes/
    ├── web.php                         # Web routes
    └── api.php                         # API routes (/api/v1/...)
```

---

## 🌐 Web Routes

| Method | URL | Controller | Mô tả |
|--------|-----|------------|-------|
| GET | `/` | TourController@index | Trang chủ - Danh sách tour |
| GET | `/tours` | TourController@index | Danh sách tour (lọc, tìm kiếm) |
| GET | `/tours/{id}` | TourController@show | Chi tiết tour |
| GET | `/tours/create` | TourController@create | Form tạo tour *(Staff/Admin)* |
| POST | `/tours` | TourController@store | Lưu tour mới |
| GET | `/tours/{id}/edit` | TourController@edit | Form sửa tour |
| PUT/PATCH | `/tours/{id}` | TourController@update | Cập nhật tour |
| DELETE | `/tours/{id}` | TourController@destroy | Xóa (soft delete) tour |
| GET | `/my-bookings` | BookingController@myBookings | Tour của tôi *(Customer)* |
| POST | `/bookings` | BookingController@store | Đặt tour |
| DELETE | `/bookings/{id}` | BookingController@destroy | Hủy đặt tour |
| GET | `/manager/bookings` | BookingController@index | DS đơn đặt *(Staff/Admin)* |
| POST | `/manager/bookings/{id}/approve` | BookingController@approve | Phê duyệt đơn |
| POST | `/manager/bookings/{id}/reject` | BookingController@reject | Từ chối đơn |
| GET | `/manager/tours/{id}/export` | BookingController@exportCsv | Xuất CSV |
| GET | `/admin/dashboard` | DashboardController@index | Dashboard thống kê *(Admin)* |
| GET | `/admin/users` | AdminUserController@index | Quản lý user *(Admin)* |
| POST | `/admin/users/{id}/role` | AdminUserController@update | Đổi role user |
| DELETE | `/admin/users/{id}` | AdminUserController@destroy | Xóa user |
| GET | `/profile` | ProfileController@edit | Hồ sơ cá nhân |

---

## 🔌 API Endpoints — `/api/v1/`

### 🔓 Public (Không cần xác thực)

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| `POST` | `/api/v1/auth/login` | Đăng nhập → trả về Bearer token |
| `POST` | `/api/v1/auth/register` | Đăng ký tài khoản mới |
| `GET` | `/api/v1/tours` | Danh sách tour (filter: `?category=`, `?search=`, `?status=`, `?from_date=`, `?to_date=`) |
| `GET` | `/api/v1/tours/{id}` | Chi tiết một tour |

### 🔐 Protected (Cần Bearer Token — `Authorization: Bearer {token}`)

| Method | Endpoint | Mô tả |
|--------|----------|-------|
| `POST` | `/api/v1/auth/logout` | Đăng xuất, xóa token |
| `GET` | `/api/v1/auth/me` | Thông tin user hiện tại |
| `GET` | `/api/v1/bookings` | Danh sách đơn đặt của tôi |
| `POST` | `/api/v1/bookings` | Đặt tour |
| `DELETE` | `/api/v1/bookings/{id}` | Hủy đơn đặt |

### 📦 Ví dụ Request/Response

**POST `/api/v1/auth/login`**
```json
// Request Body
{
  "email": "admin@travel.com",
  "password": "password"
}

// Response 200
{
  "success": true,
  "data": {
    "user": { "id": 1, "name": "Quản trị viên 1", "email": "admin@travel.com", "role": "admin" },
    "token": "1|abc123xyz..."
  }
}
```

**GET `/api/v1/tours?search=Huế&category=1`**
```json
// Response 200
{
  "success": true,
  "data": [ { "id": 1, "name": "Tour Huế - Đà Nẵng - Hội An", "price": "2500000", ... } ],
  "meta": { "current_page": 1, "total": 15, "per_page": 15 }
}
```

**POST `/api/v1/bookings`** *(Bearer Token required)*
```json
// Request Body
{
  "tour_id": 5,
  "quantity": 2,
  "note": "Cần phòng cho gia đình 4 người"
}

// Response 201
{
  "success": true,
  "data": { "id": 12, "tour_id": 5, "status": "pending", "quantity": 2 }
}
```

---

## ✅ Chức năng đã hoàn thành

### Bắt buộc (80 điểm)
- [x] **M1.1** Đăng ký tài khoản (Laravel Breeze)
- [x] **M1.2** Đăng nhập / Đăng xuất
- [x] **M1.3** Hồ sơ cá nhân (xem & sửa)
- [x] **M1.4** Quản lý user — đổi role, xóa (Admin)
- [x] **M2.1** Danh sách tour (public, paginate)
- [x] **M2.2** Chi tiết tour (thông tin đầy đủ, form đặt)
- [x] **M2.3** Tạo / Sửa / Xóa tour (Staff/Admin, SoftDelete)
- [x] **M2.5** Lọc tour theo category, tag, từ khóa, ngày
- [x] **M3.1** Đặt tour (kiểm tra capacity, trùng lặp, deadline)
- [x] **M3.2** Hủy đặt tour (giới hạn 24h trước khởi hành)
- [x] **M3.3** Xem danh sách khách đặt (Staff/Admin)
- [x] **M3.4** Phê duyệt / Từ chối đơn đặt (Staff/Admin)
- [x] **M3.5** Trang "Tour của tôi" (Customer — upcoming/past/cancelled)
- [x] **M4.1** API: GET /api/v1/tours (list + filter)
- [x] **M4.2** API: GET /api/v1/tours/{id}
- [x] **M4.3** API: POST /api/v1/auth/login → Sanctum token
- [x] **M4.4** API: POST /api/v1/bookings (auth:sanctum)
- [x] **M4.5** API: GET /api/v1/user/bookings

### Nâng cao (bonus)
- [x] **M2.4** Upload ảnh banner tour
- [x] **M2.6** Tìm kiếm tour fulltext
- [x] **M5.1** Dashboard Admin — thống kê tours, bookings, doanh thu, tỷ lệ lấp đầy
- [x] **M5.2** Export danh sách đăng ký theo từng tour (CSV)

---

## 🛡️ Phân quyền (Authorization)

| Hành động | Customer | Staff | Admin |
|-----------|:--------:|:-----:|:-----:|
| Xem danh sách & chi tiết tour | ✅ | ✅ | ✅ |
| Đặt tour | ✅ | ❌ | ❌ |
| Hủy đơn của mình | ✅ | ❌ | ❌ |
| Tạo / Sửa tour | ❌ | ✅ (tour của mình) | ✅ |
| Xóa tour | ❌ | ✅ (chưa có booking) | ✅ |
| Phê duyệt / Từ chối đơn | ❌ | ✅ (tour của mình) | ✅ |
| Export CSV | ❌ | ✅ (tour của mình) | ✅ |
| Dashboard thống kê | ❌ | ❌ | ✅ |
| Quản lý user | ❌ | ❌ | ✅ |

---

## 🔧 Kỹ thuật nổi bật

- **Laravel Breeze** — Xác thực web (đăng ký, đăng nhập, profile)
- **Laravel Sanctum** — Token-based API authentication
- **Eloquent ORM** — Relationships, Scopes (`published()`, `upcoming()`), SoftDeletes
- **TourPolicy & BookingPolicy** — Phân quyền chi tiết với `@can`, `$this->authorize()`
- **TourRequest (FormRequest)** — Validation tập trung, messages tiếng Việt
- **API Resources** — `TourResource`, `BookingResource` cho JSON chuẩn
- **Eager Loading** — Tránh N+1 query với `with(['tour.category', 'user'])`
- **Factory & Seeder** — 60 tour thực tế, dữ liệu mẫu đầy đủ
- **Vite + Bootstrap 5** — Frontend build pipeline

---

## 📸 Screenshots

> *(Thêm screenshot các trang chính: Trang chủ, Chi tiết tour, Đặt tour, Dashboard Admin, Quản lý đơn đặt)*

---

## 📮 Postman Collection

File `postman_collection.json` được đính kèm trong repository.

**Cách import:**
1. Mở Postman → Import
2. Chọn file `postman_collection.json`
3. Tạo Environment với biến `base_url = http://localhost:8000` và `token = <token sau khi login>`

---

## 📄 License

Dự án được thực hiện cho môn học **IT3042 – travel-booking-system**  
Đại học Phú Xuân — Khoa Công nghệ Thông tin — Học kỳ 1, Năm học 2024–2025
#   T r a v e l _ B o o k i n g _ S y s t e m  
 