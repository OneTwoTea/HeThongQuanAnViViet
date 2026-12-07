# Dữ liệu Vị Việt

| Thư mục | Nội dung |
| :--- | :--- |
| [bi/](bi/README.md) | Star schema, quy tắc quy thuộc, SQL KPI / đối soát / chất lượng dữ liệu |
| [powerbi/](powerbi/README.md) | Dashboard Power BI, measure DAX, hướng dẫn dựng |
| [seed/](seed/README.md) | Dữ liệu quán, món, nguyên liệu và cách nạp |
| [vifoodrec/](vifoodrec/README.md) | Ánh xạ bộ dữ liệu ViFoodRec sang món chuẩn |

Migration nằm duy nhất tại `src/backend/alembic/versions/`: `001` tạo 15 bảng OLTP, `002` thêm ảnh món, `003`–`004` tạo các view BI. Chạy bằng `make migrate`.

## Dữ liệu giao dịch (OLTP)

| Nhóm | Bảng |
| :--- | :--- |
| Tài khoản và khẩu vị | User, Preference |
| Quán và người quản lý | Restaurant, RestaurantMembership |
| Món và nguyên liệu | CanonicalDish, MenuItem, Ingredient, MenuItemIngredient |
| Giao dịch | Order, OrderItem, OrderStatusHistory |
| Đánh giá món đã mua | Review |
| Gợi ý và hành vi | RecommendationRequest, RecommendationImpression, InteractionEvent |

`CanonicalDish` là món chuẩn; `MenuItem` là món bán cụ thể tại một quán. Đơn lưu giá và tên món tại thời điểm đặt (snapshot), nên dữ liệu đơn không đổi khi thực đơn cập nhật. Sự kiện có mã duy nhất và thời điểm để chống đếm trùng và đối soát.

## Nguyên tắc

- Đếm đơn bằng mã đơn duy nhất, không lấy số dòng món làm số đơn.
- Dữ liệu mô phỏng luôn có `is_simulated = TRUE` và mặc định không tính vào KPI.
- Không đưa email, họ tên, tọa độ hay địa chỉ giao hàng vào lớp BI.
- Chênh lệch quan sát được trên dashboard không tự chứng minh quan hệ nhân quả.
