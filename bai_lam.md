# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### 4.3.1 Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up` báo db thoát ngay, log db: `Database is uninitialized and POSTGRES_PASSWORD not specified` (xem bằng `docker logs shoplite-km-db-1`) | Compose khai báo `POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}` nhưng `.env` chỉ có `DB_PASSWORD`, biến rỗng nên Postgres từ chối khởi động | Đổi `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong `junior/docker-compose.yml` để trùng biến trong `.env` | `docker compose -f junior/docker-compose.yml up -d` rồi `docker compose -f junior/docker-compose.yml ps` thấy db Up (healthy) |
| 2 | app log: `Connection to localhost:5432 refused` / không kết nối được CSDL (xem `docker logs shoplite-km-app-1`) | `DB_HOST: postgres` — không có dịch vụ nào tên `postgres`, tên dịch vụ thật là `db` | Sửa `DB_HOST: db` trong `junior/docker-compose.yml` | `curl http://localhost:8080/actuator/health` trả `{"status":"UP","components":{"db":{"status":"UP"}}}` |
| 3 | proxy nginx không nhận request / lỗi 502 hoặc không lắng nghe (xem `docker logs shoplite-km-proxy-1`) | Cấu hình mount vào `/etc/nginx/nginx.conf` nhưng file chỉ chứa `server{}` (nginx.conf đầy đủ phải có `events{}`, `http{}`); ngoài ra `proxy_pass http://shop-app:8080` — không có host `shop-app`, tên dịch vụ là `app` | Đổi cấu hình thành server-block chuẩn đặt ở `/etc/nginx/conf.d/` và `proxy_pass http://app:8080`. Do bind mount file trên Windows hay lỗi, proxy được build thành image nhỏ (`junior/nginx/Dockerfile` COPY `default.conf` vào `/etc/nginx/conf.d/`) | `curl -w "%{http_code}" http://localhost:8080/api/products` trả `200` |
| 4 | app bị crash khi lần đầu `up` trên volume trống, phải `docker compose restart` app mới lên (xem log app: lỗi kết nối db khi db còn đang init) | `depends_on: - db` chỉ đảm bảo thứ tự tạo container, không đảm bảo Postgres đã sẵn sàng nhận kết nối; volume trống phải initdb vài giây | Thêm healthcheck cho db (`pg_isready`) và đổi `depends_on` của app sang `condition: service_healthy`; thêm healthcheck cho app bằng `/actuator/health` | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d`, chờ `docker compose ps` thấy cả 3 healthy, `docker inspect shoplite-km-app-1 --format '{{.RestartCount}}'` = 0 |
| 5 | db/app/proxy không tự khởi động lại sau khi máy/container bị dừng; không kiểm tra được trạng thái healthy | Thiếu `restart` và `healthcheck` | Thêm `restart: unless-stopped` cho cả 3 dịch vụ, healthcheck db (pg_isready) và app (wget /actuator/health) | `docker compose -f junior/docker-compose.yml ps` hiển thị `(healthy)` cho db và app |
| 6 | `docker run -p 8080:8080 ...` chạy được nhưng trên máy thi bị kẹt: nhiều dịch vụ khác tranh cổng, và curl tới `localhost:8080` dính IPv6 của WSL relay | Máy có sẵn các dịch vụ khác nghe 8080 (xem `netstat -ano | findstr :8080`), curl ưu tiên `::1` | Tạm dừng container chiếm cổng (`docker stop bton-backend`), curl bằng IPv4: `curl http://127.0.0.1:8080/...` | `curl -4 http://127.0.0.1:8080/api/products` trả 200 |

### 4.3.2 Pipeline phát hành (release.yml): lỗi đã sửa

| # | Hiện tượng | Nguyên nhân | Cách sửa |
|---|---|---|---|
| 1 | Push tag `release-1` không chạy pipeline (Actions không có run nào) | Trigger khai báo `branches: ['release-*']` — lọc theo nhánh, không phải tag | Đổi sang `on: push: tags: ['release-*']` |
| 2 | Bước Test fail: `./gradlew: No such file or directory` | `gradlew` nằm trong `app/` nhưng workflow chạy ở root repo | Thêm `working-directory: app` và `chmod +x gradlew` trước khi chạy |
| 3 | Test fail: `invalid target release: 17` (compile Java) | Workflow cài Java 11, project dùng Java 17 | `java-version: '17'` |
| 4 | Bước Build and push fail: `unable to prepare context: path "." not found` / build sai nội dung | Context để `.` (root repo) trong khi Dockerfile nằm ở `app/` | `context: ./app` |
| 5 | Đẩy image fail: `denied: installation not allowed` (403 GHCR) | Workflow thiếu `permissions: packages: write` cho `GITHUB_TOKEN` | Thêm khối `permissions: contents: read, packages: write` |
| 6 | Tên image có thể sai khi tài khoản GitHub có chữ in hoa (GHCR chỉ nhận in thường) | Dùng thẳng `github.repository_owner` | Thêm bước chuẩn hoá `${GITHUB_REPOSITORY_OWNER,,}` sang in thường rồi mới ghép tag image |

Nâng cao đã làm thêm trong pipeline: chỉ đẩy image sau khi `./gradlew test` xanh (các bước tuần tự, nếu test fail job dừng trước bước push); gắn thêm tag `latest`; truyền `--build-arg APP_VERSION=${{ github.ref_name }}` để image trả đúng `/api/version`.

### 4.3.3 Kiểm chứng cuối

```bash
cp junior/.env.example junior/.env
docker compose -f junior/docker-compose.yml up -d --build
curl http://127.0.0.1:8080/api/products        # 200, []
curl http://127.0.0.1:8080/actuator/health    # status UP, db UP
docker compose -f junior/docker-compose.yml ps  # 3 dịch vụ, db+app healthy
```

Nâng cao: `docker build --build-arg APP_VERSION=release-1 -t shoplite-test ./app` rồi
`docker run --rm -e SPRING_PROFILES_ACTIVE=local -p 8080:8080 shoplite-test` →
`curl http://localhost:8080/api/version` trả `{"version":"release-1"}` (đã kiểm chứng cục bộ, tag `release-1` khi push sẽ cho kết quả tương tự trên GHCR).

### 4.3.4 Nâng cao đã làm

- a) Chỉ `proxy` mở cổng ra máy (`ports: 8080:80`); `db` và `app` không có `ports`, chỉ giao tiếp trong mạng compose nội bộ. Cả 3 dịch vụ có `restart: unless-stopped`.
- b) `mem_limit: 512m` cho app.
- c) Pipeline chỉ push image sau khi test xanh, và gắn thêm tag `latest`.
- d) Image trả `GET /api/version` đúng tên tag (build-arg `APP_VERSION`, đã kiểm chứng: `{"version":"release-1"}`).

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán vì sao `docker compose up` không lên cả 3 dịch vụ, lỗi nằm ở đâu trong compose/nginx/env | AI chỉ ra 4 lỗi chính: biến `POSTGRES_PASSWORD` không khớp `DB_PASSWORD` trong .env; `DB_HOST: postgres` sai tên dịch vụ; mount server-block vào `nginx.conf`; `proxy_pass` trỏ host `shop-app` không tồn tại | Giữ tất cả, tự kiểm tra lại từng dòng trong file gốc và xác nhận đúng như vậy |
| 2 | Cách để app chỉ khởi động khi db sẵn sàng thật | Gợi ý healthcheck `pg_isready` cho db + `depends_on: condition: service_healthy` cho app | Giữ; bổ sung `start_period` cho cả 2 để lần đầu volume trống không bị coi là fail |
| 3 | Cách viết healthcheck cho app Spring Boot trong image Alpine | Gợi ý `wget -qO- http://localhost:8080/actuator/health` kết hợp grep `status":"UP"` | Giữ, vì Alpine có busybox wget sẵn, không cần cài curl vào image |
| 4 | Pipeline release.yml chạy không khi push tag | AI phát hiện trigger sai (branches thay vì tags), thiếu working-directory, Java 11 thay vì 17, context sai, thiếu permissions packages:write | Giữ toàn bộ, tự thêm bước lowercase owner cho GHCR vì tài khoản có thể viết hoa |
| 5 | Cách để image phát hành trả đúng version của tag qua /api/version | Gợi ý dùng `ARG APP_VERSION` + `ENV` trong Dockerfile và `--build-arg` từ CI | Giữ, nhưng lần đầu đặt ARG sai chỗ (ngoài stage cuối) nên version trả rỗng; tự sửa bằng khai báo lại ARG trong stage runtime, kiểm chứng lại trả `release-1` |
| 6 | Trên Windows, bind mount file cấu hình nginx vào container toàn bộ thấy là directory/mount rỗng | AI cho biết đây là lỗi file-sharing của Docker Desktop trên máy này, thử restart Docker/WSL vẫn không khỏi | Bỏ hướng bind mount, thay bằng build image proxy nhỏ COPY cấu hình — vừa chạy được trên máy vừa tốt hơn cho production |
| 7 | curl localhost:8080 trả HTTP 000/empty reply dù hệ thống vẫn chạy | AI nghi vấn proxy env var rồi phát hiện [::1]:8080 bị wslrelay chiếm và cổng IPv4 bị container khác dùng | Giữ cách xử lý: tạm dừng container chiếm cổng, curl bằng IPv4 `127.0.0.1` |
