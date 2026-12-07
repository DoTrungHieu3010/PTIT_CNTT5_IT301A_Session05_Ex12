# Phân tích và thiết kế: dọn danh sách đơn tại chỗ

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| remove_cancelled | orders (list bộ (mã, trạng thái)) | Số đơn đã xóa (int), sửa orders tại chỗ | Đơn hủy liền nhau xóa đủ; không có đơn hủy trả 0 giữ list; hủy hết list rỗng; giữ cùng list (is là True); 200000 đơn dưới 1 giây |
| keep_last | orders (list), k (int) | Số đơn đã bỏ (int), sửa orders tại chỗ | k lớn hơn hoặc bằng len(orders) trả 0 giữ list; k nhỏ hơn hoặc bằng 0 làm rỗng list trả len(orders); giữ cùng list |
| cleanup_message | orders (list), k (int) | Chuỗi Đã xóa X đơn hủy, bỏ Y đơn cũ, còn Z đơn. | Phủ đủ bẫy của hai hàm trên và chạy 200000 đơn dưới 1 giây |

## 2. Bản cũ: vì sao bỏ sót, số tham chiếu phải dịch

Chạy tay bản cũ (duyệt for o in orders rồi gọi orders.remove(o)) trên 7 đơn [GF1(DONE), GF2(hủy), GF3(hủy), GF4(DONE), GF5(PENDING), GF6(hủy), GF7(DONE)]:
Chỉ số 0: gặp GF1 (DONE), giữ.
Chỉ số 1: gặp GF2 (hủy), gọi remove(GF2) xóa ở vị trí 1 và dịch 5 tham chiếu (GF3 đến GF7) sang trái. List còn [GF1, GF3, GF4, GF5, GF6, GF7], lúc này GF3 dồn lên vị trí 1.
Chỉ số 2: bộ lặp tăng lên 2 nên đọc GF4 và bỏ sót GF3 đang ở vị trí 1.
Chỉ số 3: gặp GF5 (PENDING), giữ.
Chỉ số 4: gặp GF6 (hủy), gọi remove(GF6) xóa ở vị trí 4 và dịch 1 tham chiếu (GF7) sang trái. List còn [GF1, GF3, GF4, GF5, GF7], bị sót GF3.

Số tham chiếu phải dịch ở ví dụ trên là 5 + 1 = 6 tham chiếu (nếu không bỏ sót và xóa cả 3 đơn hủy bằng remove thì dịch 5 + 4 + 1 = 10 tham chiếu). Với n đơn lớn, mỗi lần remove vừa dò từ đầu vừa dồn phần sau tốn O(n), lặp nhiều lần thành O(n^2).

## 3. Cách dọn một lượt; chạy tay ví dụ

Cách làm: dùng hai chỉ số read_idx (duyệt từ 0 đến n - 1) và write_idx (vị trí ghi đơn hợp lệ tiếp theo, khởi đầu 0). Nếu đơn tại read_idx không bị hủy thì gán orders[write_idx] = orders[read_idx] và tăng write_idx thêm 1; nếu bị hủy thì bỏ qua. Cuối cùng tính số đơn đã xóa là len(orders) - write_idx và cắt bỏ phần thừa ở đuôi tại chỗ bằng del orders[write_idx:].

Chạy tay trên 7 đơn mẫu (ghi mã đơn để gọn):

| Bước | Chỉ số đọc | Chỉ số ghi | List |
|---|---|---|---|
| 1 | 0 (GF1, giữ) | 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| 2 | 1 (GF2, hủy) | 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| 3 | 2 (GF3, hủy) | 1 | [GF1, GF2, GF3, GF4, GF5, GF6, GF7] |
| 4 | 3 (GF4, giữ) | 2 | [GF1, GF4, GF3, GF4, GF5, GF6, GF7] |
| 5 | 4 (GF5, giữ) | 3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| 6 | 5 (GF6, hủy) | 3 | [GF1, GF4, GF5, GF4, GF5, GF6, GF7] |
| 7 | 6 (GF7, giữ) | 4 | [GF1, GF4, GF5, GF7, GF5, GF6, GF7] |
| 8 | cắt đuôi del orders[4:] | 4 | [GF1, GF4, GF5, GF7] (đã xóa 3 đơn) |

Kiểm chứng đề xuất orders = [o for o in orders if not is_cancelled(o[1])]: cách này không đáp ứng yêu cầu sửa tại chỗ. Lệnh gán chỉ tạo một list mới và trỏ lại biến cục bộ orders bên trong hàm, còn biến same ở bên ngoài vẫn trỏ tới list gốc chưa hề đổi (nếu trả về list mới thì same is new_list cho False).

Chi phí lệnh cắt đuôi del orders[write_idx:]: chỉ bỏ tham chiếu của n - write_idx phần tử ở cuối và thu ngắn độ dài list (không dồn phần tử nào), tốn O(n - write_idx) (tối đa O(n)). Cộng với vòng lặp O(n) phía trên vẫn là O(n), không làm đổi Big-O của cả hàm.

## 4. keep_last có ghi đè không

Không bị ghi đè đơn chưa kịp dời. Vòng lặp dời chỉ chạy khi 0 nhỏ hơn k nhỏ hơn n, nên start_idx = n - k luôn lớn hơn hoặc bằng 1. Khi duyệt i tăng dần từ 0 đến k - 1, vị trí ghi i luôn nhỏ hơn vị trí đọc start_idx + i. Nếu một ô i thuộc nhóm k đơn cuối (i lớn hơn hoặc bằng start_idx) thì phần tử cũ ở ô i đã được đọc và chép sang ô i - start_idx ở bước trước đó rồi.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Hai đơn hủy liền nhau: remove_cancelled(ORDERS) | Trả 3, còn GF1, GF4, GF5, GF7 | Trả 3, còn GF1, GF4, GF5, GF7 |
| Không có đơn hủy: remove_cancelled([("A", "DONE")]) | Trả 0, còn [("A", "DONE")] | Trả 0, còn [("A", "DONE")] |
| Toàn bộ đơn hủy: remove_cancelled([("A", "CANCELLED"), ("B", "cancelled")]) | Trả 2, còn [] | Trả 2, còn [] |
| k lớn hơn số đơn: keep_last([1, 2, 3], 5) | Trả 0, còn [1, 2, 3] | Trả 0, còn [1, 2, 3] |
| k âm hoặc 0: keep_last([1, 2], -4) | Trả 2, còn [] | Trả 2, còn [] |
| Sửa tại chỗ: same = o; remove_cancelled(o); keep_last(o, 2) | same is o là True, còn GF5, GF7 | same is o là True, còn GF5, GF7 |
| 200000 đơn: cleanup_message(big, 1000) | Xóa 66667, bỏ 132333, còn 1000, đầu GF198500, dưới 1 giây | Đúng chuỗi và đầu GF198500, chạy 43.8 ms |

## 6. Độ phức tạp

| Cách | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Bản cũ | O(n^2) | O(1) |
| remove_cancelled | O(n) | O(1) |
| keep_last | O(n) (dời O(k) và cắt đuôi O(n - k)) | O(1) |
