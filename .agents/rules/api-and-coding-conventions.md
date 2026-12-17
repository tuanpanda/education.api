---
trigger: glob
description: Quy chuẩn API Response, xử lý lỗi tập trung tại GlobalExceptionHandler, Jakarta Validation, Lombok và MapStruct.
globs: **/controller/**/*.java, **/service/**/*.java, **/dto/**/*.java, **/mapper/**/*.java, **/common/**/*.java, **/exception/**/*.java
---

# Chuẩn hóa API Response, Exception & Coding Conventions

## 1. Chuẩn hóa API Response (`common.ApiResponse<T>`)
- Mọi REST Controller trả dữ liệu JSON ra ngoài **PHẢI** bọc kết quả qua `com.education.base.common.ApiResponse<T>` gồm các trường chuẩn:
  - `code`
  - `message`
  - `data`
  - `timestamp`
  kèm các factory/helper method như `ApiResponse.success(T data)` và `ApiResponse.error(String code, String message)`.
- **Ngoại lệ duy nhất**: Các endpoint trả luồng dữ liệu/file nhị phân trực tiếp sử dụng `ResponseEntity<Resource>` (ví dụ xem hoặc tải file đính kèm).

## 2. Xử lý Ngoại lệ Tập trung (`exception.GlobalExceptionHandler`)
- Toàn bộ ngoại lệ nghiệp vụ và hệ thống **PHẢI** được xử lý tập trung tại `com.education.base.exception.GlobalExceptionHandler` (`@RestControllerAdvice`), bao gồm:
  - `OracleBusinessException` (lỗi nghiệp vụ trả về từ Oracle Procedure hoặc tầng Service với `errorCode` và `message`).
  - `MethodArgumentNotValidException` (lỗi validate dữ liệu đầu vào).
  - `Exception` (lỗi hệ thống chung).
- **KHÔNG** viết `try-catch` rải rác trong Controller để tự dựng response lỗi thủ công.

## 3. Kiểm tra Dữ liệu Đầu vào (Jakarta Validation)
- Toàn bộ dữ liệu đầu vào từ client gửi tới Controller (Request DTO trong `dto.request`) **BẮT BUỘC** áp dụng Jakarta Validation (`@Valid` trên tham số `@RequestBody`, kết hợp `@NotBlank`, `@NotNull`, `@Size`, `@Min`, ... trên các trường DTO).

## 4. Coding Conventions
- **Lombok**: Sử dụng Lombok (`@Getter`, `@Setter`, `@Builder`, `@RequiredArgsConstructor`, `@Slf4j`, ...) để giảm boilerplate; hạn chế tối đa viết tay getter/setter/constructor lặp lại.
- **MapStruct**: Sử dụng MapStruct (`@Mapper(componentModel = "spring")`) trong package `mapper` để chuyển đổi hai chiều `Entity <-> DTO` đối với các đối tượng phức tạp hoặc có nhiều trường.
- **Tính hoàn thiện mã nguồn**:
  - Tuyệt đối không viết code giả lập (mock/stub) trong mã nguồn chính và không để lại comment `TODO`.
  - Mọi thay đổi mã nguồn phải hoàn chỉnh 100%, biên dịch sạch qua `mvn clean compile` và sẵn sàng chạy thực tế.
