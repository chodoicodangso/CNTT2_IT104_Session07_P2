# P2 - Đo hộp

`.page` rộng 90%: ở 390px là `351px` (cách trái màn hình `19.5px`); ở 1280px là `1152px` (cách trái `64px`).

## 1 & 2. Bảng đo (viền / nội dung / cách trái `.page`)

| Khối | Dự đoán 390px | Dự đoán 1280px | Đo được | Đúng/Sai |
|---|---|---|---|---|
| `.room-b` | 351 / 315 / 0 | 1152 / 1116 / 0 | như dự đoán | Đúng |
| `.room-a` | 387 / 351 / 0 (`351+32+4`) | 1188 / 1152 / 0 (`1152+36`) | như dự đoán | Đúng |
| `.room-c` | 330.8 / 280.8 / 10.1 (`351×80%=280.8; +48+2=330.8; (351-330.8)/2=10.1`) | 971.6 / 921.6 / 90.2 (`1152×80%=921.6; +50=971.6; (1152-971.6)/2=90.2`) | như dự đoán | Đúng |
| `.room-d` | 300 / 252 / 25.5 (`300-40-8=252; (351-300)/2=25.5`) | 300 / 252 / 426 (`(1152-300)/2=426`) | như dự đoán | Đúng |
| `.room-e` | 351 / 291 / 0 (`width:auto; 351-60=291`) | 1152 / 1092 / 0 (`1152-60=1092`) | như dự đoán | Đúng |
| `.note-box` | 207.5 / 175.5 / 143.5 (`351×50%=175.5; +32=207.5; 351-207.5=143.5`) | 608 / 576 / 544 (`1152×50%=576; +32=608; 1152-608=544`) | như dự đoán | Đúng |

## 3. Cuộn ngang & mất viền
- **Cuộn ngang (390px):** `.room-a` (dùng `content-box`, rộng `387px`). Mép phải ở `19.5 + 387 = 406.5px` (lố 390px).
- **`.room-e` không có viền:** `border: 3px #8a5a2b` thiếu kiểu nét (`solid`), mặc định thành `none` nên viền = 0.

## 4. Thêm `* { box-sizing: border-box; }`
- **Đổi kích thước:** `.room-a` (351 / 1152, hết cuộn ngang), `.room-c` (280.8 / 921.6), `.note-box` (175.5 / 576) — vì trước đó dùng `content-box`, giờ `width` gồm cả padding/border.
- **Không đổi:** `.room-b`, `.room-d` (đã có `border-box`) và `.room-e` (`width: auto` nên tự vừa `.page`).
