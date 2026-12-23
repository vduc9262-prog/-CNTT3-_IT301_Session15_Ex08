# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

Ban đầu: `self._cache = {}`. Mã cũ tạo khóa bằng `int(distance_km)`, vì vậy cả 4 lần hỏi dưới đây đều có khóa `5`.

| Lần hỏi | Khóa | Gọi dịch vụ? | _cache sau lần hỏi |
|---|---|---|---|
| `quote(5.2, "Bike")` | `5` | Có, tính được 35400 | `{5: 35400}` |
| `quote(5.2, "Car")` | `5` | Không, lấy giá Bike đã lưu | `{5: 35400}` |
| `quote(5.8, "Bike")` | `5` | Không, lấy giá đã lưu | `{5: 35400}` |
| `quote(5.24, "Bike")` | `5` | Không, lấy giá đã lưu | `{5: 35400}` |

Kết luận: khóa chỉ có quãng đường đã bị cắt phần thập phân và không có loại xe. Vì vậy các yêu cầu khác nhau bị xem là cùng một yêu cầu.

## 2. Khóa thiếu loại xe; vì sao không dùng list

Giá cước phụ thuộc vào cả quãng đường và loại xe. Khóa cũ chỉ dùng `int(distance_km)`, nên Bike và Car cùng 5.2 km đều có khóa `5`. Khi hỏi Car, chương trình lấy nhầm giá Bike đã lưu.

Cần dùng tuple gồm quãng đường làm tròn và loại xe:

```python
key = (round(distance_km, 1), vehicle)
```

Ví dụ: `(5.2, "Bike")` và `(5.2, "Car")` là hai khóa khác nhau.

Không dùng list như `[5.2, "Bike"]` vì list không hashable, không thể làm khóa của dictionary; dùng list sẽ gây `TypeError: unhashable type: 'list'`. Tuple chứa các phần tử hashable thì có thể dùng làm khóa.

## 3. int hay round

`int()` bỏ phần thập phân, còn `round(x, 1)` làm tròn đến một chữ số thập phân.

| Quãng đường | `int(distance_km)` | `round(distance_km, 1)` |
|---|---:|---:|
| 5.2 | 5 | 5.2 |
| 5.24 | 5 | 5.2 |
| 5.8 | 5 | 5.8 |
| 5.25 | 5 | 5.2 |

Với `int()`, cả bốn quãng đường đều thành khóa `5`. Với `round(x, 1)`, 5.2, 5.24 và 5.25 cùng thành 5.2; 5.8 thành 5.8. Python dùng quy tắc làm tròn ties-to-even nên `round(5.25, 1)` cho kết quả `5.2`.

## 4. Gọi dịch vụ với quãng đường nào

Theo đặc tả, phải gọi dịch vụ với quãng đường đã làm tròn, không phải quãng đường gốc. Nếu khóa được làm tròn nhưng dịch vụ nhận quãng đường gốc, giá lưu sẽ phụ thuộc vào yêu cầu nào đến trước.

Ví dụ, 5.21 km và 5.24 km cùng có khóa quãng đường 5.2:
- Nếu hỏi 5.21 trước, dịch vụ tính và lưu giá theo 5.21; lần hỏi 5.24 lấy lại giá đó.
- Nếu hỏi 5.24 trước, dịch vụ tính và lưu giá theo 5.24; lần hỏi 5.21 lấy lại giá khác.

Vì vậy cần tính `rounded_distance = round(distance_km, 1)` rồi dùng giá trị này cho cả khóa và lời gọi `price(rounded_distance, vehicle)`.

## 5. clear và clear()

`self._cache.clear` chỉ truy cập/lấy tham chiếu đến phương thức `clear`, không thực thi phương thức. Python không báo lỗi vì biểu thức này hợp lệ, dù nó không tạo ra tác dụng.

Phải gọi phương thức bằng dấu ngoặc:

```python
self._cache.clear()
```

Lệnh này xóa toàn bộ các cặp khóa-giá trong dictionary.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Sau khi sửa:
- 4 lần hỏi đầu tiên tạo 3 khóa khác nhau nên gọi dịch vụ 3 lần.
- 1.000 lần hỏi lại Car 5.2 km dùng lại khóa đã có, không gọi thêm.
- Sau khi đổi `surge` và gọi `reset()`, hỏi Car 5.2 km gọi dịch vụ thêm 1 lần.

Tổng cộng khi có Cache: **4 lần gọi dịch vụ**.

Nếu không có Cache, cả 4 lần đầu, 1.000 lần hỏi lặp và 1 lần sau reset đều gọi dịch vụ: **1.005 lần**.

Số lần gọi tiết kiệm: `1005 - 4 = 1001` lần.

Nếu mỗi lần gọi mất 300 ms, thời gian tiết kiệm cộng dồn là:

`1001 * 300 = 300300 ms = 300.3 giây` (khoảng 5 phút 0,3 giây).

## 7. Kích thước bộ nhớ đệm

Quãng đường từ 0.1 km đến 50 km, cách nhau 0.1 km, có:

`50 / 0.1 = 500` mức quãng đường.

Có 2 loại xe nên số khóa tối đa theo phạm vi giả định là:

`500 * 2 = 1000` khóa.

Cache có thể tăng mãi nếu ứng dụng tiếp tục nhận các khóa mới và không có chính sách xóa/giới hạn. Cache không đáng dùng khi dữ liệu ít được hỏi lại, dịch vụ tính rất nhanh, dữ liệu thay đổi liên tục, hoặc chi phí lưu trữ/quản lý lớn hơn lợi ích tăng tốc.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Hỏi `quote(5.2, "Bike")`, rồi `quote(5.2, "Car")` | Giá lần lượt 35400 và 90700; 2 lần gọi dịch vụ; 2 khóa | Đạt: khóa `(5.2, "Bike")` và `(5.2, "Car")` riêng biệt |
| Hỏi `quote(5.2, "Bike")`, rồi `quote(5.24, "Bike")` | Cùng giá 35400; chỉ gọi dịch vụ 1 lần; 1 khóa | Đạt: cả hai cùng khóa `(5.2, "Bike")` |
| Hỏi Bike 5.2 km, gọi `reset()`, rồi hỏi lại Bike 5.2 km | Dịch vụ được gọi 2 lần; sau lần hỏi thứ hai Cache có 1 khóa | Đạt: `reset()` xóa khóa cũ nên lần hỏi sau gọi dịch vụ lại |
| Hỏi Bike 5.2 km, đổi `surge = 1.5` nhưng không reset, rồi hỏi lại | Cache vẫn trả giá cũ 35400; dịch vụ không được gọi thêm. Đây là hành vi sai nếu cần giá cao điểm | Đạt bài kiểm thử lỗi: chứng minh phải reset sau khi surge thay đổi |
| Hỏi `quote(5.2, "Car")` 1.000 lần trên Cache rỗng | Dịch vụ chỉ được gọi 1 lần; Cache có 1 khóa | Đạt: 1 lần gọi dịch vụ, 1 khóa |

## Kết luận

Đã xác định ba lỗi: khóa thiếu loại xe, dùng `int()` làm mất phần thập phân và gọi `clear` thiếu dấu ngoặc. Cách sửa là tạo khóa tuple `(round(distance_km, 1), vehicle)`, gọi dịch vụ bằng quãng đường đã làm tròn và thực thi `self._cache.clear()`. Cách làm này đảm bảo mỗi yêu cầu khác nhau có giá riêng, các yêu cầu tương đương dùng lại kết quả và giá cũ được xóa khi hệ số giờ cao điểm thay đổi.
