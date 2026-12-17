---
trigger: model_decision
description: Đặc tả kiến trúc và hợp đồng kỹ thuật của 4 module nền tảng (Quản lý Học sinh, Quản lý File, Menu đa cấp & Phân quyền Sidebar, Sinh mã VietQR EMVCo).
---

# Đặc tả Các Module Nền tảng của Hệ thống EDUCATION

Tài liệu tham chiếu hợp đồng kỹ thuật, tên Oracle Procedure, DTO và REST Endpoint của 4 module cốt lõi trong `com.education.base`.

## 1. Module Quản lý Học sinh (Student Management Hybrid)
- **Entity**: `entity/StudentEntity` ánh xạ bảng `EDU_STUDENTS` (`SEQ_EDU_STUDENTS`, `allocationSize = 1`).
- **DTO**: `dto/response/StudentReportDto` (`id`, `studentCode`, `fullName`, `email`, `status`).
- **Repository**:
  - `repository/custom/StudentRepositoryCustom` & `impl/StudentRepositoryCustomImpl`: Gọi Oracle Procedure `PRC_SEARCH_STUDENTS(P_KEYWORD, O_CURSOR, O_ERR_CODE, O_ERR_MSG)` thông qua `OracleProcExecutor`.
  - `repository/StudentRepository`: Kế thừa `JpaRepository<StudentEntity, Long>` và `StudentRepositoryCustom`.
- **Controller**: `controller/StudentController` cung cấp endpoint `GET /api/v1/students/search` gọi procedure tìm kiếm học sinh.

## 2. Module Quản lý File & Xem File (File Management & Viewer)
- **Entity & Cấu hình**:
  - `entity/FileEntity` ánh xạ bảng `SYS_ATTACHED_FILES` (`SEQ_SYS_ATTACHED_FILES`, `allocationSize = 1`).
  - `config/FileStorageProperties` (`@ConfigurationProperties(prefix = "app.storage")`) quản lý `baseDir`.
- **DTO**: `dto/response/FileResponseDto` chứa metadata file kèm `viewUrl` và `downloadUrl`.
- **Repository**:
  - `repository/custom/FileRepositoryCustom` & `impl/FileRepositoryCustomImpl`: Gọi procedure `PRC_GET_FILES_BY_REF(P_MODULE_NAME, P_REFERENCE_ID, O_CURSOR, O_ERR_CODE, O_ERR_MSG)`.
  - `repository/FileRepository`: Kế thừa `JpaRepository<FileEntity, Long>` và `FileRepositoryCustom`.
- **Service**: `service/FileStorageService` & `impl/FileStorageServiceImpl` lưu file theo `{baseDir}/{MODULE}/{YYYY}/{MM}/{UUID}_{cleanName}`, chỉ lưu đường dẫn tương đối vào `FILE_PATH`, và kiểm tra chống Directory Traversal trong `loadFileAsResource(Long fileId)`.
- **Endpoints (`controller/FileController`)**:
  - `POST /api/v1/files/upload`: Nhận `MultipartFile`, `moduleName`, `referenceId`.
  - `GET /api/v1/files/view/{id}`: Trả `ResponseEntity<Resource>` với `Content-Disposition: inline`.
  - `GET /api/v1/files/download/{id}`: Trả `ResponseEntity<Resource>` với `Content-Disposition: attachment`.
  - `GET /api/v1/files/by-ref`: Lấy danh sách file đính kèm theo `moduleName` và `referenceId`.

## 3. Module Menu Đa Cấp & Quyền Người Dùng (Sidebar Navigation)
- **Entities**: `UserEntity` (`SYS_USERS`), `RoleEntity` (`SYS_ROLES`), `MenuEntity` (`SYS_MENUS`), `FunctionEntity` (`SYS_FUNCTIONS`), `RoleMenuPermissionEntity` (`SYS_ROLE_MENU_PERMISSIONS`).
- **DTOs**:
  - `dto/response/MenuItemResponseDto`: `id`, `parentId`, `menuCode`, `menuName`, `menuType`, `path`, `icon`, `sortOrder`, `allowedFunctions` (`List<String>`), `children` (`List<MenuItemResponseDto>`).
  - `dto/response/UserNavigationResponseDto`: Danh sách menu dạng cây đệ quy (`menus`) và tập quyền phẳng (`permissions` dạng `Set<String>` theo mẫu `MENU_CODE:ACTION`).
- **Repository**:
  - `repository/custom/MenuRepositoryCustom` & `impl/MenuRepositoryCustomImpl`: Gọi procedure `PRC_GET_USER_SIDEBAR_MENU(P_USER_ID, O_MENU_CURSOR, O_PERMISSIONS_CURSOR, O_ERR_CODE, O_ERR_MSG)`, đọc 2 Ref Cursors qua `OracleProcExecutor` và tự động dựng cây menu đa tầng qua `parentId`.
  - `repository/MenuRepository`: Kế thừa `JpaRepository<MenuEntity, Long>` và `MenuRepositoryCustom`.
- **Endpoint (`controller/MenuController`)**:
  - `GET /api/v1/menus/user-navigation`: Nhận tham số người dùng và trả về `ApiResponse<UserNavigationResponseDto>`.

## 4. Module Sinh mã VietQR Thanh toán Học phí
- **Helper (`common/VietQrHelper`)**:
  - `buildVietQrPayload(String bankBin, String accountNo, Long amount, String description)`: Tự sinh chuỗi TLV chuẩn EMVCo (Tags: `00`, `01`, `38`, `53`, `54`, `58`, `62`) và tính mã kiểm tra CRC16-CCITT (Tag `63`).
  - `generateQrBase64(String content, int width, int height)`: Sử dụng ZXing để dựng ảnh QR trả về chuỗi Base64 PNG Data URL.
  - `buildQuickUrl(String bankBin, String accountNo, Long amount, String description, String accountName)`: Sinh đường dẫn ảnh VietQR nhanh (`https://img.vietqr.io/image/...`).
- **DTOs & Endpoint**:
  - `dto/request/GenerateQrRequest` & `dto/response/QrPaymentResponseDto`.
  - `controller/QrPaymentController`: Endpoint `POST /api/v1/payments/generate-qr` trả về đầy đủ `quickUrl`, `qrPayload` và `base64Image`.
