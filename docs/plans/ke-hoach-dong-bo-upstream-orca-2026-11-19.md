# Kế hoạch Đồng bộ & Cập nhật từ Upstream Repo (stablyai/orca) [19/11/2026]

> **Trạng thái**: 🟡 **ĐANG TRIỂN KHAI**

## 1. Mục tiêu

Đồng bộ toàn bộ cập nhật mới nhất từ repository gốc (`upstream/main` - `stablyai/orca`) vào nhánh `main` ở môi trường local và đẩy lên GitHub cá nhân (`origin/main` - `https://github.com/covuaduongsinh/orca.git`), đồng thời bảo toàn 100% các tính năng, tùy biến và tài liệu riêng của fork:
- Bản dịch và cấu hình tiếng Việt (i18n `vi`).
- Tính năng Speech-to-Text / Dictation tiếng Việt (Web Speech API, Whisper offline, Groq Cloud API).
- Cấu hình đóng gói Docker / VPS Dokploy (`config/docker/orca-serve-vps`, Dockerfile).
- Hệ thống tài liệu kỹ thuật (`CLAUDE.md`, `TECH.md`, `MEMORY.md`, `SKILLS.md`, `/docs/plans/`).
- Tuân thủ quy định: Tất cả các kế hoạch phát triển / đồng bộ từ nay luôn được lưu trữ tại thư mục `/docs/plans/`.

## 2. Hiện trạng & Quy mô

| Hạng mục | Giá trị |
|---|---|
| Local `main` (trước đồng bộ) | `5dce5e8c68d` |
| Upstream `main` (mới nhất) | `282844ff620` |
| Merge-base | `d8fb85f7bce` (commit sync ngày 05/11/2026) |
| Local ahead (commit tùy biến riêng của fork) | 44 commits |
| Upstream commits cần đồng bộ | 3,501 commits |
| Số lượng file xung đột cần xử lý | 24 files |

## 3. Phân loại & Chiến lược giải quyết xung đột

### 3.1. Tái cấu trúc thư mục từ Upstream (Location Conflicts)
- `mobile/src/components/pr-sidebar/mermaid-webview-engine.generated.ts` -> chuyển sang đường dẫn mới `mobile/src/source-control/review/pull-request/comments/mermaid-webview-engine.generated.ts`.
- `src/cli/handlers/orchestration-timeout*.test.ts` -> chuyển sang `src/cli/workspaces/orchestration-timeout*.test.ts`.

### 3.2. File bị xóa / tái cấu trúc ở Upstream (Deleted in upstream, modified in HEAD)
- `src/main/i18n/main-i18n-lazy-locale.test.ts`: Upstream đã xóa để dọn dẹp low-value tests -> Chấp nhận xóa theo upstream.
- `src/renderer/src/components/settings/appearance/AppearancePane.test.tsx`: Upstream đã xóa -> Chấp nhận xóa theo upstream.
- `src/renderer/src/components/settings/voice/VoiceDictationSettingsSection.tsx`: Upstream tái cấu trúc giao diện Voice settings (#40452) -> Tích hợp các lựa chọn tiếng Việt vào `VoicePane.tsx` / `VoiceSpeechModelSection.tsx` mới và xóa file cũ.
- `src/renderer/src/store/slices/agent-status/agent-status-launch-config.ts`: Chuyển sang `src/renderer/src/store/slices/agent-status/launch-config/agent-status-launch-config.ts`.
- `src/preload/api/speech-api.ts` & `src/preload/api/speech-bridge.ts`: Đã di chuyển vào `src/preload/api/speech/`.
- `src/shared/speech-types.ts`: Đã di chuyển vào `src/shared/speech/speech-types.ts`.

### 3.3. File xung đột nội dung (Content Conflicts)
- `src/main/speech/*`: Giữ lại tích hợp Whisper base, Web Speech API và Groq transcription client cho tiếng Việt bên cạnh các tính năng dictation mới của upstream.
- `src/renderer/src/i18n/locales/*.json`: Giữ lại cấu trúc JSON hợp lệ, bảo toàn key i18n tiếng Việt và cập nhật các chuỗi mới từ upstream.
- `src/renderer/src/components/settings/notifications/notifications-search.ts`: Kết hợp logic tìm kiếm notification mới của upstream và fork.
- `src/renderer/src/web/web-preload-api.ts`: Cập nhật theo kiến trúc web preload api mới của upstream.

## 4. Các bước triển khai

1. **Chuẩn bị & Nhánh thử nghiệm**: Tạo nhánh `test/sync-upstream-2026-11-19` và chạy merge thử nghiệm từ `upstream/main`.
2. **Giải quyết triệt để từng xung đột**: Xử lý 24 file xung đột theo chiến lược đã định hình.
3. **Kiểm tra tính toàn vẹn (Verification)**:
   - Chạy `pnpm tc` (Typecheck toàn bộ codebase).
   - Kiểm tra các file cấu hình và tài liệu fork (`TECH.md`, `vi.json`, Dockerfile).
4. **Hoàn tất Merge vào `main`**:
   - Commit merge với thông điệp chuẩn xác.
   - Fast-forward hoặc merge vào `main`.
5. **Đồng bộ lên GitHub**:
   - Đẩy nhánh `main` lên remote `origin/main` (`https://github.com/covuaduongsinh/orca.git`).
6. **Cập nhật trạng thái**: Đánh dấu hoàn thành kế hoạch trong `/docs/plans/`.
