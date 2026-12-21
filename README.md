# ShopEasy

Ứng dụng Flutter minh họa cửa hàng điện thoại, laptop và phụ kiện (đồ án học tập).

## Chức năng
- Danh sách sản phẩm, tìm theo tên, lọc theo danh mục
- Chi tiết sản phẩm: xem nhiều ảnh, đánh dấu yêu thích, mở rộng mô tả
- Giỏ hàng: tăng/giảm số lượng, xóa và hoàn tác, miễn phí vận chuyển từ 500.000 đ
- Giao diện đăng nhập, đăng ký, quên mật khẩu, cài đặt (demo)

## Cài đặt và chạy
Cần Flutter SDK và thiết bị hoặc máy ảo.

```bash
git clone <URL-repo>
cd <thu-muc-du-an>
flutter pub get
flutter run
```

## Cấu trúc (thư mục lib/)
| File | Nội dung |
|---|---|
| main.dart | Điểm khởi chạy |
| class_san_pham.dart | Model, dữ liệu mẫu, giỏ hàng |
| danh_sach.dart, the_san_pham.dart | Trang chủ, thẻ sản phẩm |
| chi_tiet_san_pham.dart, gio_hang.dart | Chi tiết, giỏ hàng |
| dangnhap.dart, dangky.dart, quen_mat_khau.dart, cai_dat.dart | Tài khoản, cài đặt |

## Lưu ý
- Ảnh tải từ Internet nên cần có mạng.
- Dữ liệu và giỏ hàng chỉ lưu trong bộ nhớ, tắt app sẽ mất giỏ hàng.
- Các màn hình tài khoản chưa được nối từ trang chủ; thanh toán chưa được xử lý.
