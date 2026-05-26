# Phân tích: Lombok @Slf4j và Parameterized Logging

Trong SLF4J, dùng Parameterized Logging với `{}` tối ưu hiệu năng hơn so với dùng toán tử `+`.

Ví dụ không tối ưu:

```java
logger.info("Bắt đầu cập nhật kho cho SP: " + productId + ", SL: " + qty);