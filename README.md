# Dự án Quản lý Chi tiêu Cá nhân (Personal Expense Tracker)

Đây là ứng dụng giúp người dùng theo dõi chi tiêu cá nhân, lập kế hoạch ngân sách và phân tích báo cáo tài chính trực quan. Hệ thống được phát triển theo mô hình Client-Server với Backend sử dụng **Spring Boot (Java)** và Frontend sử dụng **React (JavaScript)**.

---

## 🛠️ Công nghệ sử dụng

### 1. Backend (`THEO_DOI_CHI_TIEU_BACKEND-main`)
*   **Framework**: Spring Boot 3.5.7
*   **Ngôn ngữ**: Java 21
*   **Build Tool**: Maven
*   **Database**: MySQL
*   **ORM**: Spring Data JPA / Hibernate (tự động khởi tạo bảng)
*   **Thư viện hỗ trợ**: Lombok

### 2. Frontend (`theo_doi_chi_tieu_2-main`)
*   **Thư viện**: ReactJS (React 19)
*   **Quản lý giao diện & Routing**: React Router DOM (v7)
*   **Biểu đồ & Báo cáo**: Recharts
*   **Styling**: SCSS / SASS, FontAwesome Icons
*   **HTTP Client**: Axios

---

## 📋 Các tính năng chính
1.  **Đăng ký & Đăng nhập**: Quản lý tài khoản cá nhân bảo mật.
2.  **Quản lý chi tiêu**: Thêm, sửa, xóa các khoản chi tiêu hàng ngày và các khoản chi tiêu khác.
3.  **Định mức chi tiêu (Ngân sách)**: Thiết lập giới hạn chi tiêu để kiểm soát ngân sách cá nhân.
4.  **Báo cáo & Thống kê**: Biểu đồ trực quan hóa dữ liệu chi tiêu giúp người dùng dễ dàng theo dõi.

---

## 🚀 Hướng dẫn cài đặt & Chạy ứng dụng

### 1. Yêu cầu hệ thống (Prerequisites)
Trước khi cài đặt, hãy đảm bảo máy tính của bạn đã cài đặt các công cụ sau:
*   [Java JDK 21](https://www.oracle.com/java/technologies/downloads/) hoặc mới hơn
*   [Node.js](https://nodejs.org/) (khuyến nghị phiên bản LTS mới nhất)
*   [MySQL Server](https://dev.mysql.com/downloads/installer/)

---

### 2. Khởi tạo Cơ sở dữ liệu (MySQL)
Mở MySQL Command Line Client hoặc công cụ quản lý cơ sở dữ liệu (ví dụ: DBeaver, MySQL Workbench) và chạy các câu lệnh SQL sau để tạo database và phân quyền người dùng:

```sql
-- Tạo database
CREATE DATABASE theo_doi_chi_tieu CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Tạo user và mật khẩu (hoặc bạn có thể dùng tài khoản root mặc định)
CREATE USER 'theo_doi_chi_tieu'@'localhost' IDENTIFIED BY 'root';
GRANT ALL PRIVILEGES ON theo_doi_chi_tieu.* TO 'theo_doi_chi_tieu'@'localhost';
FLUSH PRIVILEGES;
```

> [!NOTE]
> Dự án sử dụng cấu hình Hibernate `ddl-auto: update`, do đó hệ sinh thái Hibernate sẽ tự động tạo cấu trúc các bảng dữ liệu khi ứng dụng Backend được chạy lần đầu tiên. Bạn không cần import file SQL thủ công.

---

### 3. Cài đặt và chạy Backend (Spring Boot)
1. Di chuyển vào thư mục Backend:
   ```bash
   cd THEO_DOI_CHI_TIEU_BACKEND-main
   ```
2. Cấu hình kết nối Database (nếu cần thiết):
   * Mở file cấu hình tại [application.yml](file:///Users/minh_tri/Downloads/theo_doi_chi_tieu/THEO_DOI_CHI_TIEU_BACKEND-main/src/main/resources/application.yml)
   * Chỉnh sửa các thông số `url`, `username`, `password` để phù hợp với môi trường MySQL cục bộ của bạn.
3. Khởi chạy Backend:
   * Trên macOS/Linux:
     ```bash
     chmod +x mvnw
     ./mvnw spring-boot:run
     ```
   * Trên Windows:
     ```cmd
     mvnw.cmd spring-boot:run
     ```
   * *Backend sẽ chạy tại cổng mặc định*: `http://localhost:8080`

---

### 4. Cài đặt và chạy Frontend (ReactJS)
1. Di chuyển vào thư mục Frontend:
   ```bash
   cd theo_doi_chi_tieu_2-main
   ```
2. Cài đặt các thư viện phụ thuộc (dependencies):
   ```bash
   npm install
   ```
3. Chạy ứng dụng React ở môi trường phát triển (Development Mode):
   ```bash
   npm start
   ```
4. Mở trình duyệt và truy cập: `http://localhost:3000`

---

## 📁 Cấu trúc thư mục dự án

```text
theo_doi_chi_tieu/
├── THEO_DOI_CHI_TIEU_BACKEND-main/  # Mã nguồn Spring Boot (Backend)
│   ├── src/                         # Các Controller, Service, Entity
│   ├── pom.xml                      # Cấu hình dependency của Maven
│   └── Dockerfile                   # Docker build file cho backend
├── theo_doi_chi_tieu_2-main/        # Mã nguồn ReactJS (Frontend)
│   ├── src/                         # Components, Layouts, Pages, Routes
│   │   ├── config.js                # Cấu hình API endpoint kết nối tới Backend
│   │   └── App.js                   # Cấu hình Routing chính
│   └── package.json                 # Định nghĩa script và dependencies
└── README.md                        # Tài liệu hướng dẫn sử dụng (File này)
```
