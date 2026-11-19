# Hướng dẫn quy trình khởi tạo dự án NocoBase 3 trên WSL & tích hợp Orca

Tài liệu đúc kết toàn bộ quy trình chuẩn hóa từ trải nghiệm thực tế khi khởi tạo và thiết lập dự án NocoBase 3 trên môi trường WSL 2 (Ubuntu) tích hợp với Orca và GitHub.

---

## I. Khởi tạo dự án trong WSL 2 (Ubuntu)

Chạy trong Terminal Linux:

```bash
cd ~/code

# 1. Tạo app NocoBase mới
pnpm create @nocobase/app <project-name>

# 2. Di chuyển vào thư mục dự án
cd <project-name>

# 3. Khởi tạo cấu hình SQLite ban đầu
pnpm nocobase config init --dialect sqlite
pnpm nocobase config check

# 4. Khởi tạo Git repository và chuyển tên nhánh thành main
git init
git branch -M main
```

---

## II. Thêm dự án vào Orca (Quy trình chuẩn & Các bẫy cần tránh)

### 1. Bẫy giao diện (Footguns)

- **Không bấm nút `+` đơn thuần** ở hàng `Projects` trên thanh sidebar (đây là nút _Create workspace / worktree_, sẽ mở modal tạo worktree cho dự án hiện tại).
- **Không nhập đường dẫn Windows UNC** (`\\wsl.localhost\...`) khi chọn host là `Ubuntu (WSL)`. Môi trường Linux chỉ nhận đường dẫn tuyệt đối dạng POSIX: `/home/duongsinh/code/<project-name>`.

### 2. Các bước thực hiện chuẩn:

1. Tại thanh bên trái ở hàng **Projects**, bấm vào icon **Thư mục có dấu cộng nhỏ (`FolderPlus`)** nằm giữa icon chuông thông báo và icon `+`. (Hoặc nhấn phím tắt `Ctrl + O`).
2. Khi modal **"Add a project"** hiện ra:
   - Nhấp vào nút **`Add on host`** (nút trắng nổi bật trong khung khuyến nghị _Add on the Ubuntu host_).
3. Tại ô **Host path**, kiểm tra hoặc điền đúng đường dẫn Linux:
   ```text
   /home/duongsinh/code/<project-name>
   ```
4. Bấm **`Add Git Project`**.

Dự án sẽ xuất hiện ngay lập tức trong danh sách Projects của Orca với biểu tượng Linux.

---

## III. Đưa dự án lên GitHub

### Cách 1: Sử dụng GitHub Desktop trên Windows

1. Mở GitHub Desktop -> Nhấn `Ctrl + O` (Menu `File` -> `Add Local Repository...`).
2. Dán đường dẫn truy cập từ Windows vào WSL:
   ```text
   \\wsl.localhost\Ubuntu\home\duongsinh\code\<project-name>
   ```
3. Bấm **Add repository**.
4. Ở góc dưới bên trái, nhập Summary: `feat: initial nocobase app` -> Bấm **Commit to main**.
5. Bấm nút **Publish repository** trên thanh công cụ -> Chọn Private -> Xác nhận đẩy lên GitHub.

### Cách 2: Sử dụng GitHub CLI (`gh`) trong terminal WSL

```bash
gh repo create <project-name> --private --source=. --remote=origin --push
```

---

## IV. Vận hành & Quản lý Dev Server

```bash
# Khởi động máy chủ dev
pnpm dev
```

- Truy cập trình duyệt: `http://127.0.0.1:13000/main/`

### Xử lý lỗi thường gặp:

- **Lỗi `A development server for this application is already running`**:
  Nghĩa là server NocoBase đang chạy ngầm hoặc chạy ở một tab terminal khác.
  - Tắt server cũ:
    ```bash
    pkill -f nocobase
    # hoặc kill theo mã PID:
    kill -9 <PID>
    ```
  - Chạy lại: `pnpm dev`.
