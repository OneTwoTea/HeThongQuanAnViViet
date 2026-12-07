# Vị Việt: BI và phân tích dữ liệu cho nền tảng đặt món Việt

Dự án xây dựng lớp phân tích dữ liệu cho một website đặt món Việt có gợi ý món bằng AI: từ dữ liệu giao dịch (OLTP) sang mô hình hình sao, có ETL kiểm tra đối soát và chất lượng dữ liệu, bộ KPI bằng SQL và dashboard Power BI.

> Dự án được phát triển tiếp từ bài tập nhóm học phần *Hệ thống kinh doanh thông minh* (nhóm 14, lớp 65HTTT). Repository này là bản cá nhân: Phạm Hồng Thái đảm nhiệm hoàn thiện, tối ưu và mở rộng theo hướng BI và dữ liệu.

## Luồng dữ liệu

```text
Website (FastAPI + React)          PostgreSQL 16                     Phân tích
───────────────────────────        ──────────────────────────        ──────────────────────
Đơn hàng, đánh giá,         ──►    15 bảng OLTP              ──►     ETL kiểm tra (Python + SQL)
gợi ý AI, sự kiện click            (migration 001–002)                ├─ đối soát nguồn ↔ fact
                                          │                            ├─ 13 quy tắc chất lượng
                                          ▼                            └─ 8 KPI
                                   Star schema dạng view      ──►     Power BI (4 trang)
                                   4 fact + 4 dim (003–004)           Trang admin /admin/data-quality
```

## Mô hình hình sao

Lớp BI là các **SQL view** trên PostgreSQL, luôn đồng bộ với dữ liệu giao dịch, không cần job nạp.

| View | Một dòng là | Số đo / cờ chính |
| :--- | :--- | :--- |
| `fact_order_item` | một món trong một đơn | `quantity`, `line_total`, `is_completed`, `is_rec_attributed` |
| `fact_rec_impression` | một món trong một lần gợi ý | `rank`, `was_clicked`, `was_added_to_cart`, `algorithm_version` |
| `fact_session` | một phiên của người dùng | `has_rec_click`, `has_valid_order`, `has_attributed_order` |
| `fact_review` | một đánh giá | `rating` |
| `dim_date`, `dim_user`, `dim_restaurant`, `dim_dish` | chiều ngày, người dùng, quán, món | `dim_user` không chứa email, họ tên, tọa độ |

Ngày được cắt theo giờ Việt Nam (UTC+7). Một đơn được tính **nhờ gợi ý** khi có click vào cùng món, cùng phiên, trong 30 phút trước khi đặt và đơn không bị hủy/từ chối. Quy tắc này được viết cả bằng SQL lẫn Python và được so khớp từng dòng.

Chi tiết: [src/database/bi/README.md](src/database/bi/README.md).

## KPI

| KPI | Ý nghĩa |
| :--- | :--- |
| `rec_ctr` | Tỷ lệ món gợi ý được click trên số lượt hiển thị |
| `rec_add_to_cart_rate` | Tỷ lệ món gợi ý được thêm vào giỏ |
| `rec_session_conversion` | Tỷ lệ phiên có gợi ý dẫn tới đơn được quy thuộc |
| `attributed_revenue_share` | Tỷ trọng doanh thu đến từ gợi ý |
| `completion_rate` | Tỷ lệ đơn hoàn tất |
| `completed_revenue` | Doanh thu đơn hoàn tất (VND) |
| `average_order_value` | Giá trị đơn trung bình |
| `average_rating` | Điểm đánh giá trung bình (1–5) |

Truy vấn nằm trong [kpi_queries.sql](src/database/bi/kpi_queries.sql). Mỗi measure DAX trong Power BI ghi rõ KPI SQL tương ứng để đối chiếu số liệu.

## ETL và chất lượng dữ liệu

`make etl` ([src/backend/app/etl/](src/backend/app/etl/)) chạy ba bước và trả mã thoát 1 nếu có lỗi:

1. **Đối soát** ([reconciliation.sql](src/database/bi/reconciliation.sql)): so số dòng, doanh thu, số đơn, số phiên giữa bảng nguồn và fact.
2. **Kiểm tra chất lượng** ([data_quality_checks.sql](src/database/bi/data_quality_checks.sql)): 13 quy tắc, mức `error` làm ETL thất bại, mức `warning` chỉ cảnh báo.
3. **Tính KPI**: mặc định loại dữ liệu mô phỏng; `make etl-all` để tính cả dữ liệu mô phỏng.

Thêm một quy tắc mới chỉ cần thêm một khối SQL, không phải sửa Python.

## Dashboard Power BI

File [Vi_Viet_Dashboard.pbix](src/database/powerbi/Vi_Viet_Dashboard.pbix) kết nối PostgreSQL bằng tài khoản chỉ đọc, gồm 4 trang:

1. Tổng quan kinh doanh
2. Hiệu quả gợi ý (AI)
3. Món và vùng miền
4. Chất lượng dữ liệu

Hướng dẫn dựng và các measure: [powerbi/README.md](src/database/powerbi/README.md), [dashboard_guide.md](src/database/powerbi/dashboard_guide.md), [dax_measures.md](src/database/powerbi/dax_measures.md).

## Nguồn dữ liệu

- **Giao dịch và hành vi**: sinh ra từ website (đơn, đánh giá, gợi ý, sự kiện hiển thị/click).
- **Dữ liệu mẫu BI** (`make seed-bi`): 30 khách, 300 phiên, 100 đơn, kèm gợi ý và đánh giá; mọi bản ghi có `is_simulated = TRUE`.
- **Quán và thực đơn** ([seed/](src/database/seed/)): tên, địa chỉ quán lấy theo khảo sát quanh trường; tài khoản, tọa độ, giờ mở cửa là mô phỏng.
- **Đặc trưng món ăn**: bộ dữ liệu ViFoodRec ([vifoodrec/](src/database/vifoodrec/)).

Toàn bộ số liệu hiện có là dữ liệu mô phỏng, không phải số liệu kinh doanh thật.

## Chạy dự án

Yêu cầu: Docker, Python 3.11+, Node.js 20.19+ (hoặc 22.12+, 24+), Power BI Desktop để mở dashboard.

```bash
git clone https://github.com/OneTwoTea/HeThongQuanAnViViet.git
cd HeThongQuanAnViViet
cp .env.example .env        # đặt POSTGRES_PASSWORD và SECRET_KEY
make dev                    # PostgreSQL + backend + frontend
```

Ở một terminal khác:

```bash
make migrate                # tạo bảng OLTP và các view BI (001–004)
make seed-bi                # sinh dữ liệu mẫu cho BI
make etl-all                # đối soát, kiểm tra chất lượng, in KPI
```

Sau đó tạo tài khoản `powerbi_reader` theo [powerbi/README.md](src/database/powerbi/README.md) và mở file `.pbix`.

- Website: <http://localhost:5173> · Trang chất lượng dữ liệu: `/admin/data-quality`
- API: <http://localhost:8000>, Swagger tại `/docs`

Nếu trùng cổng với project khác, đổi `POSTGRES_PORT`, `BACKEND_PORT`, `FRONTEND_PORT` trong `.env`. Gõ `make help` để xem toàn bộ lệnh. Biến Cloudinary trong `.env` chỉ cần khi muốn tải ảnh món lên.

## Phần ứng dụng

Website đóng vai trò nguồn phát sinh dữ liệu:

- **Khách hàng**: khai báo khẩu vị, tìm món theo khoảng cách, nhận gợi ý kèm lý do, đặt đơn COD, đánh giá món.
- **Chủ quán**: quản lý thực đơn, xử lý đơn, xem thống kê đơn, doanh thu, đánh giá.
- **Quản trị viên**: duyệt quán, quản lý danh mục, người dùng, dashboard và chất lượng dữ liệu.
- **Gợi ý AI** ([app/ai/](src/backend/app/ai/)): lọc ứng viên, chấm điểm theo nội dung bằng scikit-learn, đa dạng hóa, giải thích; cold-start theo độ phổ biến. `make benchmark` đo Precision@5 và độ trễ.

| Thành phần | Công nghệ |
| :--- | :--- |
| BI | PostgreSQL view, SQL, Power BI, DAX |
| Backend / ETL | Python, FastAPI, SQLAlchemy 2, Alembic |
| AI | scikit-learn, NumPy |
| Frontend | React 18, Vite, TypeScript, Tailwind CSS |
| Hạ tầng | Docker Compose, Makefile |

## Cấu trúc thư mục

```text
.
├── src/
│   ├── database/
│   │   ├── bi/              # SQL: KPI, đối soát, chất lượng dữ liệu
│   │   ├── powerbi/         # Dashboard .pbix, DAX, hướng dẫn
│   │   ├── seed/            # Dữ liệu quán, món, nguyên liệu
│   │   └── vifoodrec/       # Ánh xạ bộ dữ liệu ViFoodRec
│   ├── backend/
│   │   ├── app/etl/         # ETL: đối soát, kiểm tra, KPI, quy thuộc
│   │   ├── alembic/         # Migration, gồm view star schema (003–004)
│   │   └── scripts/         # Seed, sinh dữ liệu mẫu BI, benchmark
│   └── frontend/            # Giao diện web
├── docker-compose.yml
└── Makefile
```

## Kiểm thử

```bash
make test                   # test backend, gồm ETL
make test-postgres-all      # test tích hợp trên PostgreSQL 16
make lint-backend
```

## Hướng phát triển

- Thêm fact theo trạng thái đơn để phân tích thời gian xử lý và lý do từ chối.
- So sánh A/B các phiên bản thuật toán gợi ý trên `fact_rec_impression`.
- Lập lịch ETL định kỳ và cảnh báo khi kiểm tra chất lượng thất bại.
