# Hướng dẫn Deploy lên GitHub và Vercel

## Bước 1: Chuẩn bị Git và GitHub

### 1.1. Kiểm tra Git đã cài đặt chưa
Mở Terminal/PowerShell và chạy:
```bash
git --version
```

Nếu chưa có, tải Git tại: https://git-scm.com/downloads

### 1.2. Cấu hình Git (nếu chưa làm)
```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email@example.com"
```

## Bước 2: Khởi tạo Git Repository

### 2.1. Di chuyển vào thư mục dự án
```bash
cd "E:\gesture-Christmas_tree-3d_with_photo-main\gesture-Christmas_tree-3d_with_photo-main"
```

### 2.2. Khởi tạo Git repository
```bash
git init
```

### 2.3. Tạo file .gitignore (nếu chưa có)
Tạo file `.gitignore` với nội dung:
```
# OS files
.DS_Store
Thumbs.db
desktop.ini

# Editor files
.vscode/
.idea/
*.swp
*.swo
*~

# Logs
*.log
npm-debug.log*

# Temporary files
*.tmp
*.temp
```

### 2.4. Thêm tất cả files vào Git
```bash
git add .
```

### 2.5. Commit lần đầu
```bash
git commit -m "Initial commit: Christmas tree project with letter"
```

## Bước 3: Tạo Repository trên GitHub

### 3.1. Đăng nhập GitHub
- Truy cập: https://github.com
- Đăng nhập hoặc tạo tài khoản mới

### 3.2. Tạo Repository mới
1. Click nút **"+"** ở góc trên bên phải → chọn **"New repository"**
2. Đặt tên repository (ví dụ: `christmas-tree-letter`)
3. Chọn **Public** hoặc **Private**
4. **KHÔNG** tích vào "Initialize with README"
5. Click **"Create repository"**

### 3.3. Kết nối local repository với GitHub
Sau khi tạo repository, GitHub sẽ hiển thị hướng dẫn. Chạy các lệnh sau (thay `YOUR_USERNAME` và `YOUR_REPO_NAME`):

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

**Ví dụ:**
```bash
git remote add origin https://github.com/nguyen123/christmas-tree-letter.git
git branch -M main
git push -u origin main
```

### 3.4. Nếu gặp lỗi authentication
GitHub yêu cầu Personal Access Token thay vì password:

1. Vào GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Chọn quyền: `repo` (full control)
4. Copy token và dùng nó thay password khi push

## Bước 4: Deploy lên Vercel

### 4.1. Đăng ký/Đăng nhập Vercel
- Truy cập: https://vercel.com
- Đăng nhập bằng GitHub account (dễ nhất)

### 4.2. Import Project từ GitHub
1. Click **"Add New..."** → **"Project"**
2. Chọn repository vừa tạo trên GitHub
3. Click **"Import"**

### 4.3. Cấu hình Project
- **Framework Preset**: Chọn **"Other"** hoặc **"HTML"**
- **Root Directory**: Để trống (hoặc `./` nếu files ở root)
- **Build Command**: Để trống (không cần build cho HTML)
- **Output Directory**: Để trống
- **Install Command**: Để trống

### 4.4. Deploy
1. Click **"Deploy"**
2. Đợi vài phút để Vercel build và deploy
3. Khi xong, bạn sẽ có link như: `https://your-project.vercel.app`

### 4.5. Cấu hình Custom Domain (Tùy chọn)
- Vào Project Settings → Domains
- Thêm domain của bạn nếu có

## Bước 5: Cập nhật Code (Khi có thay đổi)

Mỗi khi sửa code, chạy các lệnh sau:

```bash
# Kiểm tra thay đổi
git status

# Thêm files đã sửa
git add .

# Commit với message mô tả
git commit -m "Mô tả thay đổi của bạn"

# Push lên GitHub
git push
```

Vercel sẽ tự động deploy lại khi có push mới lên GitHub!

## Bước 6: Kiểm tra và Test

### 6.1. Kiểm tra trên Vercel
- Vào Dashboard → Projects → Chọn project
- Xem logs nếu có lỗi
- Test link đã deploy

### 6.2. Test các tính năng
- ✅ Mở phong bì
- ✅ Hiển thị thư với typing animation
- ✅ Hiển thị nút "điều đặc biệt"
- ✅ Màn hình hướng dẫn
- ✅ Chuyển sang trang cây thông

## Lưu ý quan trọng

### ⚠️ CORS và External Resources
- Nếu dùng CDN (như Three.js, MediaPipe), đảm bảo chúng hỗ trợ CORS
- Các URL ảnh từ PostImg cần kiểm tra xem có hoạt động không

### ⚠️ Webcam Permissions
- Trên Vercel, webcam chỉ hoạt động với HTTPS
- Vercel tự động cung cấp HTTPS, không cần cấu hình thêm

### ⚠️ File Size
- Vercel miễn phí có giới hạn file size
- Nếu có ảnh lớn, nên upload lên CDN (như Cloudinary, Imgur)

## Troubleshooting

### Lỗi: "Cannot find module"
- Đảm bảo tất cả dependencies đã được commit
- Kiểm tra đường dẫn import

### Lỗi: "404 Not Found"
- Kiểm tra file `index.html` có ở root không
- Kiểm tra cấu hình Root Directory trên Vercel

### Lỗi: "Build failed"
- Xem logs trên Vercel để biết lỗi cụ thể
- Kiểm tra syntax errors trong code

## Tóm tắt các lệnh Git cơ bản

```bash
# Khởi tạo
git init
git add .
git commit -m "Message"

# Kết nối với GitHub
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin main

# Cập nhật code
git add .
git commit -m "Update"
git push
```

## Link hữu ích

- **GitHub**: https://github.com
- **Vercel**: https://vercel.com
- **Git Documentation**: https://git-scm.com/doc
- **Vercel Documentation**: https://vercel.com/docs

---

**Chúc bạn deploy thành công! 🎉**

