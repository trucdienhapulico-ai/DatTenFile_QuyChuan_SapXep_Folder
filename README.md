# 📋 Quy Chuẩn Đặt Tên File & Sắp Xếp Folder

**Hướng dẫn chi tiết về quy chuẩn đặt tên file, phân loại, và tổ chức cấu trúc thư mục cho tổ chức Enterprise.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-1.0-blue)](https://github.com/trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder)

---

## 🎯 Tại Sao Cần Skill Này?

Một tổ chức có **3 vấn đề thường gặp** khi quản lý file:

1. **File lặp lại** → `BaoCao_final_v2_moi_copy.xlsx` ❌ Không biết file nào là mới nhất
2. **Upload sai nơi** → Upload `.xlsx` vào Project Claude → Trả lỗi ❌
3. **Tên file có dấu** → URL lỗi, search không ra → Khó quản lý ❌

**Giải pháp:** Áp dụng **1 quy chuẩn nhất quán** cho toàn tổ chức = **consistency = scale được**.

---

## ✨ Tính Năng

- ✅ **13 loại file chuẩn** (BaoCao, PhieuChi, SOP, KPI, etc.)
- ✅ **Công thức đặt tên rõ ràng** → `[LoaiFile]_[MoTa]_[PhamVi]_[ThoiGian].[duôi]`
- ✅ **Cấu trúc 7 phòng ban** × Google Drive
- ✅ **Bảng so sánh format** (.md, .xlsx, .docx, .pdf, etc.)
- ✅ **Hướng dẫn upload** → Google Drive vs Project Claude
- ✅ **5 điều tuyệt đối không** (không space, không dấu, không "final", etc.)

---

## 🚀 Cách Sử Dụng

### 1. Tải về Skill File
```bash
git clone https://github.com/trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder.git
cd DatTenFile_QuyChuan_SapXep_Folder
```

### 2. Mở File `SKILL.md`
```bash
# Trên Mac/Linux
open SKILL.md

# Trên Windows
start SKILL.md

# Hoặc dùng editor yêu thích
cat SKILL.md
```

### 3. Áp Dụng Công Thức Đặt Tên
```
[LoaiFile]_[MoTaHgan]_[PhamVi]_[ThoiGian].[duôi]

Ví dụ:
BaoCao_DoiSoat_Shopee_T04_2026.xlsx
└── LoaiFile: BaoCao
    MoTaHgan: DoiSoat
    PhamVi: Shopee
    ThoiGian: T04_2026
    duôi: xlsx
```

### 4. Chọn Nơi Upload
| File Type | Google Drive | Project Claude KB |
|---|---|---|
| `.md` `.txt` `.csv` `.html` | ✅ | ✅ |
| `.xlsx` `.docx` `.pdf` | ✅ | ⚠️ Convert trước |

---

## 📚 Nội Dung Chi Tiết

| Phần | Nội Dung |
|---|---|
| **Phần 1** | 13 loại file chuẩn |
| **Phần 2** | Mô tả hạn gọn (PascalCase) |
| **Phần 3** | Phạm vi (Phòng ban / Nền tảng) |
| **Phần 4** | Thời gian (T04_2026, Q2_2026, v1, v2) |
| **Phần 5** | 13 mã loại file hợp lệ (A, B, C, D, SKL_) |
| **Phần 6** | Cấu trúc 7 phòng ban × Google Drive |
| **Phần 7** | Bảng so sánh 8 format |
| **Phần 8** | Đề xuất format theo loại task |
| **Phần 9** | 5 điều tuyệt đối không |
| **Phần 10** | Kiểm tra nhanh (ĐÚNG vs SAI) |

---

## 📋 Ví Dụ Nhanh

### ✅ ĐÚNG QUY CHUẨN
```
BaoCao_DoiSoat_Shopee_T04_2026.xlsx
PhieuChi_AdsTikTok_05052026.pdf
SOP_DongGoi_Kho_v2.md
KPI_Ecom_T04_2026.xlsx
DanhSach_NhanVien_CSKH_Q2_2026.xlsx
```

### ❌ SAI QUY CHUẨN
```
baocao doanh thu shopee thang 4.xlsx      ← Dấu, space, thứ tự sai
baocao-final-v2-moi-copy.xlsx            ← Dấu, "final", copy lặp
SOP-DongGoi-Kho.docx                     ← Dấu, không version
BaoCao Final Version 2 Shopee.xlsx       ← Space, không quy chuẩn
```

---

## 🎨 McDonald's Model

Tại sao quy chuẩn quan trọng?

> Ở McDonald's, mỗi quầy xếp khoan theo cách nhất quán. Nếu mỗi nhân viên xếp theo cách riêng, khi cần lấy 1 sản phẩm, phải lục cả kho. **Quy chuẩn = consistency = scale được.**

---

## 📁 Cấu Trúc Google Drive (7 Phòng Ban)

```
[Tên Công Ty]/
├─ 00_ChungToanCty/           ← SOP chung, Quy chuẩn, Training
├─ 10_BanDieuHanh/            ← Biên bản họp, BaoCao CEO
├─ 20_KeToan/                 ← DoiSoat, PhieuChi, PhieuThu
├─ 30_Ecom/                   ← Listing, Campaign, Ads
├─ 40_Marketing/              ← Brand, Content, Strategy
├─ 50_CSKH/                   ← Macro, VOS log, Khiếu nại
└─ 60_KhoVan/                 ← SOP đóng gói, ChungTu
```

---

## 🛠️ Các Bước Áp Dụng (Quick Start)

**Bước 1:** Chọn loại file (13 mã) → **Bước 2:** Viết mô tả 2-3 từ → **Bước 3:** Xác định phạm vi → **Bước 4:** Thêm thời gian → **Bước 5:** Chọn duôi → **Bước 6:** Upload đúng nơi

---

## 💡 Mẹo Quan Trọng

| Mẹo | Nội Dung |
|---|---|
| 🔍 **Tìm file nhanh** | Tên rõ ràng → Search trong 5 giây |
| 🔄 **Version control** | Dùng `_v1`, `_v2` thay vì `_final` |
| ⚠️ **Tránh nhầm** | Không dùng "final", "moi_copy", "backup" |
| 📌 **Sort dễ** | Dùng số trước (10/20/30) hoặc ngày |
| 🎯 **Consistency** | Quy chuẩn giúp tổ chức phát triển |

---

## 📊 Bảng So Sánh Format

| Format | Google Drive | Project Claude KB | Ghi Chú |
|---|---|---|---|
| `.md` | ✅ | ✅ Ưu tiên #1 | Dễ version control |
| `.txt` | ✅ | ✅ | Sạch, không định dạng |
| `.csv` | ✅ | ✅ | Tabular data |
| `.html` | ✅ | ✅ | Rich text + UI |
| `.xlsx` | ✅ | ⚠️ Convert trước | Excel |
| `.docx` | ✅ | ⚠️ Convert trước | Word |
| `.pdf` | ✅ | ⚠️ | Khó chỉnh sửa |

---

## ❓ FAQ

**Q: File này đi Google Drive hay Project Claude?**
- Nếu **người dùng** dùng → Google Drive
- Nếu **AI** dùng → Project Claude (convert sang .md trước)

**Q: Tên file tối đa bao nhiêu ký tự?**
- Tối đa **60 ký tự**, tên nên ngắn gọn dễ nhớ

**Q: Được dùng dấu (-) hay không?**
- ❌ KHÔNG dùng dấu (-), dùng (_) thay

**Q: Viết "final" hoặc "v1_v2_v3" được không?**
- ❌ KHÔNG dùng "final", dùng `_v1`, `_v2` thôi

**Q: Tên file có dấu Việt được không?**
- ❌ KHÔNG dùng dấu, URL sẽ lỗi. Dùng PascalCase thay

---

## 🤝 Contribution

Nếu bạn có góp ý hoặc muốn improve skill này:

1. Fork repo
2. Tạo branch: `git checkout -b improvement/your-idea`
3. Commit: `git commit -m 'Add: your improvement'`
4. Push: `git push origin improvement/your-idea`
5. Tạo Pull Request

---

## 📄 License

Dự án này được cấp phép dưới **MIT License**. Xem file [LICENSE](LICENSE) để chi tiết.

---

## 👤 Author

**Trucdienhapulico AI**  
Email: trucdienhapulico@gmail.com  
GitHub: [@trucdienhapulico-ai](https://github.com/trucdienhapulico-ai)

---

## 📞 Support

Nếu có câu hỏi hoặc cần hỗ trợ:
- 📧 Email: trucdienhapulico@gmail.com
- 🐛 Issue: [GitHub Issues](https://github.com/trucdienhapulico-ai/DatTenFile_QuyChuan_SapXep_Folder/issues)

---

## 🎉 Cảm Ơn!

Cảm ơn bạn đã sử dụng skill này. Hy vọng nó giúp tổ chức của bạn quản lý file hiệu quả hơn! 🚀

---

**Last Updated:** 2026-05-10  
**Version:** v1.0  
**Stars:** ⭐ Nếu hữu ích, hãy star repo này! ⭐
