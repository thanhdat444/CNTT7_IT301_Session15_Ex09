# PHÂN TÍCH – Bài 9: Bảng xếp hạng Shop nổi bật Lazada

## 1. Phân tích Input/Output

### 1.1. `add(code, rating)`

| Thành phần | Nội dung |
|---|---|
| Input | `code`: chuỗi mã shop; `rating`: số nguyên hoặc số thực từ 0 đến 5 |
| Output khi thành công | Chuỗi `Đã thêm SL101: 4.6 sao` |
| Mã sai định dạng | Chuỗi `Mã không hợp lệ: <mã đã chuẩn hóa>` |
| Điểm ngoài [0, 5] | Chuỗi `Điểm không hợp lệ: <điểm>` |
| Mã đã tồn tại | Chuỗi `Shop đã có: <mã đã chuẩn hóa>` |

Thứ tự kiểm tra bắt buộc: chuẩn hóa và kiểm tra mã → kiểm tra điểm → kiểm tra trùng. Vì vậy, nếu mã và điểm cùng sai thì thông báo mã không hợp lệ được trả về trước.

### 1.2. `update(code, rating)`

| Thành phần | Nội dung |
|---|---|
| Input | `code`: chuỗi mã shop; `rating`: điểm mới từ 0 đến 5 |
| Output khi thành công | `Đã cập nhật SL105: 3.8 -> 4.95 sao` |
| Điểm ngoài [0, 5] | `Điểm không hợp lệ: <điểm>` |
| Không tìm thấy shop | `Không có shop <mã đã chuẩn hóa>` |

Kiểm tra điểm trước khi tra mã shop. Nếu điểm sai thì trả thông báo ngay, không thay đổi dữ liệu.

### 1.3. `top(k)`

| Thành phần | Nội dung |
|---|---|
| Input | `k`: số nguyên chỉ số lượng shop muốn lấy |
| Output | Danh sách chuỗi, ví dụ `["1. SL102 4.9 sao", ...]` |
| `k <= 0` | Danh sách rỗng `[]` |
| `k` lớn hơn số shop | Trả về toàn bộ shop hiện có |

### 1.4. `rank_of(code)`

| Thành phần | Nội dung |
|---|---|
| Input | `code`: chuỗi mã shop, có thể viết thường hoặc có khoảng trắng |
| Output khi tìm thấy | `SL103 đứng thứ 2/4` |
| Không tìm thấy | `Không có shop SL777` |

Mã luôn được chuẩn hóa trước khi tra cứu.

## 2. Thiết kế cấu trúc dữ liệu

Sử dụng hai cấu trúc:

- `self._ranking`: List chứa các tuple `(code, rating)`. List luôn được giữ đúng thứ tự xếp hạng.
- `self._shops`: Dictionary có dạng `{code: rating}`. Dictionary giúp kiểm tra mã trùng và tìm điểm hiện tại nhanh.

Không dùng `sort()`, `sorted()` hoặc `insert()`.

### 2.1. Quy tắc so sánh

Shop A đứng trước shop B khi:
1. Điểm A lớn hơn điểm B; hoặc
2. Hai điểm bằng nhau và mã A nhỏ hơn mã B theo thứ tự từ điển.

Mã giả:

```text
SO_SANH(a, b):
    NẾU a.rating != b.rating:
        TRẢ VỀ a.rating > b.rating
    NGƯỢC LẠI:
        TRẢ VỀ a.code < b.code
```

Ví dụ: `SL101`, `SL105`, `SL109` cùng 4.6 sao thì thứ tự là `SL101`, `SL105`, `SL109`.

### 2.2. Tìm vị trí chèn

Dùng tìm kiếm nhị phân trên List đã có thứ tự:
- `left = 0`, `right = số shop`.
- Lấy `mid = (left + right) // 2`.
- Nếu phần tử ở `mid` đứng trước shop mới thì tìm bên phải.
- Ngược lại tìm bên trái.
- Khi `left == right`, đó là vị trí chèn.

Sau khi tìm vị trí, thêm một phần tử ở cuối List bằng `append()`, dịch các phần tử phía sau sang phải bằng vòng lặp, rồi gán shop mới vào vị trí tìm được. Không dùng `insert()`.

## 3. Giải thuật `update`

### 3.1. Các bước

- **B1:** Kiểm tra `rating` có nằm trong khoảng 0 đến 5 không. Nếu sai, trả thông báo lỗi và dừng.
- **B2:** Chuẩn hóa `code` bằng `normalize`.
- **B3:** Kiểm tra mã trong Dictionary `_shops`. Nếu không có, trả `Không có shop ...`.
- **B4:** Lấy điểm cũ của shop.
- **B5:** Tìm shop trong List `_ranking` và xóa nó bằng cách dịch các phần tử phía sau sang trái.
- **B6:** Cập nhật điểm mới trong Dictionary.
- **B7:** Tìm vị trí mới bằng tìm kiếm nhị phân.
- **B8:** Chèn shop trở lại List tại vị trí mới bằng cách dịch phần tử.
- **B9:** Trả thông báo cập nhật.

### 3.2. Vì sao phải xóa shop trước khi chèn lại?

Nếu chỉ chèn bản ghi mới mà không xóa bản ghi cũ, một shop sẽ xuất hiện hai lần. Điều này làm sai số lượng shop và khiến các shop khác bị sai hạng. Vì vậy phải bỏ bản ghi cũ, cập nhật điểm rồi mới chèn lại đúng vị trí.

### 3.3. Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu update]) --> B{Điểm từ 0 đến 5?}
    B -- Không --> C[Trả thông báo điểm không hợp lệ]
    B -- Có --> D[Chuẩn hóa mã shop]
    D --> E{Mã có trong Dictionary?}
    E -- Không --> F[Trả Không có shop]
    E -- Có --> G[Lấy điểm cũ]
    G --> H[Xóa shop khỏi List]
    H --> I[Cập nhật điểm trong Dictionary]
    I --> J[Tìm vị trí mới bằng tìm kiếm nhị phân]
    J --> K[Dịch phần tử và chèn shop]
    K --> L[Trả thông báo cập nhật]
    C --> M([Kết thúc])
    F --> M
    L --> M
```

## 4. Chạy tay bảy lệnh `add`

Bảng được ghi theo thứ tự từ điểm cao xuống thấp; nếu bằng điểm thì mã nhỏ hơn đứng trước.

| Lệnh | Input | Kết quả | Bảng sau lệnh |
|---|---|---|---|
| 1 | `add("SL101", 4.6)` | Thành công | `SL101(4.6)` |
| 2 | `add("SL102", 4.9)` | Thành công | `SL102(4.9), SL101(4.6)` |
| 3 | `add(" sl103 ", 4.6)` | Thành công sau chuẩn hóa | `SL102(4.9), SL101(4.6), SL103(4.6)` |
| 4 | `add("SL1A4", 4.0)` | Mã không hợp lệ | Không đổi |
| 5 | `add("SL104", 5.3)` | Điểm không hợp lệ | Không đổi |
| 6 | `add("SL101", 3.0)` | Shop đã có | Không đổi |
| 7 | `add("SL105", 3.8)` | Thành công | `SL102(4.9), SL101(4.6), SL103(4.6), SL105(3.8)` |

## 5. Bộ dữ liệu kiểm thử

Các kết quả mong đợi dưới đây được xác định theo quy tắc đề bài trước khi chạy chương trình.

| STT | Thao tác | Kết quả mong đợi | Kết quả chạy thật |
|---:|---|---|---|
| 1 | Thêm `(" sl103 ", 4.6)` | `Đã thêm SL103: 4.6 sao` | Đối chiếu khi chạy |
| 2 | Thêm `("SL1A4", 4.0)` | `Mã không hợp lệ: SL1A4` | Đối chiếu khi chạy |
| 3 | Thêm `("SL104", 5.3)` | `Điểm không hợp lệ: 5.3` | Đối chiếu khi chạy |
| 4 | Thêm `("SL101", 4.6)` hai lần | Lần hai: `Shop đã có: SL101` | Đối chiếu khi chạy |
| 5 | Thêm `SL109`, `SL101`, `SL105` cùng 4.6 | Thứ tự: `SL101, SL105, SL109` | Đối chiếu khi chạy |
| 6 | Cập nhật shop cuối bảng lên 4.95 | Shop lên đúng hạng đầu, không trùng | Đối chiếu khi chạy |
| 7 | Cập nhật điểm thành -1 hoặc 7 | Báo điểm không hợp lệ, bảng không đổi | Đối chiếu khi chạy |
| 8 | Cập nhật `SL999` | `Không có shop SL999` | Đối chiếu khi chạy |
| 9 | `top(0)` và `top(10)` khi có 4 shop | `[]` và danh sách đủ 4 shop | Đối chiếu khi chạy |
| 10 | 1.000 shop, 2.000 lần cập nhật | Hoàn thành dưới 3 giây và thứ tự đúng | Đối chiếu khi chạy trên máy |

Có thể kiểm tra thứ tự bằng cách duyệt từng cặp phần tử liên tiếp: phần tử trước phải có điểm lớn hơn, hoặc nếu bằng điểm thì mã phải nhỏ hơn.

## 6. Độ phức tạp

Gọi `n` là số shop, `k` là số dòng yêu cầu lấy.

| Phương thức | Thời gian | Bộ nhớ phụ | Lý do |
|---|---:|---:|---|
| `add` | O(n) | O(1) phụ trợ, O(n) lưu shop mới | Dictionary kiểm tra trùng trung bình O(1), tìm vị trí O(log n), nhưng dịch List tối đa O(n). |
| `update` | O(n) | O(1) phụ trợ | Tìm và xóa shop trong List O(n), tìm vị trí O(log n), dịch để chèn O(n). |
| `top` | O(min(k, n)) | O(min(k, n)) | Chỉ duyệt và tạo danh sách kết quả cần trả về. |
| `rank_of` | O(n) | O(1) | Duyệt List để tìm vị trí của shop. |

Dictionary `_shops` chiếm O(n) bộ nhớ lưu trữ. List `_ranking` cũng chiếm O(n). Đây là bộ nhớ lưu dữ liệu chính, không phải bộ nhớ phụ của riêng một thao tác.

### So sánh với việc chạy Insertion Sort toàn bảng sau mỗi lần cập nhật

| Cách làm | Chi phí mỗi lần cập nhật |
|---|---:|
| Xóa shop và chèn đúng vị trí | O(n) |
| Xếp lại toàn bộ bằng Insertion Sort | O(n²) trong trường hợp xấu |

Giải pháp duy trì bảng đã xếp chỉ cần xử lý vị trí của shop thay đổi. Tìm kiếm nhị phân giúp tìm vị trí nhanh O(log n), còn thao tác dịch List vẫn có thể mất O(n). Vì vậy tổng thời gian `update` là O(n), phù hợp hơn việc xếp lại toàn bộ bảng bằng Insertion Sort.

## 7. Cách chạy và kiểm tra

Mở Terminal tại thư mục chứa hai file và chạy:

```bash
python xep_hang_shop.py
```

Chạy bộ test có sẵn:

```bash
pytest -q
```

Kịch bản chính phải in đúng:

```text
Đã thêm SL101: 4.6 sao
Đã thêm SL102: 4.9 sao
Đã thêm SL103: 4.6 sao
Mã không hợp lệ: SL1A4
Điểm không hợp lệ: 5.3
Shop đã có: SL101
Đã thêm SL105: 3.8 sao
1. SL102 4.9 sao
2. SL101 4.6 sao
3. SL103 4.6 sao
Đã cập nhật SL105: 3.8 -> 4.95 sao
Không có shop SL999
SL103 đứng thứ 4/4 | SL105 đứng thứ 1/4
[] 4
```

**Lưu ý:** Kết quả `pytest -q` phụ thuộc vào 6 test có sẵn trong thư mục bài tập. Cần chạy trực tiếp trong thư mục đó để xác nhận.
