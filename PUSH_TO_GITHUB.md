# 🚀 Hướng Dẫn Push Lên GitHub

Hướng dẫn chi tiết cách push skill file này lên GitHub repository của bạn.

---

## 📋 Các Bước Push Lên GitHub

### Bước 1: Mở Terminal / PowerShell
```bash
# Trên Windows, mở PowerShell hoặc Git Bash
# Trên Mac/Linux, mở Terminal
```

### Bước 2: Chuyển Đến Thư Mục Chứa File
```bash
# Thay đường dẫn sau phù hợp với máy bạn
cd "C:\Users\vitmo.WINDOWS11PRO\OneDrive - hapucomplex\Claude\00_Skill\01-DatTenFile_SapXep"
```

### Bước 3: Khởi Tạo Git Repository (Nếu Chưa Có)
```bash
git init
git config user.name "Tên của bạn"
git config user.email "trucdienhapulico@gmail.com"
```

### Bước 4: Thêm Remote Repository
```bash
git remote add origin https://github.com/trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder.git
```

### Bước 5: Stage Tất Cả File
```bash
git add .
```

### Bước 6: Commit File
```bash
git commit -m "Initial commit: Add file naming standard & folder organization skill"
```

### Bước 7: Push Lên GitHub
```bash
# Nếu lần đầu push, dùng flag --set-upstream
git branch -M main
git push -u origin main

# Hoặc nếu repository đã có branch main
git push origin main
```

---

## 🔑 Nếu Gặp Lỗi Authentication

### Cách 1: Dùng Personal Access Token (PAT)
```bash
# GitHub sẽ hỏi username + password
# Nhập: 
# - Username: trucdienhapulico
# - Password: [Paste Personal Access Token từ GitHub]
git push origin main
```

**Cách tạo PAT trên GitHub:**
1. Đăng nhập GitHub → Settings → Developer settings → Personal access tokens
2. Click "Generate new token"
3. Chọn scopes: `repo`, `workflow`, `admin:repo_hook`
4. Copy token → Paste vào khi Terminal hỏi password

### Cách 2: Dùng SSH Key (Khuyến nghị)
```bash
# Nếu chưa có SSH key, tạo mới
ssh-keygen -t ed25519 -C "trucdienhapulico@gmail.com"
# Nhấn Enter 3 lần để chấp nhận default

# Copy SSH key công khai
cat ~/.ssh/id_ed25519.pub
# (Trên Windows PowerShell: Get-Content ~/.ssh/id_ed25519.pub)

# Thêm SSH key vào GitHub:
# Settings → SSH and GPG keys → New SSH key
# Paste nội dung và save

# Thay đổi remote URL từ HTTPS sang SSH
git remote set-url origin git@github.com:trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder.git

# Push lên
git push origin main
```

---

## 📊 Cấu Trúc File Sẽ Push

```
DatTenFile_QuyChuan_SapXep_Folder/
├── SKILL.md                    ← Nội dung skill chính
├── README.md                   ← Hướng dẫn sử dụng cho GitHub
├── LICENSE                     ← MIT License
├── PUSH_TO_GITHUB.md          ← File này (hướng dẫn push)
├── .gitignore                 ← (Tùy chọn)
└── images/                    ← (Tùy chọn) Ảnh demo
    └── example.png
```

---

## ✅ Kiểm Tra Sau Khi Push

1. Vào GitHub: https://github.com/trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder
2. Xác nhận các file đã xuất hiện:
   - ✅ SKILL.md
   - ✅ README.md
   - ✅ LICENSE
   - ✅ PUSH_TO_GITHUB.md

---

## 🔄 Cập Nhật Sau Này

Nếu muốn cập nhật skill file lần tới:

```bash
# 1. Sửa file (vd: SKILL.md)
# 2. Stage file đã sửa
git add SKILL.md

# 3. Commit với message rõ ràng
git commit -m "Update: Add new sections & examples"

# 4. Push lên
git push origin main
```

---

## 📝 Commit Message Best Practices

```bash
# ✅ TỐT
git commit -m "Add: 13 file types standard & naming convention"
git commit -m "Fix: Update folder structure for 7 departments"
git commit -m "Docs: Improve README with examples"

# ❌ TỚI
git commit -m "update"
git commit -m "fixed stuff"
git commit -m "asdfgh"
```

---

## 🎉 Hoàn Tất!

Sau khi push thành công:
- ✅ Skill file của bạn đã trên GitHub
- ✅ AI khác có thể clone & sử dụng
- ✅ Có thể chia sẻ link GitHub: `https://github.com/trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder`

---

## 📞 Nếu Gặp Vấn Đề

| Lỗi | Giải Pháp |
|---|---|
| **"fatal: bad config"** | Xoá thư mục `.git` và git init lại |
| **"Permission denied (publickey)"** | Kiểm tra SSH key hoặc dùng PAT |
| **"Could not resolve host github.com"** | Kiểm tra kết nối internet |
| **"Already exists"** | Repository đã tồn tại, dùng `git pull` trước |

---

**Last Updated:** 2026-05-10
