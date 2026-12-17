# Phân tích lỗi - Bài 8: Lỗi bộ nhớ đệm báo giá cước của Xanh SM

## 1. Chạy tay `quote` của mã hiện tại trên bốn lần hỏi giá đầu tiên

| Lần | Lệnh gọi | Khóa `key = int(distance_km)` | Có gọi dịch vụ không? | Giá trả về | `_cache` sau khi chạy |
|---|---|---|---|---|---|
| 1 | `quote(5.2, "Bike")` | `5` | Có (chưa có khóa `5`) | `35400` | `{5: 35400}` |
| 2 | `quote(5.2, "Car")` | `5` | Không (đã có khóa `5`) | `35400` | `{5: 35400}` |
| 3 | `quote(5.8, "Bike")` | `5` | Không (đã có khóa `5`) | `35400` | `{5: 35400}` |
| 4 | `quote(5.24, "Bike")` | `5` | Không (đã có khóa `5`) | `35400` | `{5: 35400}` |

## 2. Vì sao `Car` 5,2 km trả giá của `Bike`? Khóa thiếu thông tin gì? Vì sao không dùng `list`?

- **Nguyên nhân:** Mã hiện tại chỉ dùng `key = int(distance_km)` nên khóa chỉ là số nguyên `5`. Khi hỏi `Bike` 5,2 km trước, hệ thống lưu `self._cache[5] = 35400`. Đến khi hỏi `Car` 5,2 km, khóa vẫn là `5` (đã tồn tại trong `dict`), nên nó trả ngay giá của `Bike` mà không gọi dịch vụ.
- **Thông tin khóa bị thiếu:** Thiếu loại xe (`vehicle`) và thiếu phần thập phân của quãng đường đã làm tròn tới 0,1 km (`round(distance_km, 1)`).
- **Vì sao không dùng list `[quãng đường, loại xe]` làm khóa:** Trong Python, `dict` dựa trên bảng băm (hash table) nên khóa bắt buộc phải là kiểu **hashable** (bất biến). `list` là kiểu khả biến (**mutable**), không có hàm băm cố định nên sẽ ném lỗi `TypeError: unhashable type: 'list'`. Ngược lại, `tuple` là kiểu bất biến nên hashable và dùng làm khóa `dict` được.

## 3. Phân biệt `int(distance_km)` và `round(distance_km, 1)`

| Quãng đường | `int(distance_km)` | `round(distance_km, 1)` |
|---|---|---|
| `5.2` | `5` | `5.2` |
| `5.24` | `5` | `5.2` |
| `5.8` | `5` | `5.8` |
| `5.25` | `5` | `5.2` (Python làm tròn nửa về số chẵn - Banker's rounding) |

- Với `int(distance_km)`: Cả 4 quãng đường `5.2`, `5.24`, `5.8`, `5.25` đều bị cắt phần thập phân thành khóa `5` và **trùng nhau hoàn toàn**.
- Với `round(distance_km, 1)`: `5.2`, `5.24`, và `5.25` trùng khóa `5.2`; còn `5.8` có khóa riêng là `5.8`.

## 4. Hậu quả nếu gọi dịch vụ với quãng đường gốc thay vì quãng đường đã làm tròn

- Nếu gọi `self._service.price(distance_km, vehicle)` với quãng đường gốc, giá lưu trong cache sẽ **phụ thuộc vào thứ tự gọi** (ai hỏi trước thì giá ứng với quãng đường lẻ của người đó sẽ được lưu làm giá chuẩn cho cả nhóm khóa).
- **Ví dụ hai thứ tự khác nhau cho cùng khóa `(5.2, "Car")`:**
  - *Thứ tự 1:* Hỏi `5.2` km trước → dịch vụ tính với `5.2`: `(20000 + 13600 * 5.2) = 90720` → làm tròn `90700`. Khi người sau hỏi `5.24` km vẫn nhận `90700`.
  - *Thứ tự 2:* Hỏi `5.24` km trước → dịch vụ tính với `5.24`: `(20000 + 13600 * 5.24) = 91264` → làm tròn `91300`. Khi người sau hỏi `5.2` km lại nhận `91300` (sai giá!).

## 5. Vì sao `self._cache.clear` không xóa gì và không báo lỗi? Sửa thế nào?

- Trong Python, phương thức là một đối tượng (first-class object). Viết `self._cache.clear` chỉ là **tham chiếu đến phương thức** mà không gọi nó thực thi. Về mặt cú pháp, đó là một biểu thức hợp lệ nên Python không báo lỗi.
- **Cách sửa:** Thêm cặp dấu ngoặc tròn `self._cache.clear()` để gọi thực thi phương thức xóa toàn bộ phần tử trong `dict`.

## 6. Số lần gọi dịch vụ và thời gian tiết kiệm được

- **Sau khi sửa:** Kịch bản gọi dịch vụ **4 lần** tổng cộng (3 lần ở giờ thường: `(5.2, "Bike")`, `(5.2, "Car")`, `(5.8, "Bike")`; và 1 lần ở giờ cao điểm sau `reset()`: `(5.2, "Car")`).
- **Nếu không có bộ nhớ đệm:** Phải gọi `1 + 1 + 1 + 1 + 1000 + 1 = 1005` lần.
- **Thời gian tiết kiệm được** (mỗi lần gọi tốn 300 ms):
  - Số lần tiết kiệm: `1005 - 4 = 1001` lần.
  - Tổng thời gian tiết kiệm: `1001 × 300 ms = 300,300 ms = 300.3 giây` (~5 phút).

## 7. Năm bộ dữ liệu thử nghiệm

| Bộ thử | Dữ liệu đầu vào | Kết quả mong đợi |
|---|---|---|
| 1. Cùng quãng đường, hai loại xe | `quote(5.2, "Bike")`, `quote(5.2, "Car")` | `Bike`: `35400`, `Car`: `90700`, `calls = 2`, `size = 2` |
| 2. Hai quãng đường làm tròn về cùng 0,1 km | `quote(5.2, "Bike")`, `quote(5.24, "Bike")` | Cả hai đều trả `35400`, `calls = 1`, `size = 1` |
| 3. Hỏi lại sau `reset()` | `quote(5.2, "Car")`, đổi `surge = 1.5`, gọi `reset()`, rồi `quote(5.2, "Car")` | Trước reset: `90700`; sau reset: `size = 0`, hỏi lại trả `136100`, `size = 1` |
| 4. Giờ cao điểm đổi mà không `reset()` | `quote(5.2, "Car")`, đổi `surge = 1.5` (không gọi `reset()`), rồi `quote(5.2, "Car")` | Vẫn trả giá cũ `90700` (do cache hit), `calls = 1` |
| 5. 1.000 lần hỏi cùng khóa | Vòng lặp 1.000 lần `quote(5.2, "Car")` | Tất cả trả `90700`, `calls = 1`, `size = 1` |

## 8. Bộ nhớ đệm có lớn mãi không? Ước lượng và khi nào không đáng dùng

- Nếu quãng đường giới hạn từ `0.1` đến `50.0` km (bước nhảy `0.1` km) và có `2` loại xe:
  - Số mốc quãng đường: `50 / 0.1 = 500` mốc.
  - Số khóa tối đa: `500 × 2 = 1000` khóa. Bộ nhớ đệm có giới hạn cố định, không lớn mãi (rất nhỏ về mặt RAM).
- **Khi nào bộ nhớ đệm không đáng dùng:**
  - Khi quãng đường hầu như không lặp lại (tỷ lệ cache hit rất thấp).
  - Khi giá thay đổi liên tục theo thời gian thực (mỗi vài giây đổi `surge` một lần) khiến cache bị `reset()` liên tục.
  - Khi không gian khóa quá lớn (ví dụ: không làm tròn quãng đường, hoặc có quá nhiều tham số động như thời tiết, tọa độ GPS chi tiết) gây tốn RAM không cần thiết.
