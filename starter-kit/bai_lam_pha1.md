# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lê Quang Phúc
- **Lớp:** CNTT5
- **Link repository:** 
- **Hệ điều hành (Windows/macOS):** window
- **Phiên bản Python (gõ `python --version`):** 3.14

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may |O(n) | phải duyệt hết các phân tử của ds_may|
| loc_trung |O(n^2) | phải duyệt các phần tử từ đầu 2 lần|
| goi_het |O(n^2) | vòng lặp while chạy m goi cho ds_cho.pop(0) đều tốn o(n) để dịch chuyển toàn bộ các phần từ còn lại lên trước|

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
print(la_doi_xung("ABBA"))
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân
trường hợp ABBA phần tử cuối cùng là 0 mà trường hợp cơ sở đẻ kiểm tra là 1, bỏ qua trường hợp 0 nên python không biết lấy 0 ở đâu nên báo lỗi IndexError: string index out of range

