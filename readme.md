# So sánh POST và PUT

| Tiêu chí | POST | PUT |
|---|---|---|
| Mục đích | Tạo mới tài nguyên | Cập nhật hoặc thay thế tài nguyên |
| Idempotent | Không idempotent | Có idempotent |
| Kết quả khi gửi nhiều lần | Tạo nhiều dữ liệu mới | Kết quả vẫn giống nhau |
| Khi nào dùng | Khi server tự sinh ID | Khi client biết ID tài nguyên |

## Giải thích Idempotent

- `POST`: gọi nhiều lần sẽ tạo nhiều đơn hàng khác nhau.
- `PUT`: gọi nhiều lần với cùng dữ liệu vẫn chỉ cập nhật một tài nguyên.

---

# Đồng nghiệp nào đúng?

Đồng nghiệp **B đúng** vì API đang dùng để **tạo mới đơn hàng** và `orderId` được hệ thống tự sinh.

Do đó cần sử dụng:

```http
POST /api/v1/orders
```

`POST` phù hợp khi:

- Tạo mới dữ liệu
- Server tự sinh ID
- Mỗi request tạo ra một tài nguyên mới

Trong khi `PUT` thường dùng khi client đã biết ID của tài nguyên, ví dụ:

```http
PUT /api/v1/orders/123
```

để cập nhật đơn hàng có ID `123`.