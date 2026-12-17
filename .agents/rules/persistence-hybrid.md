---
trigger: glob
description: Quy tắc kiến trúc Persistence Hybrid bắt buộc (Spring Data JPA DB-First và Spring JDBC gọi Oracle Procedure qua OracleProcExecutor).
globs: **/entity/**/*.java, **/repository/**/*.java, **/db/**/*.sql, **/*.sql, **/application*.yml
---

# Kiến trúc Persistence Hybrid (BẮT BUỘC)

Dự án EDUCATION sử dụng mô hình truy cập dữ liệu lai (Hybrid) giữa **Spring Data JPA** và **Spring JDBC**. **KHÔNG** được trộn lẫn tùy ý hai cơ chế này trong cùng một luồng nghiệp vụ.

## 1. Spring Data JPA (DB-First)
- **Phạm vi áp dụng**: Chỉ dùng cho các nghiệp vụ CRUD đơn giản, tra cứu theo khóa chính và các entity chuẩn hóa.
- **Database là Source of Truth**: Toàn bộ bảng, sequence, constraint được khởi tạo và quản lý trước bằng script SQL (ví dụ `db/schema_init.sql`), **KHÔNG** để Hibernate tự sinh hoặc sửa schema.
- **Cấu hình Hibernate**: `spring.jpa.hibernate.ddl-auto` **LUÔN LUÔN** là `none` (với dialect `org.hibernate.dialect.OracleDialect`).
- **Ánh xạ Bảng & Cột**:
  - Toàn bộ Entity (`@Table`, `@Column`) phải khớp 100% với tên bảng/cột đã tồn tại trong Oracle Database.
  - Tên bảng và tên cột trong Database cũng như trong annotation JPA **LUÔN LUÔN viết HOA (UPPERCASE)**, ví dụ: `@Table(name = "EDU_STUDENTS")`, `@Column(name = "STUDENT_CODE")`.
- **Chiến lược Sinh Khóa Chính (Oracle Sequence)**:
  - Sử dụng Oracle Sequence thông qua `@SequenceGenerator`.
  - Tham số `allocationSize` **LUÔN LUÔN bằng `1`** (`allocationSize = 1`) — không dùng cơ chế cache/allocation batching của Hibernate để tránh lệch số ID so với sequence thật trên Oracle.
- **Danh mục JPA Entities Nền tảng**:
  - `entity/StudentEntity.java` -> Bảng `EDU_STUDENTS`, `@SequenceGenerator(name = "seq_student", sequenceName = "SEQ_EDU_STUDENTS", allocationSize = 1)`.
  - `entity/FileEntity.java` -> Bảng `SYS_ATTACHED_FILES`, `@SequenceGenerator(name = "seq_file", sequenceName = "SEQ_SYS_ATTACHED_FILES", allocationSize = 1)`.
  - `entity/UserEntity.java` -> Bảng `SYS_USERS`, `@SequenceGenerator(name = "seq_user", sequenceName = "SEQ_SYS_USERS", allocationSize = 1)`.
  - `entity/RoleEntity.java` -> Bảng `SYS_ROLES`, `@SequenceGenerator(name = "seq_role", sequenceName = "SEQ_SYS_ROLES", allocationSize = 1)`.
  - `entity/MenuEntity.java` -> Bảng `SYS_MENUS`, `@SequenceGenerator(name = "seq_menu", sequenceName = "SEQ_SYS_MENUS", allocationSize = 1)`.
  - `entity/FunctionEntity.java` -> Bảng `SYS_FUNCTIONS`, `@SequenceGenerator(name = "seq_func", sequenceName = "SEQ_SYS_FUNCTIONS", allocationSize = 1)`.
  - `entity/RoleMenuPermissionEntity.java` -> Bảng `SYS_ROLE_MENU_PERMISSIONS`, `@SequenceGenerator(name = "seq_role_menu_perm", sequenceName = "SEQ_SYS_ROLE_MENU_PERM", allocationSize = 1)`.

## 2. Spring JDBC (Gọi Oracle Procedure / PL/SQL)
- **Phạm vi áp dụng**: Các nghiệp vụ phức tạp gồm tìm kiếm động nhiều điều kiện, xử lý transaction nhiều bước, báo cáo và tổng hợp dữ liệu.
- **Thực thi thống nhất qua `OracleProcExecutor`**:
  - Dùng `SimpleJdbcCall` thông qua bean trung tâm `com.education.base.repository.base.OracleProcExecutor`.
  - Mọi `RepositoryCustomImpl` **BẮT BUỘC** sử dụng `OracleProcExecutor`:
    - `createCall(String procedureName)`: Khởi tạo `SimpleJdbcCall` trỏ tới Standalone Procedure và gọi `.withoutProcedureColumnMetaDataAccess()` (không dùng `withCatalogName` đối với Standalone Procedure trong DB).
    - `validateResult(Map<String, Object> out)`: Kiểm tra tham số kết quả trả về ngay sau khi `execute(...)`.
- **Quy ước Tham số Out của Oracle Procedure**:
  - `O_ERR_CODE` (`VARCHAR2`): `'0'` = thực thi thành công; khác `'0'` = có lỗi.
  - `O_ERR_MSG` (`VARCHAR2`): Thông báo mô tả lỗi chi tiết.
  - `O_CURSOR` (`SYS_REFCURSOR`): Con trỏ dữ liệu trả về (hoặc các tên cursor chuyên biệt như `O_MENU_CURSOR`, `O_PERMISSIONS_CURSOR`).
- **Xử lý Lỗi Nghiệp vụ Oracle**:
  - Khi `O_ERR_CODE` khác `'0'`, **PHẢI** ném `com.education.base.exception.OracleBusinessException(errorCode, message)`.
- **Mô hình Kế thừa Repository**:
  - Tạo interface `repository/custom/<Domain>RepositoryCustom` và lớp thực thi `repository/custom/impl/<Domain>RepositoryCustomImpl`.
  - Interface chính `repository/<Domain>Repository` đồng thời kế thừa `JpaRepository<<Domain>Entity, Long>` và `<Domain>RepositoryCustom`.
