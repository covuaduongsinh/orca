# Kế hoạch Đồng bộ & Cập nhật từ Upstream Repo (stablyai/orca) [02/12/2026]

> **Trạng thái**: ✅ **HOÀN THÀNH**

## 1. Mục tiêu

Đồng bộ toàn bộ cập nhật mới nhất từ repository gốc (`upstream/main` - `stablyai/orca`) vào nhánh `main` ở môi trường local và đẩy lên GitHub cá nhân (`origin/main` - `https://github.com/covuaduongsinh/orca.git`), đồng thời bảo toàn 100% các tính năng, tùy biến và tài liệu riêng của fork:

- Bản dịch và cấu hình tiếng Việt (i18n `vi`, file `src/renderer/src/i18n/locales/vi.json` và các đăng ký locale).
- Cấu hình đóng gói Docker / VPS (`config/docker/orca-serve-vps`, Dockerfile).
- Hệ thống tài liệu kỹ thuật và kế hoạch (`CLAUDE.md`, `TECH.md`, `MEMORY.md`, `SKILLS.md`, `/docs/plans/`).
- Tuân thủ quy định: Tất cả các kế hoạch phát triển / đồng bộ từ nay luôn được lưu trữ tại thư mục `/docs/plans/`.

## 2. Hiện trạng & Quy mô

| Hạng mục                                     | Giá trị                                     |
| -------------------------------------------- | ------------------------------------------- |
| Local `main` (trước đồng bộ)                 | `afb5f4b197b`                               |
| Origin `main` (GitHub cá nhân trước đồng bộ) | `9ed4c06a350`                               |
| Upstream `main` (mới nhất)                   | `85129d9c52f`                               |
| Merge-base                                   | `282844ff620` (commit sync ngày 19/11/2026) |
| Merge commit                                 | `374f1b5ec31`                               |
| Local ahead (commit tùy biến riêng của fork) | 50 commits                                  |
| Upstream commits đã đồng bộ                  | 4,797 commits                               |
| Số lượng file xung đột trực tiếp đã xử lý    | 2 files (`es.json`, `ko.json`)              |

## 3. Phân loại & Xử lý Xung đột / Pre-commit Checks

### 3.1. Xung đột nội dung trực tiếp (Content Conflicts)

- `src/renderer/src/i18n/locales/es.json` & `src/renderer/src/i18n/locales/ko.json`: Xung đột tại nhóm key thông báo quyền (`3f2a6c9d1e`, `7b4e1f08a3` của fork và `e1b1724793` mới của upstream). Đã giữ lại cả hai nhóm key tương tự `en.json` và xác thực cú pháp JSON hợp lệ cho toàn bộ 15 file cấu hình i18n.

### 3.2. Xử lý sau Auto-merge (phát hiện bởi `lint-staged` / `oxlint`)

- `src/renderer/src/web/web-preload-api.ts`: Auto-merge làm trùng key `speech: createWebSpeechApi()` (dòng 95 và dòng 192) → Đã loại bỏ dòng trùng lặp.
- `src/renderer/src/components/settings/notifications/notifications-search.ts`: Auto-merge giữ lại mục tìm kiếm `Permission Needed` cũ của fork bên cạnh mục `Agent needs input` mới của upstream, khiến file vượt giới hạn `max-lines` (307/300 dòng) → Đã loại bỏ mục cũ bị thay thế để khớp cấu trúc upstream và đạt giới hạn dòng.
- Cập nhật `node_modules` (`oxlint` lên `1.94.0` theo `pnpm-lock.yaml` mới của upstream) để vượt qua toàn bộ kiểm tra `lint-staged` khi tạo merge commit (không bỏ qua hook).

## 4. Kết quả Xác minh

1. `git merge-base --is-ancestor upstream/main HEAD` → `exit 0` (toàn bộ 4,797 commit từ `upstream/main` đã nằm trong lịch sử `main`).
2. Toàn bộ 15 file JSON i18n (`src/renderer/src/i18n/locales/*.json`, `en-runtime-required.json`, `config/localization-coverage-allowlist.json`) đều hợp lệ cú pháp.
3. Toàn bộ kiểm tra `lint-staged` (`oxlint` / `oxfmt`) vượt qua 100% tại merge commit `374f1b5ec31`.
4. Xác nhận còn nguyên vẹn các tài nguyên riêng của fork:
   - `src/renderer/src/i18n/locales/vi.json`
   - `config/docker/orca-serve-vps/Dockerfile`
   - `CLAUDE.md`, `TECH.md`, `MEMORY.md`, `SKILLS.md`
   - Toàn bộ kế hoạch trong `docs/plans/` (bao gồm 2 kế hoạch ngày 20/11/2026 đã commit tại `afb5f4b197b`).
5. Đẩy thành công nhánh `main` lên GitHub cá nhân (`origin/main` - `https://github.com/covuaduongsinh/orca.git`).

## 5. Ghi chú & Quy tắc

- Tất cả các kế hoạch phát triển / đồng bộ trong tương lai **luôn luôn** được đặt tại thư mục `/docs/plans/`.
