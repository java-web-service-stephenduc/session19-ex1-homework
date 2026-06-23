# Phần 1 - Phân tích logic lỗi thời hạn Access Token

## Vị trí lỗi

**File:** `src/main/java/com/re/ex/service/TokenService.java`, dòng 10

```java
private final long ACCESS_TOKEN_EXPIRATION_MS = TimeUnit.SECONDS.toMillis(30); // 30 giây
```

## Nguyên nhân

Hằng số `ACCESS_TOKEN_EXPIRATION_MS` được gán giá trị **30 giây** (30,000 ms) thay vì **15 phút** (900,000 ms).

Cụ thể, phương thức `TimeUnit.SECONDS.toMillis(30)` trả về `30 * 1000 = 30,000 ms`, tương đương 30 giây.

## Tác động

Khi `generateAccessToken()` được gọi (dòng 12-21), token được tạo với thời gian hết hạn:

```java
Date expiryDate = new Date(now.getTime() + ACCESS_TOKEN_EXPIRATION_MS);
```

Vì `ACCESS_TOKEN_EXPIRATION_MS` chỉ là 30 giây, token sẽ hết hạn chỉ sau **30 giây** kể từ khi phát hành. Do đó, người dùng buộc phải đăng nhập lại sau 30 giây, thay vì sau 15 phút như yêu cầu nghiệp vụ ban đầu trong tài liệu Lesson 01.

## Yêu cầu đúng

Theo tài liệu Lesson 01, Access Token phải có thời hạn **15 phút**. Giá trị đúng phải là:

```java
TimeUnit.MINUTES.toMillis(15) // = 900,000 ms = 15 phút
```

## Công thức chuyển đổi

| Giá trị hiện tại (sai) | Giá trị đúng               |
|------------------------|----------------------------|
| `TimeUnit.SECONDS.toMillis(30)` | `TimeUnit.MINUTES.toMillis(15)` |
| 30,000 ms = 30 giây   | 900,000 ms = 15 phút       |
