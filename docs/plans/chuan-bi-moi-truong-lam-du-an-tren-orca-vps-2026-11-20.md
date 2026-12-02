# Chuẩn bị môi trường làm dự án trên Orca VPS (2026-11-20)

Tiếp nối: `trien-khai-orca-vps-tailscale-2026-11-20.md`. Server Orca chạy dưới user `orca` trên VPS `217.15.160.118` (Tailscale `100.73.228.33`). Mọi terminal và agent mở trong Orca đều chạy bằng user này, với `PATH`, khoá và credential riêng của nó.

## 1. Khảo sát hiện trạng

| Nhóm         | Đã có                                            | Thiếu                                     |
| ------------ | ------------------------------------------------ | ----------------------------------------- |
| Git / GitHub | git 2.43, gh 2.97, identity `covuaduongsinh`     | Đăng nhập GitHub (gh), credential helper  |
| JavaScript   | node 24.18, npm 11, pnpm 9.15 (global)           | yarn qua corepack cho user, bun           |
| Python       | python3 3.12                                     | pip, venv, uv                             |
| CSDL         | —                                                | sqlite3, psql (postgresql-client)         |
| Tiện ích CLI | rg, jq, tmux, make, gcc, curl, wget, htop, unzip | fd, zip, direnv, tree                     |
| AI agent     | Claude Code, Codex                               | Gemini CLI, OpenCode; đăng nhập các agent |
| Orca         | server 1.4.265                                   | Skill `orca-cli`, `orchestration`         |
| Mạng         | 6768 mở trên `tailscale0`                        | Cổng dev server (13000, 3000, 5173, …)    |

**Rủi ro lớn nhất — RAM:** RAM 11 GB còn trống khoảng 1 GB; swap đã dùng 11,7/16 GB (đo lúc 2026-11-20). Một dev server NocoBase cộng một agent sẽ chạy chậm vì phải dùng swap.

## 2. Quyết định

1. **Cài ở mức user khi được** (`~/.local/bin`, `~/.npm-global`, `~/.bun`): agent và Orca nâng cấp được mà không cần root. Chỉ gói hệ thống (apt) mới cài bằng root.
2. **Mở mọi cổng trên `tailscale0`** (`ufw allow in on tailscale0`): xem dev server trực tiếp từ Windows/điện thoại qua `http://100.73.228.33:<port>`. Tailnet chỉ gồm thiết bị của bạn; IP công khai vẫn bị chặn như cũ.
3. **KHÔNG thêm `orca` vào nhóm `docker`.** Quyền docker tương đương root, trong khi VPS đang chạy các container production (Dokploy, Supabase, NocoBase…). Một agent chạy `--dangerously-skip-permissions` có thể xoá chúng. Dự án mới dùng SQLite (NocoBase hỗ trợ), hoặc dùng Postgres được cấp riêng khi cần.
4. **GitHub dùng HTTPS + `gh auth setup-git`:** không cần quản lý SSH key; thu hồi bằng `gh auth logout`.
5. **Giới hạn RAM mỗi terminal 4 GB** (đã đặt `ORCA_TERMINAL_MEMORY_MAX=4G`) để một job chạy quá đà không kéo sập các dịch vụ khác.

## 3. Các bước triển khai

### 3.1. Gói hệ thống (root)

```bash
apt-get install -y fd-find sqlite3 postgresql-client zip tree direnv python3-pip python3-venv
```

### 3.2. Công cụ mức user (`orca`)

```bash
ln -sf /usr/bin/fdfind ~/.local/bin/fd
corepack enable --install-directory ~/.local/bin      # yarn/pnpm theo packageManager của dự án
curl -LsSf https://astral.sh/uv/install.sh | sh       # uv, uvx
curl -fsSL https://bun.sh/install | bash              # bun
npm install -g @google/gemini-cli opencode-ai
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
git config --global pull.rebase false
```

### 3.3. Orca skill cho agent

```bash
orca-ide skills install --skill orca-cli --skill orchestration
```

### 3.4. Mạng

```bash
ufw allow in on tailscale0 comment "tailnet: orca + dev servers"
```

### 3.5. Việc bạn tự làm (cần đăng nhập tương tác)

Làm trong một terminal Orca (terminal này chạy trên VPS):

| Lệnh                                 | Mục đích                  |
| ------------------------------------ | ------------------------- |
| `gh auth login` → GitHub.com → HTTPS | Clone/push repo, tạo PR   |
| `gh auth setup-git`                  | git dùng token của gh     |
| `claude` → `/login`                  | Claude Code (gói Pro/Max) |
| `codex login`                        | Codex (ChatGPT)           |
| `gemini`                             | Gemini CLI (tuỳ chọn)     |

## 4. Kiểm chứng

- Mọi lệnh ở mục 1 báo phiên bản khi chạy dưới `sudo -iu orca`.
- `orca-ide skills list` có `orca-cli`, `orchestration`.
- Từ Windows mở được `http://100.73.228.33:<port>` của một dev server thử; từ IP công khai thì không.

### Kết quả (2026-11-20) — ĐÃ TRIỂN KHAI

Kiểm tra bằng đúng `PATH` của unit systemd:

| Công cụ                            | Phiên bản                                         |
| ---------------------------------- | ------------------------------------------------- |
| git / gh                           | 2.43.0 / 2.97.0                                   |
| node / yarn / pnpm / bun           | 24.18.0 / 1.22.22 / theo dự án (corepack) / 1.4.5 |
| python3 / pip / uv                 | 3.12.3 / 24.0 / 0.13.9                            |
| sqlite3 / psql                     | 3.45.1 / 16.15                                    |
| fd / zip / tree / direnv           | 9.0.0 / 3.0 / 2.1.1 / 2.32.1                      |
| claude / codex / gemini / opencode | 2.1.329 / 0.171.0 / 0.70.0 / 1.19.6               |
| Orca skills                        | `orca-cli`, `orchestration` đã cài                |

- Cổng thử `13999`: qua Tailscale trả 200; qua IP công khai bị chặn (timeout).
- `bun`/`bunx` có symlink trong `~/.local/bin` vì unit systemd dùng `PATH` cố định, không đọc `~/.bashrc`.
- `pnpm`/`yarn` giờ là shim của corepack: dùng đúng phiên bản ghi trong `packageManager` của dự án; ngoài dự án thì tải bản mới nhất ở lần chạy đầu.
- Còn chờ: các bước đăng nhập ở mục 3.5.

## 5. Khuyến nghị tiếp theo (chưa làm)

- **RAM:** nâng VPS lên ≥ 16 GB, hoặc dọn các container không dùng. Đây là nút thắt chính khi chạy agent + dev server.
- **Dự án NocoBase:** tạo trong `/home/orca/orca/projects/`, dùng SQLite. Chạy dev bằng `yarn dev` trong terminal Orca, rồi xem tại `http://100.73.228.33:13000`.
- **Sao lưu:** đẩy code lên GitHub thường xuyên; thư mục `/home/orca` chưa có backup tự động.
