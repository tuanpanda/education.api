# EDUCATION Project — Agent Rules & Enterprise Architecture Standard

Tài liệu này quy định các nguyên tắc kiến trúc, chuẩn mã nguồn và quy trình làm việc bắt buộc cho AI Agent trên dự án **EDUCATION**. Các quy tắc chuyên sâu theo từng tầng/module được tách thành các rule độc lập trong `.agents/rules/`.

## 1. Technology Stack & Cấu hình Nền tảng
- **Ngôn ngữ**: Java 21 (sử dụng `record`, `switch` pattern matching, `var` khi phù hợp nhưng luôn ưu tiên rõ nghĩa).
- **Framework**: Spring Boot 3.x (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-jdbc`, `spring-boot-starter-validation`).
- **Database**: Oracle Database (tương thích 19c / 21c / 23c). Sử dụng driver chính thức `com.oracle.database.jdbc:ojdbc11` kèm `orai18n` hỗ trợ charset NLS.
- **Thư viện cốt lõi**:
  - Lombok (`org.projectlombok:lombok`)
  - MapStruct (`org.mapstruct:mapstruct:1.5.5.Final`, `mapstruct-processor`)
  - ZXing (`com.google.zxing:core:3.5.3`, `com.google.zxing:javase:3.5.3`)
  - OpenAPI / Swagger (`org.springdoc:springdoc-openapi-starter-webmvc-ui:2.5.0`)
- **Build tool**: Maven (`mvn clean compile` phải thành công ngay, không lỗi biên dịch).
- **Cấu hình `application.yml` chuẩn**:
  - HikariCP kết nối Oracle qua biến môi trường (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`), mặc định `jdbc:oracle:thin:@//localhost:1521/ORCLPDB1`.
  - JPA: `spring.jpa.hibernate.ddl-auto: none`, dialect `org.hibernate.dialect.OracleDialect`.
  - Lưu trữ file: `app.storage.base-dir: ${APP_STORAGE_DIR:./outputs}`.
  - Multipart upload: `max-file-size: 50MB`, `max-request-size: 55MB`.

## 2. Cấu trúc Package (`com.education.base`)
Toàn bộ mã nguồn Java đặt dưới package gốc `com.education.base`, phân chia theo đúng layer:
- `common`: Wrapper dùng chung (`ApiResponse`), hằng số, helper tiện ích (`VietQrHelper`, ...).
- `config`: Cấu hình Spring, Security, Properties (`FileStorageProperties`, ...).
- `controller`: REST Controllers (`/api/v1/...`).
- `dto.request` & `dto.response`: Request/Response DTO tách biệt hoàn toàn với Entity.
- `entity`: JPA Entities ánh xạ trực tiếp 1-1 với bảng Oracle.
- `exception`: Custom Exceptions (`OracleBusinessException`) và `GlobalExceptionHandler`.
- `mapper`: MapStruct Mappers chuyển đổi Entity <-> DTO.
- `repository`: Giao diện `JpaRepository`.
- `repository.base`: Hạ tầng gọi Oracle PL/SQL (`OracleProcExecutor`).
- `repository.custom` (& `impl`): Custom Repository gọi Oracle Procedure/Function.
- `service` (& `impl`): Tầng xử lý logic nghiệp vụ và quản lý transaction.

## 3. Tóm tắt Nguyên tắc Kiến trúc Bất biến
1. **Persistence Hybrid (BẮT BUỘC)**:
   - Không trộn lẫn tùy ý JPA và JDBC trong cùng một luồng nghiệp vụ.
   - **Spring Data JPA (DB-First)**: Chỉ dùng cho CRUD đơn giản và tra cứu theo khóa chính. `ddl-auto` luôn là `none`; tên bảng/cột viết HOA 100%; `@SequenceGenerator` bắt buộc đặt `allocationSize = 1`.
   - **Spring JDBC (`SimpleJdbcCall`)**: Dùng cho tìm kiếm động, xử lý nhiều bước, báo cáo/tổng hợp. Bắt buộc đi qua `repository.base.OracleProcExecutor` và kiểm tra `O_ERR_CODE` (`'0'` = thành công, khác `'0'` ném `OracleBusinessException`).
2. **Quản lý File An toàn**:
   - File vật lý lưu tại `{baseDir}/{MODULE}/{YYYY}/{MM}/{UUID}_{tenfile}`.
   - Database (`FILE_PATH`) **CHỈ lưu đường dẫn tương đối** so với `base-dir`, tuyệt đối không lưu đường dẫn tuyệt đối của hệ điều hành.
   - Mọi thao tác đọc file phải kiểm tra chống **Path Traversal** (đường dẫn sau khi resolve phải nằm trong `base-dir`).
3. **Chuẩn hóa API & Xử lý Lỗi**:
   - Mọi REST endpoint trả dữ liệu qua `common.ApiResponse<T>` (`code`, `message`, `data`, `timestamp`), ngoại trừ các endpoint stream nhị phân (`ResponseEntity<Resource>` cho view/download file).
   - Xử lý ngoại lệ tập trung tại `exception.GlobalExceptionHandler` (`@RestControllerAdvice`), không `try-catch` rải rác trong Controller.
4. **Chất lượng Mã nguồn**:
   - Dùng Lombok giảm boilerplate, dùng MapStruct (`componentModel = "spring"`) khi mapping phức tạp, và áp dụng Jakarta Validation (`@Valid`, `@NotBlank`, `@NotNull`, ...) cho toàn bộ Request DTO.
   - Tuyệt đối không viết code giả lập (mock/stub) hoặc để lại comment `TODO` trong nhánh chính; code sinh ra phải hoàn chỉnh và chạy được ngay.

## 4. Danh mục Quy tắc Chuyên biệt (`.agents/rules/`)
- `.agents/rules/persistence-hybrid.md`: Chi tiết quy tắc JPA DB-First, bảng/sequence cốt lõi và chuẩn gọi Oracle Procedure qua `OracleProcExecutor`.
- `.agents/rules/api-and-coding-conventions.md`: Quy chuẩn `ApiResponse`, `GlobalExceptionHandler`, Validation, Lombok và MapStruct.
- `.agents/rules/file-storage.md`: Quy tắc lưu trữ file, cấu trúc đường dẫn tương đối và bảo mật chống Directory/Path Traversal.
- `.agents/rules/domain-modules.md`: Đặc tả kiến trúc và hợp đồng kỹ thuật của các module nền tảng (Học sinh, File, Menu & Phân quyền đa cấp, Thanh toán VietQR EMVCo).
- `.agents/rules/multi-agent-personas.md`: Giao thức phân vai Sub-Agent (`[@ARCHITECT]`, `[@CODER]`, `[@REVIEWER]`, `[@TESTER]`).
