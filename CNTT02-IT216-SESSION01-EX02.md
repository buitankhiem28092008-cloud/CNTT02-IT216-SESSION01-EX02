# Bài giải: Tính năng "Đặt lại đơn cũ" (ShopeeFood)

## Bước 1: Tính tiền (khung `Ghi chú`)

### 1. Tiền món sau khi loại món hết hàng

| Món | Số lượng | Đơn giá hôm nay | Thành tiền |
|---|---|---|---|
| Cơm gà | 2 | 48.000đ | 96.000đ |
| Nước cam | 1 | 20.000đ | 20.000đ |
| Trà đá | 1 | hết hàng | loại, không tính |

Tiền món = 96.000đ + 20.000đ = **116.000đ**

### 2. Giảm phí giao hàng

- Điều kiện: tiền món từ 100.000đ trở lên.
- 116.000đ ≥ 100.000đ nên **được giảm 15.000đ**.
- Phải so sánh sau khi đã loại Trà đá. Ở đây vẫn đạt.
- Phí giao hàng sau giảm: 22.000đ − 15.000đ = 7.000đ.

### 3. Tổng thanh toán

Tổng = 116.000đ + 22.000đ − 15.000đ = **123.000đ**

### Đoạn dán vào khung `Ghi chú`

```
BƯỚC 1: TÍNH TIỀN

Tiền món (đã loại Trà đá hết hàng):
2 × 48.000đ + 20.000đ = 96.000đ + 20.000đ = 116.000đ

Điều kiện giảm phí giao hàng:
Tiền món từ 100.000đ trở lên được giảm 15.000đ
116.000đ ≥ 100.000đ nên ĐƯỢC giảm 15.000đ

Phí giao hàng sau giảm: 22.000đ − 15.000đ = 7.000đ

Tổng thanh toán:
116.000đ + 22.000đ − 15.000đ = 123.000đ
```

---

## Bước 2: User Flow (6 ô chữ nhật, 1 hình thoi)

```mermaid
flowchart TD
    A["1. Bấm Đặt lại đơn<br/>(Lịch sử đơn hàng)"] --> B["2. Kiểm tra từng món<br/>(tồn kho, giá hôm nay)"]
    B --> C{"Món còn hàng?"}
    C -- Hết --> D["3. Loại món khỏi giỏ<br/>và hiện thông báo"]
    C -- Còn --> E["4. Giữ món trong giỏ<br/>(giá đổi: hiện cũ và mới)"]
    D --> F["5. Màn hình Xem lại giỏ"]
    E --> F
    F --> G["6. Đặt đơn · 123.000đ"]
```

---

## Bước 3: Wireframe màn hình Xem lại giỏ (đen, trắng, xám)

```
┌─────────────────────────────────────┐
│ ←  Xem lại giỏ                      │
├─────────────────────────────────────┤
│ ⓘ Trà đá đã hết hàng và được gỡ     │
│   khỏi giỏ.                         │
├─────────────────────────────────────┤
│ [ảnh] Cơm gà × 2                    │
│       45.000đ → 48.000đ    96.000đ  │
│       (nhãn: Giá đã thay đổi)       │
│ [ảnh] Nước cam × 1                  │
│       20.000đ              20.000đ  │
├─────────────────────────────────────┤
│ ? Vì sao giá món thay đổi?          │
│ ☎ Cần trợ giúp? Liên hệ hỗ trợ      │
├─────────────────────────────────────┤
│ Tiền món                  116.000đ  │
│ Phí giao hàng              22.000đ  │
│ Giảm phí giao hàng        −15.000đ  │
│ Tổng thanh toán           123.000đ  │
├─────────────────────────────────────┤
│ [      Đặt đơn · 123.000đ      ]    │  ← cao 56dp
└─────────────────────────────────────┘
```


