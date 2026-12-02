# Triển khai Orca trên VPS qua Tailscale (2026-11-20)

## 1. Bối cảnh

- Bản Docker/Dokploy cũ (`config/docker/orca-serve-vps/Dockerfile`, domain `orca.dsc.edu.vn`) không còn chạy: không còn container, service hay volume nào; domain trả 404.
- VPS `217.15.160.118` (Ubuntu 24.04, 6 core, 11 GB RAM) đang tải cao (load ~70), nên không build fork trên VPS.
- Mục tiêu: chạy được **đủ tính năng** (browser pane, web client, mobile, dictation), không phơi cổng ra internet.

## 2. Kiến trúc đã chọn

| Hạng mục    | Lựa chọn                                                                   |
| ----------- | -------------------------------------------------------------------------- |
| Runtime     | Gói `.deb` chính chủ `orca-ide_1.4.265_amd64.deb` (đã đối chiếu sha256)    |
| Chế độ chạy | `orca-ide serve` headless, `ORCA_SERVE_RUNTIME=electron` (Xvfb tự quản)    |
| Quản lý     | systemd **user** service `orca-serve` của user `orca`, linger bật          |
| Mạng        | Tailscale, máy `orca-vps` = `100.73.228.33`, cổng `6768`                   |
| Bảo vệ      | `--refuse-public` + UFW: 6768 chỉ cho phép trên `tailscale0`, chặn còn lại |
| Agent CLI   | Claude Code, Codex cài cho user `orca` (npm prefix `~/.npm-global`)        |

Giao diện tiếng Việt và STT của fork nằm ở client Windows, nên server dùng bản upstream là đủ.

## 3. Các file trên VPS

- `/home/orca/.config/systemd/user/orca-serve.service` — sinh bởi `orca-ide serve service install --port 6768 --pairing-address 100.73.228.33 --refuse-public`.
- `/home/orca/.config/systemd/user/orca-serve.service.d/override.conf` — `ORCA_SERVE_RUNTIME=electron`, `ORCA_TERMINAL_MEMORY_MAX=4G`.
- Dữ liệu Orca: `/home/orca/.config/orca`.

## 4. Vận hành

```bash
# Trên VPS, chạy dưới user orca
sudo -iu orca
export XDG_RUNTIME_DIR=/run/user/$(id -u)
systemctl --user status orca-serve
systemctl --user restart orca-serve
journalctl --user -u orca-serve -n 100

# Tạo link ghép cặp mới (không cần restart)
orca-ide pair --address 100.73.228.33          # cho Orca desktop
orca-ide pair --mobile --address 100.73.228.33 # QR cho Orca Mobile

# Đăng nhập agent (tương tác, làm một lần)
claude      # rồi /login
codex login
```

Nâng cấp: tải `.deb` mới từ Releases, kiểm sha256, `apt install ./orca-ide_<ver>_amd64.deb`, rồi `systemctl --user restart orca-serve`. Client (fork Windows) nên đồng bộ upstream gần cùng thời điểm để giao thức khớp.

## 5. Ghi chú kỹ thuật

- **Không dùng `--bind <ip>`**: khi bind ghim vào IP cụ thể, `orca-ide pair` báo `network_exposure_failed` vì `ensureNetworkExposure()` (`src/main/runtime/rpc/server/runtime-rpc-network-exposure.ts`) từ chối mở rộng ra mọi interface. Thay vào đó, bind mặc định + `--refuse-public` + UFW.
- Docker trên VPS không ảnh hưởng luật INPUT cho tiến trình host, nên UFW chặn được cổng 6768.
