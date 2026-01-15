# Suy luận bằng phép khử với đồng nhất (lab_04)

Dự án Python nhỏ minh họa phép suy luận (resolution) kết hợp đồng nhất trên các mệnh đề đơn giản kiểu first-order.

**Mục đích**
- Mô hình hóa các thuật ngữ, nguyên tử (atom) và mệnh đề dạng phủ định (disjunct).
- Phân tích (parse) các chuỗi biểu diễn mệnh đề thành cấu trúc nội bộ.
- Thực hiện phép suy luận giữa hai mệnh đề kèm đồng nhất để tạo ra resolvent.

**Yêu cầu**
- Python 3.10 trở lên (sử dụng kiểu chú thích hiện đại).

**Cấu trúc kho**
- `items.py` — mô hình dữ liệu: các lớp `Term`, `Atom`, `Disjunct` và các phương thức `copy`/`__repr__`.
- `utils.py` — `create_disjunct(exp: str)` để phân tích chuỗi mệnh đề thành đối tượng `Disjunct`.
- `unification.py` — lớp `Unification`: đồng nhất hai mệnh đề và tạo resolvent.
- `main.py` — ví dụ cơ sở tri thức, vòng lặp suy luận chính và chương chạy.
- `report/` — báo cáo LaTeX và mã nguồn đính kèm (không cần để chạy ví dụ).

**Khởi động nhanh**
Mở PowerShell trong thư mục dự án và chạy:

```powershell
python -u "d:\bmstu-expert-systems\lab_04\main.py"
```

Hoặc từ thư mục dự án:

```powershell
python -u main.py
```

Chương trình sẽ in ra cơ sở tri thức, sau đó hiển thị từng bước đồng nhất và kết quả resolvent cuối cùng.

**Cách hoạt động (tổng quan)**
- `utils.create_disjunct` nhận chuỗi như `"~P1(A, B, C)"` hoặc
  `"P2(x1, y1)| P5(z1) | ~P6(w1)"` và tạo `Disjunct` chứa `Atom` và `Term`.
- `items.Term` phân biệt hằng (constant) và biến (variable) dựa trên ký tự đầu tiên (viết hoa → hằng).
- `Unification.unificateDisjunct(left, right)` tìm các cặp nguyên tử đối nghịch (complementary), thực hiện đồng nhất, loại bỏ cặp đối nghịch, áp dụng các thay thế (substitutions) lên các nguyên tử còn lại và trả về resolvent cùng bản đồ các thay thế.
- `main.resolve` lặp lại việc đồng nhất mệnh đề đang xét với các quy tắc trong cơ sở tri thức cho đến khi không thể đồng nhất thêm hoặc đạt giới hạn vòng lặp.

**Ví dụ cơ sở tri thức (trong `main.py`)**
```
 P2(x1, y1)|  P5(z1) | ~P6(w1)
 P3(C)     | ~P4(z2) |  P1(x2, y2, z2)
~P2(A, B)  |  P5(x3) |  P6(y3)
 P4(x4)    | ~P3(x4)
```
Bắt đầu với `~P1(A, B, C)`, chương trình sẽ cố gắng giải bằng phép khử/đồng nhất nhiều lần và in ra các bước trung gian.

**Hạn chế / Vấn đề đã biết**
- Biến không được chuẩn hóa tách biệt giữa hai mệnh đề (standardize-apart). Nếu hai mệnh đề dùng cùng tên biến nhưng có nghĩa khác, thuật toán có thể sai.
- Không có kiểm tra occurs-check — có thể xảy ra thay thế tạo chu kỳ.
- Bản đồ các thay thế không được chuẩn hóa toàn diện; các thay thế liên tiếp (chained substitutions) có thể không được rút gọn hoàn toàn.
- `create_disjunct` giả thiết đầu vào đơn giản và đúng định dạng (mỗi nguyên tử có ngoặc đơn và danh sách tham số). Không hỗ trợ predicate không tham số (zero-arity) hoặc các thuật ngữ lồng nhau.
- Việc phát hiện hằng/biến dùng `term[0].capitalize() == term[0]` có thể kém rõ ràng — nên dùng `term[0].isupper()` để kiểm tra ký tự viết hoa.

**Gợi ý cải thiện**
- Chuẩn hóa tên biến trong mệnh đề thứ hai (đổi tên biến để đảm bảo duy nhất) trước khi đồng nhất.
- Thêm occurs-check và chuẩn hóa bản đồ thay thế (substitution normalization).
- Cải thiện bộ phân tích cú pháp (parser) — dùng regex hoặc grammar nhỏ — và hỗ trợ predicate không tham số.
- Thêm bộ kiểm thử tự động (unit tests) và tùy chọn chế độ im lặng/ghi log (quiet/logging).

**Liên hệ / bước tiếp theo**
Nếu bạn muốn, tôi có thể:
- Thực hiện chuẩn hóa biến (standardize-apart) và/hoặc thêm occurs-check.
- Tăng cường `create_disjunct` để chắc chắn an toàn hơn.
- Thêm chế độ im lặng (không in) và các unit tests minh họa tính đúng đắn.

---
Tạo vào 2025-11-21
