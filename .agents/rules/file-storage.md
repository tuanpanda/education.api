---
trigger: glob
description: Quy tắc quản lý lưu trữ file vật lý, chuẩn lưu đường dẫn tương đối trong DB và kiểm tra bảo mật chống Path Traversal.
globs: **/storage/**/*.java, **/file/**/*.java, **/*File*.java, **/application*.yml
---

# Quy tắc Quản lý File & Lưu trữ An toàn

## 1. Cấu trúc Thư mục Lưu trữ Vật lý
- Thư mục gốc lưu trữ file upload/attachment được cấu hình qua thuộc tính `app.storage.base-dir` (`@ConfigurationProperties(prefix = "app.storage")` trong `config/FileStorageProperties.java`, mặc định `${APP_STORAGE_DIR:./outputs}`).
- Giới hạn Multipart mặc định: `max-file-size: 50MB`, `max-request-size: 55MB`.
- Mọi file vật lý khi ghi xuống ổ đĩa phải tuân theo cấu trúc phân cấp:
  `{baseDir}/{MODULE}/{YYYY}/{MM}/{UUID}_{cleanFileName}`

## 2. Quy tắc Lưu Đường dẫn trong Database (BẮT BUỘC)
- Trong Database (ví dụ cột `FILE_PATH` của bảng `SYS_ATTACHED_FILES`), **CHỈ ĐƯỢC LƯU đường dẫn TƯƠNG ĐỐI (Relative Path)** so với `base-dir` (ví dụ: `STUDENT/2026/09/uuid_file.pdf`).
- **KHÔNG BAO GIỜ** lưu đường dẫn tuyệt đối của hệ thống file/OS vào Database nhằm đảm bảo tính di động khi triển khai hoặc di chuyển dữ liệu giữa các server và môi trường (Windows / Linux / Docker).

## 3. Bảo mật Chống Path / Directory Traversal
- Mọi hành vi đọc/mở file từ đường dẫn tương đối (ví dụ `loadFileAsResource(Long fileId)`) **BẮT BUỘC**:
  1. Ghép đường dẫn tương đối với `baseDir` đã chuẩn hóa (`toAbsolutePath().normalize()`).
  2. Kiểm tra đường dẫn thực tế sau khi `resolve(...).normalize()` **phải nằm bên trong `baseDir`** (`resolvedPath.startsWith(baseDirPath)`).
  3. Từ chối truy cập ngay lập tức nếu phát hiện ký tự leo thư mục (`..`) vượt ra ngoài phạm vi `base-dir`.

## 4. Chuẩn Header khi Xem và Tải File
- Xem trực tiếp trên trình duyệt (`GET /api/v1/files/view/{id}`): Trả về `ResponseEntity<Resource>` với header `Content-Disposition: inline` (hỗ trợ xem PDF/ảnh trực tiếp).
- Tải file về máy (`GET /api/v1/files/download/{id}`): Trả về `ResponseEntity<Resource>` với header `Content-Disposition: attachment`.
