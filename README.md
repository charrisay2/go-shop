# Go Shop — CI/CD với GitHub Actions + Telegram

Ứng dụng **CRUD sản phẩm + upload ảnh** viết bằng **Go (Gin) + PostgreSQL** (backend) và **React (Vite)** (frontend), được **test → build → deploy tự động lên VPS** mỗi khi `git push` lên nhánh `main`, kèm **thông báo Telegram** báo thành công / thất bại.

| | |
|---|---|
| 🌐 Website production | **https://go.congsinhvieen.id.vn** (HTTPS Let's Encrypt) |
| 📦 Source code | **https://github.com/charrisay2/go-shop** |
| ⚙️ Workflows | [`.github/workflows/ci.yml`](.github/workflows/ci.yml) · [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) |
| 🎬 Video demo | `demo-cicd-goshop.mp4` (kèm trong bài nộp) |

![Website production](docs/01-website.png)

---

## 1. Kiến trúc

```
┌──────────────┐   git push main    ┌───────────────────────── GitHub Actions ─────────────────────────┐
│  Máy local   │ ─────────────────▶ │  CI (ci.yml):  go vet → go test → go build │ npm ci → build     │
└──────────────┘                    │  Deploy (deploy.yml):                                            │
                                    │    go test → build binary Linux → npm ci → build dist           │
                                    │    → scp lên VPS → mv atomic → systemctl restart go-shop         │
                                    │    → curl /api/health → Telegram ✅ / ❌                         │
                                    └───────────────────────────────┬──────────────────────────────────┘
                                                                    │ SSH (password, GitHub Secrets)
                                                                    ▼
┌───────────────────────────── VPS 103.57.222.117 (Ubuntu 24.04, KHÔNG cài Go/Node) ─────────────────────────────┐
│  Nginx :80/:443  ── HTTPS (Let's Encrypt) ──▶ /var/www/go-shop/dist  (React build, SPA fallback)              │
│                  ── /api/  ─────────────────▶ 127.0.0.1:8080  systemd `go-shop.service` (binary Go tĩnh)      │
│                  ── /uploads/ ──────────────▶ /var/www/go-shop/uploads/  (ảnh người dùng upload)             │
│  PostgreSQL 16   ── 127.0.0.1:5432 only ────▶ DB `goshop` (user `goshop`) · bảng `products`                   │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Thành phần | Lựa chọn |
|---|---|
| Backend | Go 1.23 · Gin v1.10.1 · pgx/v5 v5.7.5 · godotenv v1.5.1 |
| Frontend | React 19 · Vite 8 · axios (proxy `/api`, `/uploads` khi dev) |
| CSDL | PostgreSQL 16 (chỉ nghe `127.0.0.1` / `::1`) |
| CI/CD | GitHub Actions (`ubuntu-latest`, `setup-go@v5` Go 1.23, `setup-node@v4` Node 20) |
| Deploy | `appleboy/scp-action@v0.1.7` + `appleboy/ssh-action@v1.0.3` |
| Chạy nền | `systemd` unit `go-shop.service` (`Restart=always`, enabled) |
| Web server | Nginx + Let's Encrypt (`certbot --nginx`, HTTP → HTTPS 301) |
| Thông báo | Telegram Bot API (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`) |

---

## 2. Cấu trúc thư mục

```
go-shop/
├── .github/workflows/
│   ├── ci.yml                 # go vet + go test + build thử | npm ci + build thử
│   └── deploy.yml             # test → build → scp → restart → health check → Telegram
├── backend/
│   ├── main.go                # khởi tạo Gin, route, static /uploads, đọc .env
│   ├── db.go                  # pgxpool + auto CREATE TABLE IF NOT EXISTS products
│   ├── handlers.go            # list/get/create/update/delete + health + upload ảnh
│   ├── main_test.go           # unit test sanitizeFilename (kể cả chống path traversal)
│   ├── schema.sql             # bảng products (id, name, price, description, image, created_at)
│   ├── go.mod / go.sum
│   └── uploads/.gitkeep       # ảnh upload lưu ở đây (không commit ảnh)
├── frontend/
│   ├── src/App.jsx            # form thêm/sửa/xoá + danh sách sản phẩm + preview ảnh
│   ├── src/App.css, index.css, main.jsx
│   ├── index.html             # <title>Go Shop — Quản lý sản phẩm</title>
│   ├── vite.config.js         # proxy /api, /uploads → http://localhost:8080
│   └── package.json
├── docs/                      # ảnh chụp minh chứng (website, Actions, Telegram)
├── .gitignore                 # node_modules/, dist/, backend/server, .env, uploads/*, *.log
└── README.md
```

> Repo **không chứa** `.env`, binary, `node_modules` hay `dist` — tất cả đều nằm trong `.gitignore`.

---

## 3. API

| Method | Endpoint | Mô tả |
|---|---|---|
| GET | `/api/health` | `{"status":"ok"}` — dùng cho health check sau deploy |
| GET | `/api/products` | Danh sách sản phẩm (mới nhất trước) |
| GET | `/api/products/:id` | Chi tiết 1 sản phẩm |
| POST | `/api/products` | Tạo mới (`multipart/form-data`: `name`, `price`, `description`, `image`) → 201 |
| PUT | `/api/products/:id` | Cập nhật (có thể upload ảnh mới, ảnh cũ bị xoá) |
| DELETE | `/api/products/:id` | Xoá sản phẩm + xoá file ảnh |
| GET | `/uploads/<file>` | Ảnh đã upload (Nginx phục vụ trực tiếp) |

Upload chỉ cho phép file ảnh (`image/*`), tối đa 5 MB, tên file được `sanitizeFilename` làm sạch (`[^a-z0-9.]` → `-`) và gắn timestamp để không trùng.

---

## 4. Chạy local (dev)

```bash
# 1. PostgreSQL local + database
createdb goshop
psql goshop -f backend/schema.sql

# 2. Backend — tạo backend/.env
cat > backend/.env <<'EOF'
PORT=8080
DATABASE_URL=postgres://goshop:goshop123@127.0.0.1:5432/goshop?sslmode=disable
EOF
cd backend && go run .

# 3. Frontend (terminal khác)
cd frontend && npm install && npm run dev     # http://localhost:5173
```

---

## 5. Hạ tầng VPS (đã setup sẵn)

VPS **không cài Go/Node** — runner build ra binary Linux tĩnh (`CGO_ENABLED=0 GOOS=linux GOARCH=amd64`) và `dist/` rồi copy thẳng lên.

- **PostgreSQL 16**: user/db `goshop`, bảng `products`; `listen_addresses = 'localhost'` (chỉ `127.0.0.1:5432` và `[::1]:5432`).
- **Thư mục**: `/var/www/go-shop/{server, dist/, uploads/, .env (chmod 600)}`.
- **systemd** `/etc/systemd/system/go-shop.service`:

```ini
[Unit]
Description=Go Shop API (Go + Gin + PostgreSQL)
After=network.target postgresql.service

[Service]
Type=simple
WorkingDirectory=/var/www/go-shop
EnvironmentFile=/var/www/go-shop/.env
ExecStart=/var/www/go-shop/server
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

- **Nginx** `/etc/nginx/sites-available/go-shop` → `sites-enabled`, `server_name go.congsinhvieen.id.vn`:
  - `client_max_body_size 10M;`
  - `root /var/www/go-shop/dist; try_files $uri $uri/ /index.html;` (SPA fallback)
  - `location /api/ { proxy_pass http://127.0.0.1:8080; ... }`
  - `location /uploads/ { alias /var/www/go-shop/uploads/; }`
- **HTTPS**: `certbot --nginx -d go.congsinhvieen.id.vn -d congsinhvieen.id.vn -d shop.congsinhvieen.id.vn --expand` → chứng chỉ dùng chung, hạn 2027-03-27, HTTP 301 → HTTPS. `certbot renew --dry-run` OK (systemd timer tự gia hạn).
- **DNS**: bản ghi `go A 103.57.222.117` (TTL 3600) tại PA Vietnam.
- **Tường lửa**: `ufw` chỉ mở 22/24700 (SSH), 80, 443; PostgreSQL không lộ ra ngoài; cổng 8080 chỉ truy cập nội bộ qua Nginx.
- **Cổng**: backend dùng `8080` (các app khác trên VPS: MERN API `5000`, demo-api `5001`, Prometheus `9090`, Grafana `3001`).

---

## 6. GitHub Secrets

Vào **Settings → Secrets and variables → Actions** của repo, thêm 6 secret (không nằm trong code):

| Secret | Ý nghĩa |
|---|---|
| `VPS_HOST` | IP VPS |
| `VPS_PORT` | Cổng SSH |
| `VPS_USER` | User SSH (`root`) |
| `VPS_PASSWORD` | Mật khẩu SSH |
| `TELEGRAM_BOT_TOKEN` | Token bot Telegram |
| `TELEGRAM_CHAT_ID` | Chat ID nhận thông báo |

---

## 7. Luồng CI/CD

### `ci.yml` — chạy ở mọi `push` lên `main` và mọi `pull_request`
- **backend**: `go vet ./...` → `go test -v ./...` → `go build -o /dev/null .`
- **frontend**: `npm ci` → `npm run build`

### `deploy.yml` — chỉ chạy khi `push` lên `main` (`concurrency: deploy-production`, `cancel-in-progress: true`)

| # | Step | Việc làm |
|---|---|---|
| 1 | `actions/checkout@v4` | Lấy code |
| 2 | `actions/setup-go@v5` | Cài Go 1.23 + cache `go.sum` |
| 3 | **Test backend** | `go test ./...` — **fail ở đây là dừng, không deploy** |
| 4 | **Build binary Linux** | `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o server .` |
| 5 | `actions/setup-node@v4` | Cài Node 20 + cache `package-lock.json` |
| 6 | **Build frontend** | `npm ci && npm run build` |
| 7 | **Copy binary + dist lên VPS** | `scp` → `/tmp/goshop-deploy` |
| 8 | **Restart service** | `mv` atomic binary (tránh *text file busy*) → thay `dist/` → `systemctl restart go-shop` → `sleep 2` → `curl -fs http://127.0.0.1:8080/api/health` |
| 9 | **Telegram — deploy thành công** (`if: success()`) | ✅ + actor + commit message + link website |
| 10 | **Telegram — deploy thất bại** (`if: failure()`) | ❌ + actor + commit message + link log run |

> Vì `curl -fs .../api/health` nằm cuối step restart, nếu app không sống lại thì step đỏ → workflow đỏ → Telegram báo ❌.

---

## 8. Kết quả thực tế (đã chạy thật trên production)

Lịch sử Actions: **xanh → xanh → đỏ → xanh**

| Lần push | Commit | Nội dung | CI | Deploy | Production | Telegram |
|---|---|---|---|---|---|---|
| 1 | `7863b9a` | Go shop: CRUD product + upload anh | ✅ 55s [run](https://github.com/charrisay2/go-shop/actions/runs/52116801420) | ✅ 1m40s [run](https://github.com/charrisay2/go-shop/actions/runs/52116801427) | Lên sóng lần đầu | ✅ 20:39 |
| 2 | `69ee2ed` | doi tieu de thanh Go Shop v2 | ✅ 22s [run](https://github.com/charrisay2/go-shop/actions/runs/52118995714) | ✅ 1m11s [run](https://github.com/charrisay2/go-shop/actions/runs/52118995721) | Tiêu đề thành "Go Shop v2" | ✅ 20:58 |
| 3 | `8b9e390` | co tinh lam hong test | ❌ 25s [run](https://github.com/charrisay2/go-shop/actions/runs/52119386341) | ❌ 33s [run](https://github.com/charrisay2/go-shop/actions/runs/52119386377) | **Không đổi** (vẫn v2) | ❌ 21:00 |
| 4 | `1f5ac9b` | sua test, deploy lai | ✅ 23s [run](https://github.com/charrisay2/go-shop/actions/runs/52119853339) | ✅ 1m9s [run](https://github.com/charrisay2/go-shop/actions/runs/52119853361) | Deploy bản sửa, chạy bình thường | ✅ 21:05 |

### Minh chứng

**Lịch sử Actions: xanh → xanh → đỏ → xanh**

![GitHub Actions history](docs/02-github-actions-history.png)

**Deploy #4 thành công — 13 step xanh**

![Deploy success](docs/03-deploy-success-job.png)

**Deploy #3 thất bại tại step "Test backend" — dừng trước khi copy/deploy nên production không đổi**

![Deploy failed](docs/04-deploy-failed-test-backend.png)

**CI #3 thất bại — unit test `sanitizeFilename()` trả `my-photo--1-.png` nhưng test (cố tình sửa) muốn `my-photo--1-.PNG`**

![CI failed](docs/05-ci-failed-unit-test.png)

**Telegram ✅ thành công**

![Telegram success](docs/06-telegram-success.png)

**Telegram ❌ thất bại — kèm link log Actions**

![Telegram failure](docs/07-telegram-failure.png)

---

## 9. Ghi chú kỹ thuật & xử lý sự cố

- **`go.mod` ghi `go 1.23.0`**: `go mod tidy` kéo `github.com/rogpeppe/go-internal` bản mới đòi Go 1.25 → đã pin `v1.13.1` để khớp `go-version: '1.23'` trên runner.
- **Vite 8** yêu cầu Node `^20.19` hoặc `>=22.12`; runner dùng Node 20 bản mới nhất nên `npm ci && npm run build` chạy ổn.
- **Thay binary đang chạy**: không ghi đè trực tiếp (lỗi *text file busy*) mà `mv` sang `server.new` rồi `mv -f` đè lên `server` (atomic trên cùng filesystem).
- **Ảnh upload không bị mất khi deploy**: `dist/` bị thay mới nhưng `uploads/` nằm ngoài, Nginx `alias` trỏ thẳng vào `/var/www/go-shop/uploads/`.
- **`uploads/` sau khi `mv` thuộc `root:root`** nhưng service chạy bằng `root` nên vẫn ghi/xoá ảnh bình thường.
- **PostgreSQL chỉ nghe localhost**: `DATABASE_URL` dùng `127.0.0.1:5432`, `ss -ltn` chỉ thấy `127.0.0.1:5432` và `[::1]:5432`.
- **Cổng 8080** bị `ufw` chặn từ ngoài; mọi traffic vào qua Nginx (80/443).
- **`certbot --expand`** để thêm `go.congsinhvieen.id.vn` vào chứng chỉ đang có của `congsinhvieen.id.vn` + `shop.congsinhvieen.id.vn`, kèm `--redirect` bật HTTP → HTTPS.
- **`ci.yml` và `deploy.yml` chạy song song** cho cùng một push; `deploy.yml` tự `go test ./...` lại nên vẫn an toàn nếu chỉ có deploy.
- **`git push` sau khi đã có video**: mọi push lên `main` đều kích hoạt deploy + gửi Telegram — đó là hành vi đúng.

---

## 10. Chạy lại / kiểm tra nhanh

```bash
# Kiểm tra production
curl -s -o /dev/null -w "%{http_code} -> %{redirect_url}\n" http://go.congsinhvieen.id.vn/   # 301 → https
curl -s https://go.congsinhvieen.id.vn/api/health                                          # {"status":"ok"}
curl -s https://go.congsinhvieen.id.vn/api/products

# Thêm sản phẩm kèm ảnh
curl -s -X POST https://go.congsinhvieen.id.vn/api/products \
  -F "name=Bàn phím cơ Go" -F "price=990000" -F "description=Hot-swap" \
  -F "image=@ao-thun.png;type=image/png"

# Trên VPS
systemctl status go-shop --no-pager
journalctl -u go-shop -n 50 --no-pager
```
