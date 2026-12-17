# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:**Lê Minh Hoàng
- **Lớp:**CNTT2
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**Windows
- **Phiên bản Python (gõ `python --version`):**3.14.6

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_don_giat | O(n) | Trong trường hợp xấu nhất (đơn ở cuối danh sách hoặc không tồn tại), vòng lặp `for` phải duyệt qua toàn bộ `n` phần tử. |
| loc_trung | O(n^2) | Vòng lặp `for` chạy `n` lần và ở mỗi lần, toán tử `not in` trên list `ket_qua` lại phải duyệt tuyến tính tối đa `n` phần tử. |
| goi_het | O(n^2) | Vòng lặp `while` chạy `n` lần và mỗi lệnh `ds_cho.pop(0)` phải dồn tất cả các phần tử còn lại sang trái mất O(n). |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
(Ghi mã đã thử vào đây – xoá dòng này)

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
