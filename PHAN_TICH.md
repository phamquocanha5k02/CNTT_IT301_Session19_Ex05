# Phân tích Bài 5: Lỗi máy gom đơn đứng yên khi tra mã tuyến ở GHN

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Danh sách đã sắp xếp: `routes = ["BT-02", "Q1-01", "Q1-07", "Q7-05", "TB-03", "TD-11"]` (chỉ số `0..5`).

| Vòng | `lo` | `hi` | `mid = (lo + hi) // 2` | `routes[mid]` | So với `"TD-11"` | Cập nhật ở code cũ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `5` | `2` | `"Q1-07"` | `"Q1-07" < "TD-11"` | `lo = mid = 2` |
| 2 | `2` | `5` | `3` | `"Q7-05"` | `"Q7-05" < "TD-11"` | `lo = mid = 3` |
| 3 | `3` | `5` | `4` | `"TB-03"` | `"TB-03" < "TD-11"` | `lo = mid = 4` |
| 4 | `4` | `5` | `4` | `"TB-03"` | `"TB-03" < "TD-11"` | `lo = mid = 4` (đứng yên) |
| 5 | `4` | `5` | `4` | `"TB-03"` | `"TB-03" < "TD-11"` | `lo = mid = 4` (lặp vô hạn) |

- Khi `lo = 4, hi = 5`, phép chia nguyên `(4 + 5) // 2` luôn ra `4`. Vì nhánh trái gán `lo = mid` thay vì `lo = mid + 1`, khoảng `[4, 5]` không bao giờ thu hẹp nữa.

## 2. Câu hỏi soát lỗi trả lời "không"

- Câu hỏi soát lỗi: *"Ở mỗi vòng lặp không tìm thấy `target`, khoảng tìm kiếm `[lo, hi]` có **chắc chắn thu hẹp ít nhất 1 phần tử** hay không?"*
- Ở code cũ, câu trả lời là **Không**, vì cả hai nhánh đều giữ lại `mid` (`lo = mid` và `hi = mid`).

## 3. Lỗi thứ hai (tra AA-00)

- Khi tra `"AA-00"` (nhỏ hơn mọi mã trong `routes`):
  - Vòng 1: `lo = 0, hi = 5 -> mid = 2 ("Q1-07" > "AA-00") -> hi = 2`
  - Vòng 2: `lo = 0, hi = 2 -> mid = 1 ("Q1-01" > "AA-00") -> hi = 1`
  - Vòng 3: `lo = 0, hi = 1 -> mid = 0 ("BT-02" > "AA-00") -> hi = 0`
  - Vòng 4+: `lo = 0, hi = 0 -> mid = 0 ("BT-02" > "AA-00") -> hi = 0` (lặp vô hạn vì `lo == hi == 0` mà điều kiện `while lo <= hi` vẫn đúng và `hi` không giảm xuống `-1`).

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

- `"Q1-07"` nằm ngay ở `mid` đầu tiên (`2`), trả về ở vòng 1.
- `"BT-02"` (vị trí `0`) và `"Q1-01"` (vị trí `1`) nằm trong các nhánh mà `mid` tình cờ chạm đúng trước khi khoảng co về kích thước 1 hoặc 2 bị kẹt.

## 5. Vì sao hàm sau khi sửa luôn dừng

- Sau khi sửa thành `lo = mid + 1` và `hi = mid - 1`:
  - Độ dài đoạn tìm kiếm $L = hi - lo + 1$.
  - Nếu `routes[mid] < target`: `lo_new = mid + 1` $\Rightarrow L_{new} = hi - mid \le \lfloor L/2 \rfloor < L$.
  - Nếu `routes[mid] > target`: `hi_new = mid - 1` $\Rightarrow L_{new} = mid - lo \le \lfloor L/2 \rfloor < L$.
- Vì $L$ là số nguyên giảm nghiêm ngặt sau mỗi vòng, vòng lặp `while lo <= hi` chắc chắn kết thúc (tìm thấy hoặc `lo > hi` trả về `None`).

## 6. Số vòng nhiều nhất với 500 tuyến

- Với $N = 500$, số vòng lặp tối đa trong trường hợp xấu nhất là $\lfloor \log_2 500 \rfloor + 1 = 8 + 1 = 9$ vòng.

## 7. Độ phức tạp

- Thời gian: $O(\log N)$ trong trường hợp trung bình và xấu nhất; $O(1)$ trong trường hợp tốt nhất (trúng `mid` đầu tiên).
- Không gian phụ: $O(1)$ (tìm kiếm nhị phân lặp tại chỗ).

## 8. Bộ dữ liệu thử

- Đã kiểm chứng qua `python3 gom_tuyen.py` và `python3 -m pytest -q` (`4 passed in 0.01s`):
  - Giữa/đầu/cuối: `"Q1-07" -> 2`, `"BT-02" -> 0`, `"Q1-01" -> 1`, `"TD-11" -> 5`
  - Không tồn tại: `"Q2-04" -> None`, `"AA-00" -> None`, `"ZZ-99" -> None`
  - Danh sách rỗng `[]` và danh sách 1 phần tử `[x]`.
