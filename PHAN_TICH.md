# Phân tích và thiết kế: thiết bị dùng chung

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `shared_devices` | `logins`: iterable cặp `(tài khoản, thiết bị)`; `limit`: số tài khoản tối thiểu | Dict, khóa là mã thiết bị chuẩn hóa; giá trị là danh sách tài khoản khác nhau theo thứ tự xuất hiện | `limit < 2` gây `ValueError("Ngưỡng phải từ 2 trở lên")` |
| `suspicious_accounts` | `logins`: iterable cặp `(tài khoản, thiết bị)`; `limit`: số tài khoản tối thiểu | Danh sách tài khoản đáng ngờ, không trùng, theo thứ tự thiết bị và tài khoản trong `shared_devices` | Tái sử dụng kiểm tra ngưỡng của `shared_devices`; dữ liệu rỗng trả `[]` |
| `alert_lines` | `logins`: iterable cặp `(tài khoản, thiết bị)`; `limit`: số tài khoản tối thiểu | Các dòng cảnh báo, hoặc `["Không có thiết bị đáng ngờ"]` | `limit < 2` gây `ValueError("Ngưỡng phải từ 2 trở lên")` |

## 2. Chạy tay shared_devices(logins, 3)

| Lượt | Cặp đã gặp | Tài khoản theo thiết bị |
|---|---|---|
| 1 | `("KH001", "DEV-A1")` | `DEV-A1: [KH001]` |
| 2 | `("KH002", "DEV-B7")` | `DEV-B7: [KH002]` |
| 3 | `("KH003", "DEV-A1")` | `DEV-A1: [KH001, KH003]` |
| 4 | `("KH001", "DEV-A1")` | Không đổi; KH001 đã tồn tại |
| 5 | `("KH004", "DEV-A1")` | `DEV-A1: [KH001, KH003, KH004]` |
| 6 | `("KH005", "DEV-C3")` | `DEV-C3: [KH005]` |
| 7 | `("KH002", "DEV-C3")` | `DEV-C3: [KH005, KH002]` |
| 8 | `("kh006", "DEV-B7")` | `DEV-B7: [KH002, KH006]` |
| 9 | `("KH005", "DEV-B7")` | `DEV-B7: [KH002, KH006, KH005]` |

## 3. Khóa tuple và kiểm tra đăng nhập lại

Chuẩn hóa tài khoản và thiết bị bằng `strip().upper()` rồi khóa bằng cặp chuỗi chuẩn hóa. Tại `shared_devices`, mỗi thiết bị ánh xạ tới một dict dùng tên tài khoản làm khóa; dict vừa giữ thứ tự gặp lần đầu vừa loại bỏ tài khoản trùng lặp.

## 4. So sánh list và set các cặp

List cho phép sắp xếp và duyệt theo thứ tự xuất hiện, nhưng kiểm tra tồn tại và loại trùng có thể mất `O(n)`. Set có thao tác tra cứu `O(1)` trung bình nhưng không bảo đảm thứ tự. Dict của tài khoản giữ cả hai ưu điểm: truy xuất trung bình `O(1)` và duy trì thứ tự chèn để tạo kết quả mong muốn.

## 5. Vị trí kiểm tra limit

Kiểm tra `limit >= 2` ngay đầu `shared_devices` và `alert_lines`, trước khi tạo kết quả. Lọc thiết bị chỉ sau khi đã duyệt đủ dữ liệu đầu vào; khi đó chỉ giữ thiết bị có số tài khoản khác nhau đạt ngưỡng.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `LOGINS`, limit 3 | `DEV-A1` và `DEV-B7`, mỗi thiết bị 3 tài khoản | Đạt trong test `test_thiet_bi_dung_chung` |
| `[("KH1","D"),("KH1","D"),("KH1","d "),("KH2","D")]`, limit 3 | `{}` | Đạt trong test `test_dang_nhap_lai_tinh_mot` |
| `LOGINS`, limit 2 | 6 tài khoản KH001, KH003, KH004, KH002, KH006, KH005 | Đạt trong test `test_tai_khoan_dang_ngo` |
| `LOGINS`, limit 1/0/-3 | `ValueError` có thông báo đúng | Đạt trong test `test_nguong_sai` |
| `LOGINS`, limit 9 | `["Không có thiết bị đáng ngờ"]` | Đạt trong test `test_dong_canh_bao` |
| 400.000 lượt, limit 4 | 50.000 thiết bị; thiết bị DEV00007 có 4 tài khoản | Đạt trong test `test_du_lieu_lon` |

## 7. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `shared_devices` | `O(n)` trung bình, với `n` là số lượt đăng nhập | `O(n)` cho các thiết bị và tài khoản khác nhau |
| `suspicious_accounts` | `O(n)` trung bình | `O(k)` cho danh sách kết quả và tập tài khoản đã gặp |
| `alert_lines` | `O(n + a)` trung bình, `a` là tổng ký tự khi ghép dòng | `O(d + a)` cho danh sách dòng và dữ liệu thiết bị |
