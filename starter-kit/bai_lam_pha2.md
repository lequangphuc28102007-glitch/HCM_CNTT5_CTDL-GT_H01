# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Lê Quang Phúc
- **Lớp:** CNTT5
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** GEMINI
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/9ufqtAEecVHw

## 4.6. Máy rời hàng chờ

> Chấm trực tiếp trên file phonedoc/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file phonedoc/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
2 passed in 0.01s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("BH-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có BH-111, máy đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng BH-111, BH-222, BH-333; máy cuối rời hàng, sau đó thêm BH-444
   roi_hang trả True; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm BH-444: to_list() = ['BH-111', 'BH-222', 'BH-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng BH-111, BH-222; gọi roi_hang("BH-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['BH-111', 'BH-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | |
| TH2. Hàng chỉ có 1 máy, máy đó rời hàng | Đúng | |
| TH3. Máy cuối rời hàng, sau đó thêm 1 máy mới | Sai | Khi xóa node cuối `BH-333` (hàng còn từ 2 máy trở lên), điều kiện `if self.head is None:` sai nên `self.tail` không cập nhật về node đứng trước (`BH-222`) mà vẫn trỏ vào `BH-333` đã gỡ; do đó khi gọi `enqueue("BH-444")`, node mới bị nối vào node cũ đã tách khỏi hàng khiến `to_list()` chỉ còn `['BH-111', 'BH-222']` dù `size()` là `3`. |
| TH4. Mã bảo hành không có trong hàng | Đúng | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Trong trường hợp xấu nhất (node cần tìm nằm ở cuối hàng hoặc không có trong hàng), thuật toán phải duyệt tuần tự qua toàn bộ `n` node từ `head`. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Khi đã có con trỏ tới node cần gỡ và node đứng trước, thao tác gỡ chỉ thực hiện một số hữu hạn phép gán con trỏ (`prev.next`, `head`, `tail`) và giảm `_size`, không phụ thuộc vào `n`. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, độ phức tạp xấu nhất của cả `roi_hang` vẫn là O(n) vì O(n) + O(1) = O(n). Danh sách liên kết đôi chỉ giúp truy ngược về node đứng trước trong O(1) để phục vụ thao tác gỡ node (vốn đã là O(1) khi đã biết node trước), nhưng không cải thiện bước tìm node có giá trị `value` nên vẫn phải duyệt tuần tự qua tối đa `n` phần tử.