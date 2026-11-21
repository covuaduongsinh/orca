# Hướng dẫn Chuẩn: Triển khai NocoBase 3 lên Dokploy bằng Docker Compose

> **Mục tiêu**: Hướng dẫn chi tiết từng bước (Step-by-Step) quy trình triển khai ứng dụng NocoBase 3 (hoặc Node.js monorepo tương tự) lên VPS thông qua **Dokploy** bằng **Docker Compose (Raw)**. Tích hợp cơ sở dữ liệu **PostgreSQL 16**, tự động cấp chứng chỉ **HTTPS SSL (Let's Encrypt)**, tối ưu định tuyến **Traefik WebSocket** và phòng tránh toàn bộ các bẫy lỗi (Footguns) thực tế đã gặp phải (Nixpacks, TypeScript strict check, Private Git).

---

## 1. Tổng quan Kiến trúc triển khai

Mô hình triển khai chuẩn cho NocoBase 3 trên Dokploy được tối ưu hóa như sau:

```
[ Trình duyệt Client ]
        │ HTTPS (443) / WSS
        ▼
[ Traefik Reverse Proxy (Dokploy) ]
   ├── let's encrypt (SSL tự động)
   ├── Route HTTP (Host: app.domain.com) ─────────────┐
   └── Route WebSocket (/main/ws + X-Forwarded-Proto)  │
                                                      ▼
                                           [ Container NocoBase App ]
                                           (Port 13000, Node 20 Slim)
                                                      │
                                                      │ PostgreSQL (5432)
                                                      ▼
                                           [ Container PostgreSQL 16 ]
                                           (Alpine, shared_buffers 64MB)
```

### Tại sao chọn Docker Compose thay vì Nixpacks (Application)?

- **Nixpacks (Dokploy Application)** tự động tải Node 24, gây lỗi không tương thích với `pnpm VM dynamic imports` và `corepack`. Ngoài ra, container thiếu các thư viện C++ (`python3`, `make`, `g++`), làm thất bại quá trình biên dịch các module gốc (như `better-sqlite3`, `@napi-rs/canvas`).
- **Docker Compose (Raw)** cho phép kiểm soát 100% môi trường build qua `Dockerfile` (Node 20 Bookworm Slim có đầy đủ build tools), cô lập hoàn toàn cơ sở dữ liệu PostgreSQL trong cùng một mạng nội bộ (`internal network`) và quản lý volume bền vững.

---

## 2. Các bẫy lỗi cần tránh (Footguns)

| Bẫy lỗi (Footgun)                                         | Nguyên nhân thực tế                                                                                                                                           | Giải pháp chuẩn                                                                                                                                               |
| :-------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1. Dùng Service "Application" + Nixpacks**              | Nixpacks tự kéo Node 24, sập `corepack` và không biên dịch được `better-sqlite3`. Thêm `g++` vào `NIXPACKS_PKGS` bị lỗi cú pháp Nix.                          | **Luôn chọn loại `Compose` với Provider `Raw`**.                                                                                                              |
| **2. Git Clone lỗi `could not read Username` (Exit 128)** | Docker daemon trên Dokploy kéo mã nguồn từ repo Private qua `https://github.com/...` nhưng không có SSH key / Access Token.                                   | Chuyển repo sang **Public** (an toàn vì secrets nằm trong tab Environment) HOẶC dùng đường dẫn thư mục nội bộ VPS: `context: /home/orca/orca/projects/<app>`. |
| **3. Lỗi TypeScript `TS2345 / TS2352` khi `pnpm build`**  | Môi trường phát triển (`pnpm dev`) bỏ qua typecheck chặt, nhưng `Dockerfile` chạy `pnpm build` (`tsc`) sẽ chặn đứng quá trình đóng gói image nếu có lỗi type. | Luôn chạy `pnpm build` kiểm tra trước khi push code lên GitHub. Sửa triệt để các biến type `unknown` hoặc ép kiểu `AuthorizationContext`.                     |
| **4. Lỗi WebSocket: Mất kết nối Real-time**               | Traefik mặc định gửi header `X-Forwarded-Proto: wss` cho kết nối WebSocket, khiến NocoBase kiểm tra HTTPS origin thất bại và ngắt kết nối.                    | Cấu hình Traefik middleware ghi đè `X-Forwarded-Proto=https` cho đường dẫn `/main/ws`.                                                                        |

---

## 3. Quy trình thực hiện chi tiết

### Bước 1: Chuẩn bị mã nguồn & Dockerfile trong dự án

Trong thư mục dự án NocoBase trên máy phát triển / VPS (ví dụ `nocofin` hoặc `nococoach`):

#### 1.1. Tạo file `Dockerfile` chuẩn tại gốc dự án

```dockerfile
FROM node:20-bookworm-slim

# Cài đặt công cụ biên dịch C++ cần thiết cho sqlite và các native module
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    make \
    g++ \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g pnpm@9

WORKDIR /app

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml* ./
RUN pnpm install --no-frozen-lockfile

COPY . .

RUN pnpm build

EXPOSE 13000

CMD ["pnpm", "start"]
```

#### 1.2. Kiểm tra typecheck và build trước khi đẩy code

```bash
pnpm build
```

> [!WARNING]
> Nếu xuất hiện lỗi đỏ dạng `error TS2345: Argument of type 'unknown' is not assignable to parameter of type 'string'`, hãy kiểm tra lại các file service/route vừa viết, ép kiểu chính xác (ví dụ `String(...)` hoặc `as string`), sau đó build lại cho đến khi đạt `Build complete`.

![Lỗi TypeScript chặn build Docker](./images/nocobase-dokploy/01_typescript_build_error.png)

#### 1.3. Commit và đẩy lên GitHub

```bash
git add .
git commit -m "chore: add dockerfile and fix typescript build for dokploy deployment"
git push origin main
```

---

### Bước 2: Tạo Service Compose trên Dokploy

1. Đăng nhập vào bảng điều khiển Dokploy (`https://dokploy.dsc.edu.vn`).
2. Vào menu **Projects** > Chọn dự án của bạn (ví dụ: `Quản lý giáo dục` hoặc `Tài chính`).
3. Bấm nút **`+ Create Service`** > Chọn **`Compose`** _(Lưu ý: KHÔNG chọn Application)_.
4. Đặt tên Service (ví dụ: `nocofin` hoặc `nococoach`).

---

### Bước 3: Cấu hình `docker-compose.yml` (Raw Provider)

1. Trong trang quản lý của Service vừa tạo, tại mục **Provider**, chọn **`Raw`**.
2. Dán toàn bộ nội dung cấu hình dưới đây vào ô **Compose File** (thay thế `<owner>`, `<app-name>` và `<domain>` theo dự án thực tế):

```yaml
# Triển khai NocoBase trên Dokploy (nguồn "raw", project `<app-name>`).
# Build từ Dockerfile của repo; toàn bộ mật khẩu nằm ở tab Environment của Dokploy.
services:
  app:
    build:
      context: https://github.com/<owner>/<app-name>.git#main
    image: <app-name>-app:main
    restart: unless-stopped
    init: true
    command:
      - sh
      - -c
      - '[ -f "$$APP_CONFIG_FILE" ] || cp /app/config.example.yml "$$APP_CONFIG_FILE"; exec node dist/server/standalone.js'
    depends_on:
      db:
        condition: service_healthy
    environment:
      TZ: Asia/Ho_Chi_Minh
      APP_BASE_PATH: /main
      APP_CONFIG_FILE: /app/storage/config.yml
      APP_PUBLIC_ORIGIN: ${APP_PUBLIC_ORIGIN:-https://<domain>}
      DB_DIALECT: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_DATABASE: ${DB_DATABASE:-<app-name>}
      DB_USERNAME: ${DB_USERNAME:-<app-name>}
      DB_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}
      SECRETS_KEYS: ${SECRETS_KEYS:?SECRETS_KEYS is required}
      INITIAL_ADMIN_USERNAME: ${INITIAL_ADMIN_USERNAME:-admin}
      INITIAL_ADMIN_EMAIL: ${INITIAL_ADMIN_EMAIL:?INITIAL_ADMIN_EMAIL is required}
      INITIAL_ADMIN_PASSWORD: ${INITIAL_ADMIN_PASSWORD:?INITIAL_ADMIN_PASSWORD is required}
      NODE_OPTIONS: --max-old-space-size=1024
    volumes:
      - <app-name>-storage:/app/storage
    expose:
      - '13000'
    labels:
      # Định tuyến WebSocket Traefik chuẩn cho NocoBase
      - traefik.http.middlewares.<app-name>-forwarded-https.headers.customrequestheaders.X-Forwarded-Proto=https
      - traefik.http.routers.<app-name>-ws.rule=Host(`<domain>`) && Path(`/main/ws`)
      - traefik.http.routers.<app-name>-ws.entrypoints=websecure
      - traefik.http.routers.<app-name>-ws.priority=1000
      - traefik.http.routers.<app-name>-ws.tls.certresolver=letsencrypt
      - traefik.http.routers.<app-name>-ws.middlewares=<app-name>-forwarded-https@docker
      - traefik.http.routers.<app-name>-ws.service=<app-name>-ws
      - traefik.http.services.<app-name>-ws.loadbalancer.server.port=13000
    mem_limit: 1536m
    cpus: 1.5

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    command: [postgres, -c, shared_buffers=64MB, -c, max_connections=30, -c, work_mem=4MB]
    environment:
      TZ: Asia/Ho_Chi_Minh
      POSTGRES_DB: ${DB_DATABASE:-<app-name>}
      POSTGRES_USER: ${DB_USERNAME:-<app-name>}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}
    volumes:
      - <app-name>-pg:/var/lib/postgresql/data
    mem_limit: 384m
    cpus: 0.5
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U ${DB_USERNAME:-<app-name>} -d ${DB_DATABASE:-<app-name>}']
      interval: 30s
      timeout: 5s
      start_period: 30s
      retries: 5

volumes:
  <app-name>-storage:
  <app-name>-pg:
```

3. Bấm **Save** ở góc dưới bên phải.

---

### Bước 4: Thiết lập Biến môi trường (`Environment`)

1. Chuyển sang tab **`Environment`**.
2. Nhập các giá trị bảo mật thực tế:

```bash
DB_PASSWORD=TaoMotMatKhauDatabaseThatManh2026!
SECRETS_KEYS=TaoMotChuoiNgauNhienDaiItNhat32KyTuHexOrBase64
INITIAL_ADMIN_EMAIL=admin@dsc.edu.vn
INITIAL_ADMIN_PASSWORD=MatKhauDangNhapAdminNocoBase2026!
```

3. Bấm **Save**.

---

### Bước 5: Cấu hình Tên miền (Domain) & Chứng chỉ HTTPS

1. **Cấu hình DNS**: Đăng nhập trang quản lý DNS (Cloudflare, Tenten, Mắt Bão...), tạo bản ghi:
   - **Type**: `A`
   - **Name / Host**: `<subdomain>` (ví dụ `nocofin`)
   - **Target / Value**: `<IP_PUBLIC_CUA_VPS>`
   - **Proxy status**: DNS only (hoặc tắt proxy màu cam nếu dùng Let's Encrypt trực tiếp từ Dokploy).

2. **Cấu hình trên Dokploy**:
   - Chuyển sang tab **`Domains`**.
   - Bấm **`Add Domain`**:
     - **Host**: `<domain>` (ví dụ `nocofin.dsc.edu.vn`)
     - **Service**: `app`
     - **Port**: `13000`
     - **HTTPS**: Bật **ON**
     - **Certificate Provider**: Chọn **`Let's Encrypt`**
   - Bấm **Save / Create**.

---

### Bước 6: Kích hoạt Triển khai (Deploy) & Xác minh

1. Quay lại tab **`General`**, bấm **`🚀 Deploy`**.
2. Bấm vào tab **`Deployments`** để theo dõi nhật ký:
   - Docker daemon sẽ clone repo từ GitHub.
   - Chạy lệnh build image theo `Dockerfile`.
   - Biên dịch Vite client và TypeScript server.
   - Khởi chạy PostgreSQL và kích hoạt NocoBase standalone server.

![Dokploy Build và Deploy thành công](./images/nocobase-dokploy/02_dokploy_build_success.png)

3. Khi màn hình báo `Build complete` và `DONE`, mở trình duyệt truy cập:
   👉 **`https://<domain>`** (ví dụ: `https://nocofin.dsc.edu.vn`)
4. Đăng nhập bằng tài khoản quản trị đã khai báo trong biến môi trường:
   - **Email**: `INITIAL_ADMIN_EMAIL`
   - **Password**: `INITIAL_ADMIN_PASSWORD`

---

## 4. Tự động hóa qua Skill

Quy trình này đã được đóng gói thành skill hệ thống tại:

- **Đường dẫn**: `C:\Users\duongsinh\AppData\Roaming\orca\antigravity-chat\config\skills\nocobase-dokploy-compose\SKILL.md`
- **Tên skill**: `nocobase-dokploy-compose`

Mỗi khi cần triển khai một dự án mới (như `nococoach`, `nococrm`), trợ lý AI sẽ tự động kích hoạt skill này để tạo cấu hình Compose, kiểm tra build và hướng dẫn triển khai tức thì.
