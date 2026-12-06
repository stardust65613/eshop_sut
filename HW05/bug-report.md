# [BUG-01] [FR-08] Thanh toán sử dụng total amount người dùng gửi
## Các bước thực hiện
Gửi API request đến /api/checkout với body

```json
{
{
  "total_amount": 100000,
  "shipping_address": "123 Nguyen Trai, District 1, HCMC"
}
}
```
## Expect Result
Server tính lại tổng tiền

## Actual Result
Server sử dụng số tiền mà client gửi lên để ghi vào order.

## Github issues
https://github.com/stardust65613/eshop_sut/issues/13
