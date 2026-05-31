# Phân tích bài 1 - Dọn dẹp code đo hiệu năng

## Vấn đề

Việc sử dụng `System.currentTimeMillis()` trực tiếp trong các method của service làm giảm chất lượng thiết kế và khả năng bảo trì của mã nguồn.

### 1. Vi phạm Single Responsibility Principle (SRP)

- `TransactionService` vừa xử lý nghiệp vụ giao dịch vừa thực hiện ghi log hiệu năng.
- Theo SRP, mỗi class chỉ nên đảm nhận một trách nhiệm chính.

### 2. Vi phạm Don't Repeat Yourself (DRY)

- Đoạn code đo thời gian (`startTime`, `endTime`, ghi log) được lặp lại ở nhiều method.
- Việc lặp code làm tăng chi phí bảo trì và nguy cơ phát sinh lỗi.

### 3. Vi phạm Separation of Concerns (SoC)

- Logging và đo hiệu năng là các cross-cutting concern, không thuộc nghiệp vụ cốt lõi.
- Các concern này không nên được triển khai rải rác trong từng class service.

## Giải pháp

Sử dụng Spring AOP với `@Around` Advice để tự động đo thời gian thực thi cho các method trong package `com.bank.digital.transaction.service`.

## Lợi ích

- Tách biệt rõ ràng giữa logic nghiệp vụ và logic kỹ thuật.
- Loại bỏ code lặp.
- Dễ mở rộng và bảo trì.
- Giữ cho code service ngắn gọn, dễ đọc hơn.