# Kế hoạch Đồng bộ & Cập nhật từ Upstream Repo (stablyai/orca) [19/11/2026]

> **Trạng thái**: ✅ **HOÀN THÀNH**

## 1. Mục tiêu

Đồng bộ toàn bộ cập nhật mới nhất từ repository gốc (`upstream/main` - `stablyai/orca`) vào nhánh `main` ở môi trường local và đẩy lên GitHub cá nhân (`origin/main` - `https://github.com/covuaduongsinh/orca.git`), đồng thời bảo toàn 100% các tính năng, tùy biến và tài liệu riêng của fork:

- Bản dịch và cấu hình tiếng Việt (i18n `vi`).
- Tính năng Speech-to-Text / Dictation tiếng Việt (Web Speech API, Whisper offline, Groq Cloud API qua OpenAI-compatible provider).
- Cấu hình đóng gói Docker / VPS Dokploy (`config/docker/orca-serve-vps`, Dockerfile).
- Hệ thống tài liệu kỹ thuật (`CLAUDE.md`, `TECH.md`, `MEMORY.md`, `SKILLS.md`, `/docs/plans/`).
- Tuân thủ quy định: Tất cả các kế hoạch phát triển / đồng bộ từ nay luôn được lưu trữ tại thư mục `/docs/plans/`.

## 2. Hiện trạng & Quy mô

| Hạng mục                                     | Giá trị                                     |
| -------------------------------------------- | ------------------------------------------- |
| Local `main` (trước đồng bộ)                 | `5dce5e8c68d`                               |
| Upstream `main` (mới nhất)                   | `282844ff620`                               |
| Merge-base                                   | `d8fb85f7bce` (commit sync ngày 05/11/2026) |
| Merge commit                                 | `bfd39cd11eb`                               |
| Local ahead (commit tùy biến riêng của fork) | 44 commits                                  |
| Upstream commits đã đồng bộ                  | 3,501 commits                               |
| Số lượng file xung đột đã xử lý              | 24 files                                    |
| Working tree                                 | Sạch sẽ (clean)                             |

## 3. Phân loại & Chiến lược giải quyết xung đột

### 3.1. Tái cấu trúc thư mục từ Upstream (Location Conflicts)

- `mobile/src/components/pr-sidebar/mermaid-webview-engine.generated.ts`: Xóa file build artifact lỗi thời khỏi tracking git (đã được thay thế bởi `mobile/src/components/mermaid/` và `mobile/scripts/build-mermaid-page-engine.mjs`).
- `src/cli/handlers/orchestration-timeout*.test.ts`: Loại bỏ theo upstream (dọn dẹp low-value tests theo quy chuẩn repo).

### 3.2. File bị xóa / tái cấu trúc ở Upstream (Deleted in upstream, modified in HEAD)

- `src/main/i18n/main-i18n-lazy-locale.test.ts`: Upstream đã xóa để dọn dẹp low-value tests -> Chấp nhận xóa theo upstream.
- `src/renderer/src/components/settings/appearance/AppearancePane.test.tsx`: Upstream đã xóa -> Chấp nhận xóa theo upstream.
- `src/renderer/src/components/settings/voice/VoiceDictationSettingsSection.tsx`: Upstream tái cấu trúc giao diện Voice settings (#40452) với setup card và danh sách model xếp hạng -> Chuyển sang `VoicePane.tsx` và `VoiceSpeechModelSection.tsx` mới.
- `src/renderer/src/store/slices/agent-status/agent-status-launch-config.ts`: Chuyển sang đường dẫn mới `src/renderer/src/store/slices/agent-status/launch-config/agent-status-launch-config.ts`.
- `src/preload/api/speech-api.ts` & `src/preload/api/speech-bridge.ts`: Đã di chuyển vào `src/preload/api/speech/`.
- `src/shared/speech-types.ts`: Đã di chuyển vào `src/shared/speech/speech-types.ts`.
- `src/main/speech/groq-api-key-store.ts` & `model-dir-resolver.ts`: Dọn dẹp các module dead code không còn được tham chiếu.

### 3.3. File xung đột nội dung (Content Conflicts)

- `src/main/speech/*`: Đồng bộ hoàn toàn kiến trúc speech mới của upstream với transcribe.cpp, GGUF models (`whisper-large-v3-turbo`, `whisper-tiny`, `sense-voice`, `parakeet-tdt`), đồng thời hỗ trợ kết nối mọi OpenAI-compatible provider (Groq Whisper, Ollama, vLLM).
- `src/renderer/src/i18n/locales/*.json` (`en.json`, `es.json`, `ja.json`, `ko.json`, `zh.json`): Giữ lại bản dịch "Permission Needed" và "A coding agent pauses to ask for approval on a tool call." đồng thời tích hợp đầy đủ các key mới của upstream. Đảm bảo 100% cú pháp JSON hợp lệ.
- `src/renderer/src/components/settings/notifications/notifications-search.ts`: Giữ lại entry tìm kiếm "Permission Needed" của fork và chuẩn hóa "Suppress while focused" theo upstream.
- `src/renderer/src/web/web-preload-api.ts`: Cập nhật cấu trúc import module phân tầng mới theo upstream.

## 4. Kết quả Xác minh

1. `git merge-base --is-ancestor upstream/main HEAD` -> `True` (toàn bộ 3,501 commit upstream đã nằm trong lịch sử `main`).
2. `git status` -> `working tree clean`.
3. Kiểm tra tính toàn vẹn: Các tài liệu kỹ thuật (`CLAUDE.md`, `TECH.md`, `MEMORY.md`, `SKILLS.md`), file i18n tiếng Việt (`src/renderer/src/i18n/locales/vi.json`) và Dockerfile cấu hình VPS Dokploy đều được bảo toàn trọn vẹn.
4. Đẩy thành công lên `origin/main` (`https://github.com/covuaduongsinh/orca.git`).

## 5. Ghi chú & Quy tắc

- Tất cả các kế hoạch phát triển / đồng bộ trong tương lai **luôn luôn** được đặt tại thư mục `/docs/plans/`.
