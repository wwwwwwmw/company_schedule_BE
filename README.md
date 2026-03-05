# 📅 Lịch Công Tác — Backend (Node.js + Express)

Hệ thống **Quản lý Lịch Công Tác & Công Việc** cho doanh nghiệp. Backend cung cấp REST API phục vụ quản lý sự kiện, công việc, dự án, phòng họp, thông báo real-time, báo cáo và sao lưu/phục hồi dữ liệu.

---

## 📑 Mục lục

- [Tính năng](#-tính-năng)
- [Kiến trúc](#-kiến-trúc)
- [Công nghệ sử dụng](#-công-nghệ-sử-dụng)
- [Cài đặt & Chạy](#-cài-đặt--chạy)
- [Biến môi trường](#-biến-môi-trường)
- [API Endpoints](#-api-endpoints)
- [Cơ sở dữ liệu](#-cơ-sở-dữ-liệu)
- [Xác thực & Phân quyền](#-xác-thực--phân-quyền)
- [Tài khoản demo](#-tài-khoản-demo)

---

## ✨ Tính năng

| Nhóm | Mô tả |
|------|--------|
| **Quản lý sự kiện** | Tạo/sửa/xóa cuộc họp, công tác; kiểm tra xung đột phòng họp; lặp lịch; tải file ICS |
| **Quản lý công việc** | Tạo task, giao việc (open/direct), theo dõi tiến độ (0-100%), trọng số, nhãn, bình luận |
| **Quản lý dự án** | Nhóm task theo dự án; tính tiến độ dự án tự động |
| **Phân quyền** | 3 vai trò: `admin`, `manager`, `employee` — mỗi vai trò có quyền hạn khác nhau |
| **Thông báo real-time** | Socket.IO push notification + Email (MailerSend / SMTP) |
| **Nhắc nhở tự động** | Cron job mỗi 5 phút nhắc người tham gia trước sự kiện 30 phút |
| **Báo cáo** | Thống kê sự kiện theo tháng/phòng ban; xuất CSV |
| **Sao lưu/Phục hồi** | Backup/restore PostgreSQL qua `pg_dump`/`pg_restore` |
| **API Docs** | Swagger UI tại `/api-docs` |

---

## 🏗 Kiến trúc

Dự án áp dụng **Clean Architecture** (DDD-inspired):

```
src/
├── server.js                         # Entry point: HTTP(S), DB init, seed, cron, Socket.IO
├── app.js                            # Express app: middleware, routes, Swagger
├── presentation/                     # Lớp giao tiếp
│   ├── routes/                       # Định nghĩa route (14 file)
│   ├── controllers/                  # Xử lý request (13 file)
│   └── middlewares/                  # Auth, role, validate (5 file)
├── application/                      # Lớp use-case
│   ├── dtos/                         # Data Transfer Objects
│   ├── use-cases/                    # Business use cases
│   └── interfaces/                   # Interface (reserved)
├── domain/                           # Lớp domain
│   ├── entities/                     # Domain entities
│   ├── repositories/                 # Repository interfaces
│   └── value-objects/                # Value objects (reserved)
├── infrastructure/                   # Lớp hạ tầng
│   ├── database/
│   │   ├── config/                   # DB config (Sequelize), Swagger config
│   │   ├── models/                   # 14 Sequelize models + associations
│   │   └── seed/                     # Dữ liệu mẫu
│   ├── repositories/                 # Repository implementations
│   ├── di/                           # Dependency Injection container
│   └── external-services/
│       ├── services/                 # JWT, Email, Socket, Notification, ICS, ...
│       └── jobs/                     # Cron jobs (reminder)
└── modules/
    └── schedule/                     # Module lịch trình hợp nhất
```

---

## 🛠 Công nghệ sử dụng

| Công nghệ | Phiên bản | Vai trò |
|------------|-----------|---------|
| **Node.js** | ≥ 18 | Runtime |
| **Express** | ^4.19 | Web framework |
| **Sequelize** | ^6.37 | ORM |
| **PostgreSQL** | — | Cơ sở dữ liệu |
| **Socket.IO** | ^4.7 | WebSocket real-time |
| **JWT** | ^9.0 | Xác thực |
| **bcryptjs** | ^2.4 | Hash mật khẩu |
| **MailerSend / Nodemailer** | — | Gửi email |
| **node-cron** | ^4.2 | Lên lịch nhắc nhở |
| **Swagger UI** | ^5.0 | Tài liệu API |
| **Helmet + CORS** | — | Bảo mật |

---

## 🚀 Cài đặt & Chạy

### Yêu cầu

- **Node.js** ≥ 18
- **PostgreSQL** đang chạy, đã tạo database

### Các bước

```bash
# 1. Cài đặt dependencies
npm install

# 2. Cấu hình môi trường
cp .env.example .env
# Chỉnh sửa .env theo cấu hình PostgreSQL và các dịch vụ của bạn

# 3. Chạy development (auto-reload)
npm run dev

# 4. Chạy production
npm start

# 5. Seed dữ liệu mẫu (tự động chạy lần đầu nếu DB trống)
npm run seed

# 6. Đồng bộ schema (alter mode)
npm run sync:alter
```

### NPM Scripts

| Script | Lệnh | Mô tả |
|--------|-------|-------|
| `start` | `node src/server.js` | Chạy production |
| `dev` | `nodemon src/server.js` | Chạy dev với hot reload |
| `seed` | `node src/infrastructure/database/seed/seed.js` | Seed dữ liệu mẫu |
| `sync:alter` | `node scripts/alter-sync.js` | Đồng bộ schema DB (alter) |

### Khi khởi động, server sẽ:

1. Kết nối PostgreSQL và chạy `sequelize.sync()`
2. Seed dữ liệu mẫu nếu DB trống (5 phòng ban, 10 user, 5 phòng họp, 12 sự kiện, dự án, task, label...)
3. Khởi động HTTP server tại `PORT` (mặc định `8000`)
4. Khởi động HTTPS nếu `HTTPS_PORT` được cấu hình
5. Khởi tạo Socket.IO cho thông báo real-time
6. Bắt đầu cron job nhắc nhở sự kiện (mỗi 5 phút)
7. Swagger UI tại `http://localhost:8000/api-docs`

---

## 🔐 Biến môi trường

Tạo file `.env` từ `.env.example`:

```env
# ─── Server ───
PORT=8000
HOST=0.0.0.0
HTTPS_PORT=                           # (Tùy chọn) Đặt > 0 để bật HTTPS
SSL_CERT_PATH=                        # Đường dẫn SSL cert
SSL_KEY_PATH=                         # Đường dẫn SSL key

# ─── JWT ───
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=7d

# ─── PostgreSQL ───
PGHOST=localhost
PGPORT=5432
PGUSER=postgres
PGPASSWORD=123456
PGDATABASE=work_schedule
DATABASE_URL=                         # (Thay thế) Connection string đầy đủ

# ─── PostgreSQL Tools (Backup/Restore) ───
PGDUMP_PATH="C:\Program Files\PostgreSQL\17\bin\pg_dump.exe"
PGRESTORE_PATH="C:\Program Files\PostgreSQL\17\bin\pg_restore.exe"

# ─── Email (MailerSend) ───
MAILERSEND_API_KEY=your_api_key
MAILERSEND_FROM_EMAIL=your_email@example.com
MAILERSEND_FROM_NAME=Your Name
EMAIL_FROM=no-reply@example.com
ADMIN_EMAIL=admin@example.com
DEBUG_EMAIL=true

# ─── SMTP (dự phòng) ───
SMTP_HOST=
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=
```

---

## 📡 API Endpoints

Base URL: `http://localhost:8000`

### Auth — `/api/auth`

| Method | Endpoint | Auth | Mô tả |
|--------|----------|------|--------|
| POST | `/api/auth/register` | ✗ | Đăng ký tài khoản |
| POST | `/api/auth/login` | ✗ | Đăng nhập (khoá sau 5 lần sai) |
| POST | `/api/auth/forgot-password` | ✗ | Yêu cầu đặt lại mật khẩu |
| POST | `/api/auth/reset-password` | ✗ | Đặt lại mật khẩu bằng token |
| GET | `/api/auth/me` | ✓ | Lấy thông tin user hiện tại |

### Users — `/api/users`

| Method | Endpoint | Auth | Quyền | Mô tả |
|--------|----------|------|-------|--------|
| GET | `/api/users` | ✓ | Admin/Manager | Danh sách users |
| GET | `/api/users/:id` | ✓ | Self/Admin | Chi tiết user |
| GET | `/api/users/:id/business-trip-conflict` | ✓ | — | Kiểm tra xung đột công tác |
| POST | `/api/users` | ✓ | Admin/Manager | Tạo user |
| PUT | `/api/users/:id` | ✓ | Self/Admin | Cập nhật user |
| DELETE | `/api/users/:id` | ✓ | Admin | Xoá user |
| POST | `/api/users/:id/reset-password` | ✓ | Admin | Reset mật khẩu (gửi email) |
| POST | `/api/users/:id/unlock` | ✓ | Admin | Mở khoá tài khoản |

### Events — `/api/events`

| Method | Endpoint | Auth | Mô tả |
|--------|----------|------|--------|
| GET | `/api/events` | Tuỳ chọn | Danh sách sự kiện (phân quyền) |
| GET | `/api/events/:id` | ✗ | Chi tiết sự kiện |
| GET | `/api/events/:id/ics` | ✗ | Tải file ICS |
| POST | `/api/events` | ✓ | Tạo sự kiện (kiểm tra phòng, xung đột) |
| PUT | `/api/events/:id` | ✓ | Cập nhật sự kiện |
| DELETE | `/api/events/:id` | ✓ | Xoá sự kiện |

### Tasks — `/api/tasks`

| Method | Endpoint | Auth | Mô tả |
|--------|----------|------|--------|
| GET | `/api/tasks` | ✓ | Danh sách task |
| POST | `/api/tasks` | ✓ | Tạo task |
| GET | `/api/tasks/stats/summary` | ✓ | Thống kê task |
| POST | `/api/tasks/:id/apply` | ✓ | Tự ứng cử task |
| POST | `/api/tasks/:id/assign` | ✓ (Mgr/Admin) | Giao task |
| POST | `/api/tasks/:id/unassign` | ✓ (Mgr/Admin) | Huỷ giao task |
| POST | `/api/tasks/:id/accept` | ✓ | Chấp nhận task |
| POST | `/api/tasks/:id/reject` | ✓ | Từ chối task |
| POST | `/api/tasks/:id/rejection/approve` | ✓ (Mgr/Admin) | Duyệt từ chối |
| POST | `/api/tasks/:id/rejection/deny` | ✓ (Mgr/Admin) | Từ chối từ chối |
| PUT | `/api/tasks/:id/progress` | ✓ | Cập nhật tiến độ |
| PUT | `/api/tasks/:id` | ✓ | Cập nhật task |
| DELETE | `/api/tasks/:id` | ✓ | Xoá task |
| GET | `/api/tasks/:id/comments` | ✓ | Bình luận |
| POST | `/api/tasks/:id/comments` | ✓ | Thêm bình luận |

### Projects — `/api/projects`

| Method | Endpoint | Auth | Mô tả |
|--------|----------|------|--------|
| GET | `/api/projects` | ✓ | Danh sách dự án |
| POST | `/api/projects` | ✓ (Admin/Mgr) | Tạo dự án |
| PUT | `/api/projects/:id` | ✓ (Admin/Mgr) | Cập nhật dự án |
| DELETE | `/api/projects/:id` | ✓ (Admin/Mgr) | Xoá dự án |

### Departments, Rooms, Participants, Notifications, Labels, Reports, Backup, Schedule

> Xem chi tiết tại Swagger UI: `http://localhost:8000/api-docs`

---

## 🗄 Cơ sở dữ liệu

Sử dụng **PostgreSQL** + **Sequelize ORM**. Tất cả model dùng **UUID** làm khóa chính.

### Sơ đồ quan hệ

```
Department ──┬── hasMany ──→ User
             ├── hasMany ──→ Event
             └── hasMany ──→ Project ──→ hasMany ──→ Task

User ──┬── hasMany ──→ Event (createdBy)
       ├── hasMany ──→ Participant
       ├── hasMany ──→ Notification
       ├── hasMany ──→ Task (createdBy)
       ├── hasMany ──→ TaskAssignment
       └── hasMany ──→ TaskComment

Event ──┬── belongsTo ──→ Room
        ├── belongsTo ──→ User (createdBy)
        ├── hasMany ──→ Participant
        └── belongsToMany ──→ Department (qua EventDepartment)

Task ──┬── belongsTo ──→ Project
       ├── hasMany ──→ TaskAssignment
       ├── hasMany ──→ TaskComment
       └── belongsToMany ──→ Label (qua TaskLabel)
```

### Các bảng chính

| Bảng | Mô tả |
|------|--------|
| `users` | Người dùng (name, email, password, role, departmentId, is_locked) |
| `departments` | Phòng ban |
| `rooms` | Phòng họp (name, location, capacity) |
| `events` | Sự kiện (title, start/end_time, status, type, roomId) |
| `participants` | Người tham gia sự kiện |
| `projects` | Dự án |
| `tasks` | Công việc (title, status, priority, weight, assignment_type) |
| `task_assignments` | Phân công (taskId, userId, status, progress 0-100) |
| `task_comments` | Bình luận task |
| `notifications` | Thông báo (ref_type, ref_id) |
| `labels` / `task_labels` | Nhãn và liên kết task ↔ label |
| `event_departments` | Liên kết event ↔ department |

---

## 🔒 Xác thực & Phân quyền

- **JWT Bearer Token** — gửi qua `Authorization: Bearer <token>`
- Token chứa: `{ id, role, departmentId }`, thời hạn mặc định 7 ngày
- Tài khoản **khoá sau 5 lần đăng nhập sai** — admin phải mở khoá

| Vai trò | Quyền hạn |
|---------|-----------|
| **admin** | Toàn quyền: CRUD user/department/room/event, backup/restore, gửi thông báo |
| **manager** | Quản lý nhân viên cùng phòng ban, tạo dự án/task/event, duyệt từ chối task |
| **employee** | Xem lịch, nhận task, cập nhật tiến độ, bình luận, RSVP sự kiện |

---

## 👤 Tài khoản demo

Dữ liệu mẫu tự động seed khi DB trống:

| Vai trò | Email | Mật khẩu |
|---------|-------|-----------|
| Admin | `admin1@tempmail.vn` | `password123` |
| Manager | `manager1@tempmail.vn` | `password123` |
| Employee | `emp1@tempmail.vn` | `password123` |

---

## 📄 License

Private — Internal use only.
