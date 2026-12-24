 Phân tích và thiết kế: bộ sắp xếp kết quả tìm chuyến FUTA

 1. Phân tích Input / Output

| Hàm | Đầu vào | Trả về khi chạy bình thường | Trường hợp biên / bẫy |
|---|---|---|---|
| `merge_sort_by(items, key)` | `items`: list các phần tử bất kỳ; `key`: hàm nhận một phần tử và trả khóa có thể so sánh | Một list mới gồm các phần tử theo thứ tự tăng dần của `key(item)` | List rỗng trả list rỗng mới; một phần tử trả list mới có cùng phần tử; khóa bằng nhau giữ thứ tự ban đầu; list đầu vào không bị đổi |
| `sort_trips(trips, criterion)` | `trips`: list tuple `(mã: str, giờ: str, giá: số, điểm: số)`; `criterion`: chuỗi tiêu chí | List mới; `giá tăng` dùng cột 2 tăng, `giờ sớm` dùng cột 1 tăng, `đánh giá cao` dùng cột 3 giảm | Chuẩn hóa tiêu chí bằng `strip().lower()` trước khi tra `CRITERIA`; không hợp lệ trả chuỗi `Tiêu chí không hợp lệ: <tiêu chí đã chuẩn hóa>`; input rỗng/một chuyến vẫn trả list mới |
| `summary(trips, criterion)` | Cùng kiểu đầu vào như `sort_trips` | Chuỗi `<tiêu chí đã chuẩn hóa>: <mã chuyến theo thứ tự>` | Tiêu chí sai trả đúng thông báo lỗi của `sort_trips`; danh sách rỗng với tiêu chí hợp lệ trả `Không có chuyến`; đầu vào không bị sửa |

Nếu danh sách rỗng đi cùng tiêu chí sai, kiểm tra tiêu chí trước nên trả thông báo lỗi. Mỗi lần chuẩn hóa đều bỏ khoảng trắng ở hai đầu và đổi chữ thường.

 2. Giải thuật `merge_sort_by` và lưu đồ

 Các bước

- **B1.** Tính `key(item)` cho từng phần tử một lần, lưu cặp `(khóa, phần tử)` vào list làm việc. Tạo một list phụ cùng kích thước.
- **B2.** Nếu đoạn đang xét có ít hơn hai phần tử thì kết thúc đoạn đó.
- **B3.** Chia đoạn thành hai nửa tại vị trí giữa.
- **B4.** Đệ quy sắp xếp nửa trái rồi nửa phải.
- **B5.** Trộn hai nửa đã xếp vào list phụ, lần lượt lấy khóa nhỏ hơn.
- **B6.** Khi hai khóa bằng nhau, chọn phần tử bên trái trước; chép đoạn đã trộn về list làm việc.
- **B7.** Sau khi trộn xong toàn bộ, tạo và trả list mới chỉ gồm các phần tử, không trả list cặp trung gian.


**Dòng bảo đảm ổn định** là nhánh so sánh trong `merge_range`: `if not records[right][0] < records[left][0]`. Khi khóa bên phải không nhỏ hơn khóa bên trái (bao gồm trường hợp bằng nhau), phần tử bên trái được chép trước. Mỗi nửa đã giữ đúng thứ tự đầu vào của nó, nên quy tắc này bảo toàn thứ tự đầu vào của các khóa bằng nhau qua mọi lần trộn.

 3. Xếp giảm điểm mà vẫn ổn định

Với `đánh giá cao`, dùng khóa `-điểm` rồi vẫn sắp xếp tăng bằng cùng merge sort. Ví dụ ba chuyến điểm 4.6 theo thứ tự mở bán `FT105, FT103, FT110` đều có khóa -4.6. Quy tắc trộn ổn định giữ nguyên thứ tự đó; các điểm cao hơn có khóa âm nhỏ hơn nên đứng trước.

Nếu xếp điểm tăng rồi đảo ngược list, ba chuyến 4.6 sẽ thành `FT110, FT103, FT105`, sai thứ tự mở bán. Vì vậy không đảo kết quả. Với dữ liệu kịch bản, kết quả giảm đúng là `FT108, FT101, FT102, FT105, FT103, FT110`; nhóm 4.8 (`FT101, FT102`) và 4.6 giữ thứ tự ban đầu.

 4. Cây chia và các lần trộn: `giá tăng`

Đầu vào theo thứ tự mở bán:

```text
[FT105:290, FT101:250, FT108:290, FT103:250, FT102:310, FT110:275]
```

Trộn từ dưới lên theo giá:

1. `[101:250] + [108:290] -> [101:250, 108:290]`.
2. `[105:290] + [101:250, 108:290] -> [101:250, 105:290, 108:290]`. Khi hai giá 290 bằng nhau, FT105 ở nửa trái được giữ trước FT108.
3. `[102:310] + [110:275] -> [110:275, 102:310]`.
4. `[103:250] + [110:275, 102:310] -> [103:250, 110:275, 102:310]`.
5. Trộn hai nửa cuối: `[101:250, 105:290, 108:290] + [103:250, 110:275, 102:310] -> [101:250, 103:250, 110:275, 105:290, 108:290, 102:310]`. FT101 đứng trước FT103 vì cả hai giá 250 bằng nhau và FT101 đến trước trong input.

 5. Bộ dữ liệu thử

| # | Đầu vào / lời gọi | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|
| 1 | Sáu chuyến mẫu, `summary(trips, "giá tăng")` | `giá tăng: FT101, FT103, FT110, FT105, FT108, FT102` | Đúng như mong đợi; kịch bản `python bo_sap_xep.py` in cùng kết quả |
| 2 | Sáu chuyến mẫu, `summary(trips, " Giờ Sớm ")` | `giờ sớm: FT101, FT108, FT102, FT103, FT110, FT105` | Đúng như mong đợi; tên tiêu chí hiển thị đã chuẩn hóa |
| 3 | Sáu chuyến mẫu, `summary(trips, "ĐÁNH GIÁ CAO")` | `đánh giá cao: FT108, FT101, FT102, FT105, FT103, FT110` | Đúng như mong đợi; ba chuyến 4.6 giữ thứ tự FT105, FT103, FT110 |
| 4 | Sáu chuyến mẫu, `sort_trips(trips, " Rẻ ")` | `Tiêu chí không hợp lệ: rẻ` | `Tiêu chí không hợp lệ: rẻ` |
| 5 | `summary([], "giờ sớm")` | `Không có chuyến` | `Không có chuyến` |
| 6 | `sort_trips([FT105], "đánh giá cao")` | List mới chứa đúng tuple FT105 | `new: True`; kết quả chứa đúng tuple FT105 |
| 7 | Sắp xếp list mẫu theo giá rồi kiểm tra list gốc | Thứ tự gốc vẫn là FT105, FT101, FT108, FT103, FT102, FT110 | Đúng thứ tự gốc; test kiểm tra list kết quả cũng là object khác đã đạt |
| 8 | 20.000 chuyến sinh bằng seed 17, `sort_trips(trips, "giá tăng")` | Tăng theo giá, ổn định, thời gian dưới 2 giây | Đo được 0,038789 giây; test giới hạn 2 giây đạt |

Ngoài các kết quả trên, `python -m pytest -q` chạy đủ bộ kiểm thử có sẵn: **5 passed**.

 6. Độ phức tạp

Với `n` chuyến, merge sort chia đôi và trộn toàn bộ phần tử ở mỗi tầng:

- **Thời gian:** `O(n log n)`; mỗi khóa chỉ tính một lần, còn mỗi tầng trộn xử lý tổng cộng `n` phần tử.
- **Bộ nhớ phụ:** `O(n)` cho các cặp khóa/phần tử và list trộn; ngăn xếp đệ quy `O(log n)`. Tổng vẫn là `O(n)`.
- **Ước lượng ở n = 20.000:** `log2(20.000) ≈ 14,29`, khoảng 15 tầng; cận trên số so sánh khi trộn theo cây chia cân bằng là `n × ceil(log2 n) - 2^ceil(log2 n) + 1 = 267.233`, tức khoảng 267 nghìn.
- **Insertion sort trường hợp xấu nhất:** `n(n-1)/2 = 199.990.000` phép so sánh ở 20.000 phần tử, xấp xỉ 200 triệu (khoảng 748 lần cận trên so sánh của merge sort).
