# Hướng dẫn Chuẩn: Khởi tạo NocoBase 3 trên WSL 2, Tích hợp Orca & Đồng bộ GitHub

> **Mục tiêu**: Xây dựng quy trình chuẩn hóa từng bước (Step-by-Step) từ việc khởi tạo dự án NocoBase 3 trong môi trường Linux WSL 2, đưa vào Orca IDE, thiết lập Git/GitHub và vận hành dev server. Tài liệu kèm hình ảnh chụp thực tế từ các tình huống giao diện dễ gây nhầm lẫn.

---

## Giai đoạn 1: Khởi tạo ứng dụng NocoBase 3 trong WSL 2 (Ubuntu)

### 1.1. Chạy lệnh tạo ứng dụng

Mở terminal WSL 2 (Ubuntu), di chuyển vào thư mục code và tạo dự án:

```bash
cd ~/code
pnpm create @nocobase/app nococoach
```

Hệ thống sẽ tải các dependencies ban đầu và hiển thị danh sách các bước tiếp theo:

![NocoBase create app thành công](./images/nocobase-wsl/01_create_app.png)

### 1.2. Cấu hình cơ sở dữ liệu SQLite & khởi động lần đầu

Di chuyển vào thư mục vừa tạo và khởi tạo cấu hình:

```bash
cd nococoach
pnpm nocobase config init --dialect sqlite
pnpm nocobase config check
pnpm dev
```

Sau khi hoàn tất khởi tạo các plugin cốt lõi, terminal sẽ báo `App dev server ready`:

![NocoBase dev server ready](./images/nocobase-wsl/02_dev_server_ready.png)

Mở trình duyệt truy cập: `http://127.0.0.1:13000/main/` để kiểm tra giao diện NocoBase 3:

![Giao diện NocoBase 3 trên trình duyệt](./images/nocobase-wsl/03_nocobase_ui.png)

---

## Giai đoạn 2: Tích hợp dự án vào Orca IDE

### 2.1. ⚠️ Lưu ý bẫy giao diện (Footguns)

Trên giao diện Orca, tại thanh bên trái ở hàng chữ **Projects** có 2 nút icon cạnh nhau rất dễ gây nhầm lẫn:

1. **Icon dấu cộng `+` (ngoài cùng bên phải)**: Là nút **New workspace / Create worktree** (Tạo nhánh/worktree mới cho project đang chọn). Nếu bấm vào đây sẽ hiện bảng _Create worktree_:

   ![Bẫy giao diện: Bấm nhầm nút Create Worktree](./images/nocobase-wsl/04_ui_footgun_worktree.png)

   > [!WARNING]
   > Không dùng bảng này để thêm dự án mới. Đặc biệt không nhập đường dẫn Windows `\\wsl.localhost\...` vào host WSL vì sẽ bị lỗi _"Project path must be an absolute path"_.

2. **Icon thư mục có dấu cộng nhỏ (`FolderPlus`)**: Nằm **ngay bên trái** dấu cộng `+` (ở giữa icon cái chuông và icon `+`). **ĐÂY MỚI LÀ NÚT ĐÚNG ĐỂ THÊM DỰ ÁN**. _(Hoặc dùng phím tắt `Ctrl + O`)_.

---

### 2.2. Các bước mở dự án chuẩn:

**Bước 1:** Bấm vào icon **Thư mục có dấu cộng nhỏ (`FolderPlus`)**.

**Bước 2:** Khi modal **Add a project** hiện ra, Orca sẽ nhận diện máy chủ Ubuntu và hiện khung gợi ý _"Add on the Ubuntu host (recommended)"_. Bấm vào nút màu trắng **`Add on host`**:

![Bấm nút Add on host](./images/nocobase-wsl/05_add_on_host.png)

**Bước 3:** Tại bảng **Open host project**, nhập đường dẫn tuyệt đối Linux:

```text
/home/duongsinh/code/nococoach
```

Sau đó bấm nút **`Add Git Project`** (hoặc _Open as Folder_):

![Nhập đường dẫn Linux và chọn Add Git Project](./images/nocobase-wsl/06_open_host_project.png)

**Kết quả:** Dự án xuất hiện ngay trên danh sách Projects của Orca với biểu tượng chim cánh cụt Linux, kèm cây thư mục mã nguồn đầy đủ ở cột bên phải và Terminal Linux ở giữa:

![Dự án NocoCoach tích hợp hoàn chỉnh trên Orca](./images/nocobase-wsl/07_project_in_orca.png)

---

## Giai đoạn 3: Khởi tạo Git & Đưa lên GitHub

### 3.1. Khởi tạo Git và chuẩn hóa nhánh `main`

Tại cửa sổ terminal của dự án trong Orca, chạy 2 lệnh sau:

```bash
git init
git branch -M main
```

![Chạy git init thành công trong terminal Orca](./images/nocobase-wsl/08_git_init.png)

### 3.2. Đưa lên GitHub bằng GitHub Desktop

1. Mở ứng dụng **GitHub Desktop** trên Windows.
2. Nhấn `Ctrl + O` (Menu `File` -> `Add Local Repository...`).
3. Dán đường dẫn Windows truy cập vào WSL:
   ```text
   \\wsl.localhost\Ubuntu\home\duongsinh\code\nococoach
   ```
4. Bấm **Add repository**.
5. Nhập nội dung commit ở ô Summary (ví dụ: `feat: initial nocobase app`) rồi bấm **Commit to main**.
6. Bấm nút **Publish repository** trên thanh công cụ -> Chọn chế độ Private -> Hoàn tất.

Khi GitHub Desktop hiện thông báo **"No local changes"** và **"Fetch origin · Last fetched 1 minute ago"** nghĩa là toàn bộ mã nguồn đã được bảo vệ an toàn trên GitHub:

![GitHub Desktop đồng bộ thành công](./images/nocobase-wsl/09_github_desktop_synced.png)

---

## Giai đoạn 4: Vận hành & Phát triển Tính năng

### 4.1. Khởi động Dev Server

Tại terminal của dự án trong Orca:

```bash
pnpm dev
```

> [!NOTE]
> **Xử lý xung đột cổng khi server đã chạy trước đó:**
> Nếu gặp thông báo:
> `A development server for this application is already running (pid 36542)...`
> Nghĩa là server đang chạy ở tab terminal khác. Chỉ cần gõ lệnh tắt tiến trình cũ rồi khởi động lại:
>
> ```bash
> pkill -f nocobase
> # hoặc: kill -9 36542
> pnpm dev
> ```

### 4.2. Ra lệnh cho AI Agent phát triển tính năng

Trong workspace của dự án trên Orca:

1. Nhấn **`Ctrl + L`** để mở cửa sổ chat với AI Agent.
2. NocoBase 3 đi kèm file `AGENTS.md` chuẩn, giúp Agent tự động hiểu cấu trúc database, plugin và UI.
3. Người dùng chỉ cần mô tả tính năng bằng ngôn ngữ tự nhiên:
   - _"Tạo bảng quản lý giải đấu cờ vua gồm tên giải, ngày thi đấu, số ván và danh sách kỳ thủ."_
   - _"Thiết lập trang Dashboard hiển thị biểu đồ học phí và tỷ lệ thắng của học viên."_
