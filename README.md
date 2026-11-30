# BrewLite

BrewLite là ứng dụng đặt đồ uống tại quầy. Khách chọn món, kích cỡ và topping, đăng nhập để đặt đơn, thanh toán mô phỏng bằng ví hoặc thẻ, rồi xem mã đơn và lịch sử. Quản trị viên theo dõi tồn kho, quản lý khuyến mãi và cập nhật trạng thái phục vụ.

| Submodule | Nhánh nguồn | Nội dung | Đường dẫn API | Triển khai |
| --- | --- | --- | --- | --- |
| `assignment-1` | `main` cũ | Ứng dụng web và API, yêu cầu nghiệp vụ, kịch bản demo, bộ kiểm thử Postman. [Repo Assignment 1](https://github.com/Nghiaphan123/BrewLite-Assignment-1) | `/api` | **Chỉ chạy local** (Docker Compose). Không có production. |
| `assignment-2` | `Assignment-2` cũ | Một bản BrewLite có thể chạy độc lập, kèm đặc tả SRS, sơ đồ UML, tài liệu kiến trúc, quy trình CI/CD và kiểm thử trình duyệt bằng Playwright. [Repo Assignment 2](https://github.com/Nghiaphan123/BrewLite-Assignment-2) | `/api/v1` | **Production trên Render** (bản [v1.2.0](https://github.com/Nghiaphan123/BrewLite-Assignment-2/releases/tag/v1.2.0)): [web](https://brewlite-web-build.onrender.com), [API](https://brewlite-api-build.onrender.com/api/v1), [API health](https://brewlite-api-build.onrender.com/api/v1/health). Render tự build từ repo khi merge PR vào `main` và CI xanh. Chạy local được như AS1. |

## Quy tắc nghiệp vụ

- Máy chủ tính lại giá từ món, kích cỡ, topping, số lượng và khuyến mãi. Số tiền được lưu theo đơn vị đồng Việt Nam.
- Đơn mới ở trạng thái `PENDING`. Thanh toán thành công chuyển đơn sang `PAID` và trừ tồn kho trong giao dịch cơ sở dữ liệu. Thanh toán thất bại chuyển sang `PAYMENT_FAILED` để khách có thể thử lại.
- Gửi lại cùng nội dung thanh toán với cùng `Idempotency-Key` chỉ tạo một hiệu lực thanh toán. Kiểm tra tồn kho khi thanh toán giúp nhiều khách đặt cùng lúc mà hệ thống vẫn tránh bán vượt số lượng.
- Đơn đã thanh toán đi qua `PREPARING → READY → COMPLETED`. Hệ thống chỉ cho hủy từ các trạng thái được phép. Khách chỉ xem được đơn của mình và dùng mã đơn công khai để mở chi tiết.

## Lấy mã nguồn

```powershell
git clone --recurse-submodules https://github.com/Nghiaphan123/BrewLite_Cof.git
cd BrewLite_Cof
git submodule status
```

Nếu đã clone repo gốc, mở terminal tại thư mục repo rồi chạy:

```powershell
git pull --ff-only
git submodule update --init --recursive
```

Git checkout mỗi submodule tại commit mà repo gốc tham chiếu.

## Chạy từng assignment bằng Docker

Cần Docker Desktop đang chạy và Docker Compose có hỗ trợ `--wait`. Các lệnh PowerShell dưới đây bắt đầu từ **thư mục repo gốc**.

Cả hai mặc định dùng web ở cổng `3000`, API ở `3001` và PostgreSQL ở `5432`. Dùng `docker compose ls` để xem stack đang chạy. Dừng bản đang chiếm cổng trước khi mở bản kia. Hai tên Compose `brewlite-a1` và `brewlite-a2` tạo hai volume PostgreSQL riêng.

### Assignment 1

Tạo `assignment-1/.env` nếu chưa có, rồi đặt mật khẩu PostgreSQL và `JWT_SECRET` dành cho local trong file này. Giữ `NEXT_PUBLIC_API_URL=http://localhost:3001/api` nếu dùng cổng mặc định.

```powershell
Push-Location assignment-1
if (!(Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Lưu file rồi tiếp tục trong `assignment-1`.

```powershell
docker compose -p brewlite-a1 up --build -d --wait
docker compose -p brewlite-a1 exec api npm run db:seed
docker compose -p brewlite-a1 ps
Invoke-RestMethod -Uri 'http://localhost:3001/api/products'
```

Mở [web BrewLite](http://localhost:3000). Khi dừng demo, chạy `docker compose -p brewlite-a1 down` rồi `Pop-Location` để quay về repo gốc.

### Assignment 2

Tạo `assignment-2/.env` nếu chưa có, rồi đặt mật khẩu PostgreSQL và `JWT_SECRET` dành cho local trong file này. Giữ `NEXT_PUBLIC_API_URL=http://localhost:3001/api/v1` nếu dùng cổng mặc định.

```powershell
Push-Location assignment-2
if (!(Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Lưu file rồi tiếp tục trong `assignment-2`.

```powershell
docker compose -p brewlite-a2 up --build -d --wait
docker compose -p brewlite-a2 exec api npm run db:seed
docker compose -p brewlite-a2 ps
Invoke-RestMethod -Uri 'http://localhost:3001/api/v1/health'
Invoke-RestMethod -Uri 'http://localhost:3001/api/v1/products'
```

Mở [web BrewLite](http://localhost:3000). Khi dừng demo, chạy `docker compose -p brewlite-a2 down` rồi `Pop-Location`. Lệnh `down` giữ dữ liệu PostgreSQL.

## Quản lý package bằng npm

Dùng Node.js 24 và npm khi chạy trên máy. Mỗi thư mục trong bảng có `package.json`, `package-lock.json` và `node_modules` riêng. Từ repo gốc, dùng `npm --prefix <thư-mục>` để chọn đúng package.

| Package | Cài theo lockfile từ repo gốc | Script thường dùng |
| --- | --- | --- |
| Assignment 1 API | `npm --prefix assignment-1/apps/api ci` | `start:dev`, `db:generate`, `test`, `test:e2e`, `build` |
| Assignment 1 web | `npm --prefix assignment-1/apps/web ci` | `dev`, `test`, `build` |
| Assignment 2 API | `npm --prefix assignment-2/apps/api ci` | `start:dev`, `db:generate`, `test`, `test:e2e`, `build` |
| Assignment 2 web | `npm --prefix assignment-2/apps/web ci` | `dev`, `test`, `build` |
| Assignment 2 Playwright | `npm --prefix assignment-2/tests/e2e ci` | `test:install`, `test` |

- Chạy `npm ci` khi vừa clone, đổi commit hoặc có lockfile mới. Docker chạy `npm ci` trong quá trình build image, nên cách chạy toàn bộ bằng Docker không yêu cầu cài npm trên máy.
- Khi chủ động đổi dependency, chạy `npm install <tên-package>` hoặc `npm install --save-dev <tên-package>` trong đúng thư mục. Dùng `npm uninstall <tên-package>` để gỡ. Kiểm thử rồi commit cả `package.json` và `package-lock.json` trong repo con. Sau khi push repo con, cập nhật con trỏ submodule ở repo gốc.

Ví dụ, kiểm tra các dependency trực tiếp của web Assignment 2 từ repo gốc:

```powershell
npm --prefix assignment-2/apps/web ls --depth=0
```

### Chạy API và web trên máy, dùng PostgreSQL trong Docker

Dùng `.env` của assignment đã chuẩn bị ở trên. Đặt `DATABASE_URL` trỏ đến `localhost` theo dạng `postgresql://<user>:<password>@localhost:<port>/<database>`. Điền các giá trị tương ứng từ `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_PORT` và `POSTGRES_DB`. Dừng stack đầy đủ của assignment nếu nó đang chạy trước khi chuyển sang cách chạy này.

Trong terminal API, chạy từ repo gốc. Ví dụ dưới đây dùng Assignment 1. Với Assignment 2, đặt `$assignment = 'assignment-2'` và `$composeProject = 'brewlite-a2'`.

```powershell
$assignment = 'assignment-1'
$composeProject = 'brewlite-a1'
docker compose --env-file "$assignment/.env" -f "$assignment/docker-compose.yml" -p $composeProject up -d --wait db
npm --prefix "$assignment/apps/api" ci
npm --prefix "$assignment/apps/api" run db:generate
npm --prefix "$assignment/apps/api" run db:deploy
npm --prefix "$assignment/apps/api" run db:seed
npm --prefix "$assignment/apps/api" run start:dev
```

Trong terminal web, cũng bắt đầu từ repo gốc. Với Assignment 2, dùng `$assignment = 'assignment-2'` và URL `http://localhost:3001/api/v1`.

```powershell
$assignment = 'assignment-1'
$env:NEXT_PUBLIC_API_URL = 'http://localhost:3001/api'
npm --prefix "$assignment/apps/web" ci
npm --prefix "$assignment/apps/web" run dev
```

Để kiểm tra luồng đặt món, đi từ xem menu → đăng nhập → thêm món vào giỏ → thanh toán mô phỏng → kiểm tra mã đơn → cập nhật trạng thái phục vụ.

Chạy **Postman của Assignment 1** bằng Newman khi API và dữ liệu mẫu đã sẵn sàng. Lệnh chạy từ repo gốc.

```powershell
npx --yes newman@6 run assignment-1/docs/testing/postman/BrewLite.postman_collection.json -e assignment-1/docs/testing/postman/BrewLite.local.postman_environment.json
```

Chạy **Playwright của Assignment 2** khi web, API và dữ liệu mẫu của Assignment 2 đã sẵn sàng ở cổng mặc định. `test:install` tải Chromium, cần chạy lần đầu và khi Playwright yêu cầu bản trình duyệt mới.

```powershell
npm --prefix assignment-2/tests/e2e ci
npm --prefix assignment-2/tests/e2e run test:install
$env:WEB_URL = 'http://localhost:3000'
$env:API_URL = 'http://localhost:3001/api/v1'
npm --prefix assignment-2/tests/e2e test
```

## Khi không tìm thấy package hoặc lệnh chạy

| Dấu hiệu | Cách xử lý |
| --- | --- |
| `ENOENT` tìm `package.json` hoặc thư mục assignment trống | Chạy `git submodule update --init --recursive` từ repo gốc. Dùng đường dẫn package trong bảng trên, ví dụ `npm --prefix assignment-1/apps/api run`. Repo gốc và thư mục gốc của từng assignment không có `package.json`. |
| `Missing script: "…"` | Dùng `npm --prefix <thư-mục> run` để liệt kê script. API dùng `start:dev`, web dùng `dev`, Playwright dùng `test`. Nếu tài liệu và script khác nhau, kiểm tra commit submodule bằng `git submodule status`. |
| `Cannot find module` hoặc `nest`, `next`, `vitest` không chạy được | Chạy lại `npm ci` ở đúng package. Nếu môi trường đã bỏ qua dev dependencies, dùng `npm ci --include=dev` cho package cần phát triển, build hoặc test. Nếu thiếu Prisma Client trong `apps/api/src/generated`, chạy thêm `npm run db:generate` trong `apps/api`. |
| `npm ci` báo thiếu lockfile hoặc lockfile không khớp | Kiểm tra `package.json` và `package-lock.json` có cùng commit của repo con. Nếu chính bạn vừa đổi dependency, chạy `npm install` trong package đó để cập nhật lockfile. |
| npm báo `E404` hoặc `ETARGET` khi cài dependency | Kiểm tra lại tên và version được yêu cầu. Dùng `npm view <tên-package> versions --json` và `npm config get registry` từ thư mục package. Với package private, kiểm tra registry của scope và quyền truy cập. |
| Playwright báo thiếu Chromium | Chạy `npm --prefix assignment-2/tests/e2e run test:install` rồi chạy lại test. |
| Docker báo `no such service` hoặc `target stage … could not be found` | Trong thư mục assignment, dùng `docker compose config --services` để xem ba service `db`, `api`, `web`. Nếu dùng `docker build --target`, hai Dockerfile của API và web có stage `build` và `runtime`. Lệnh `docker compose up --build` tự chọn stage cuối. |

Sau khi đổi dependency, rebuild service Docker từ thư mục assignment để image nhận lockfile mới. Ví dụ với API của Assignment 1, chạy `docker compose -p brewlite-a1 up --build -d api`. Với Assignment 2 dùng `brewlite-a2`, và với web chọn service `web`.

## Cập nhật submodule

Mỗi checkout dùng remote `origin` trỏ đến repo tương ứng. Hai repo con đều có nhánh mặc định `main`. Repo gốc lưu commit đã chọn của mỗi submodule.

1. Trong submodule cần sửa, chạy `git switch main`, cập nhật nhánh, rồi kiểm thử, commit và push lên `origin/main` của repo con.
2. Quay lại repo gốc. Chạy `git add assignment-1` hoặc `git add assignment-2` cho module vừa cập nhật, sau đó commit và push repo gốc.
3. Người lấy bản cập nhật chạy `git pull --ff-only` và `git submodule update --init --recursive` từ repo gốc.
