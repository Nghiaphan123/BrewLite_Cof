# BrewLite

BrewLite là ứng dụng đặt đồ uống tại quầy. Khách chọn món, kích cỡ và topping, đăng nhập để đặt đơn, thanh toán mô phỏng bằng ví hoặc thẻ, rồi xem mã đơn và lịch sử. Quản trị viên theo dõi tồn kho, quản lý khuyến mãi và cập nhật trạng thái phục vụ.

| Submodule | Nhánh nguồn | Nội dung | Đường dẫn API |
| --- | --- | --- | --- |
| `assignment-1` | `main` cũ | Ứng dụng web và API, yêu cầu nghiệp vụ, kịch bản demo, bộ kiểm thử Postman. [Repo Assignment 1](https://github.com/Nghiaphan123/BrewLite-Assignment-1) | `/api` |
| `assignment-2` | `Assignment-2` cũ | Một bản BrewLite có thể chạy độc lập, kèm đặc tả SRS, sơ đồ UML, tài liệu kiến trúc, quy trình CI/CD và kiểm thử trình duyệt bằng Playwright. [Repo Assignment 2](https://github.com/Nghiaphan123/BrewLite-Assignment-2) | `/api/v1` |

## Quy tắc nghiệp vụ

- Máy chủ tính lại giá từ món, kích cỡ, topping, số lượng và khuyến mãi. Số tiền được lưu theo đơn vị đồng Việt Nam.
- Đơn mới ở trạng thái `PENDING`. Thanh toán thành công chuyển đơn sang `PAID` và trừ tồn kho trong giao dịch cơ sở dữ liệu. Thanh toán thất bại chuyển sang `PAYMENT_FAILED` để khách có thể thử lại.
- Gửi lại cùng nội dung thanh toán với cùng `Idempotency-Key` chỉ tạo một hiệu lực thanh toán. Kiểm tra tồn kho khi thanh toán giúp nhiều khách đặt cùng lúc mà hệ thống vẫn tránh bán vượt số lượng.
- Đơn đã thanh toán đi qua `PREPARING → READY → COMPLETED`. Hệ thống chỉ cho hủy từ các trạng thái được phép. Khách chỉ xem được đơn của mình và dùng mã đơn công khai để mở chi tiết.

## Lấy mã nguồn và chạy demo

```powershell
git clone --recurse-submodules https://github.com/Nghiaphan123/BrewLite_Cof.git
cd BrewLite_Cof
git submodule status
```

Nếu đã clone repo gốc, chạy `git pull --ff-only` rồi `git submodule update --init --recursive` trong repo đó. Lệnh update đưa mỗi module về đúng commit được repo gốc tham chiếu.

Chọn một assignment để chạy. Cả hai dùng cổng web `3000` và cổng API `3001` theo mặc định, nên hãy dừng bản đang chạy trước khi đổi sang bản kia.

```powershell
cd assignment-1    # Hoặc cd assignment-2
$composeProject = 'brewlite-a1'  # Dùng 'brewlite-a2' khi chạy Assignment 2.
Copy-Item .env.example .env
# Đặt mật khẩu PostgreSQL và JWT_SECRET dành riêng cho môi trường local trong .env.
docker compose -p $composeProject up --build -d --wait
docker compose -p $composeProject ps
docker compose -p $composeProject exec api npm run db:seed
```

Mở web ở `http://localhost:3000`. Kiểm tra danh mục tại `GET /api/products` trong Assignment 1 hoặc `GET /api/v1/products` trong Assignment 2. Assignment 2 có thêm `GET /api/v1/health`. Chạy `docker compose -p $composeProject down` ngay trong thư mục của assignment để dừng demo và giữ dữ liệu. Hai tên Compose riêng giúp mỗi bản có volume PostgreSQL riêng.

Để nghiệm thu, đi theo luồng xem menu → đăng nhập → thêm món vào giỏ → thanh toán mô phỏng → kiểm tra mã đơn → cập nhật trạng thái phục vụ. Assignment 1 có collection tại `docs/testing/postman/`. Assignment 2 có Vitest/Supertest trong `apps/api` và Playwright trong `tests/e2e`. Mỗi repo có README hướng dẫn cài đặt và chạy kiểm thử.

## Cập nhật submodule

Mỗi checkout dùng remote `origin` trỏ đến repo tương ứng. Hai repo con đều có nhánh mặc định `main`. Repo gốc lưu commit đã chọn của mỗi submodule.

1. Trong submodule cần sửa, chạy `git switch main`, cập nhật nhánh, rồi kiểm thử, commit và push lên `origin/main` của repo con.
2. Quay lại repo gốc. Chạy `git add assignment-1` hoặc `git add assignment-2` cho module vừa cập nhật, sau đó commit và push repo gốc.
3. Người lấy bản cập nhật chạy `git pull --ff-only` và `git submodule update --init --recursive` từ repo gốc.
