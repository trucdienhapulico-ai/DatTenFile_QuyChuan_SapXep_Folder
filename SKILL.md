---
name: Quy Chuẩn Đặt Tên File & Sắp Xếp Folder
description: Hướng dẫn chi tiết về quy chuẩn đặt tên file, phân loại, và tổ chức cấu trúc thư mục theo tiêu chuẩn Enterprise
---

# 📋 Quy Chuẩn Đặt Tên File & Sắp Xếp Folder

> **Mục đích:** Giúp tổ chức quản lý file & folder một cách nhất quán, dễ tìm kiếm, và hạn chế lỗi trong tương tác với các hệ thống (Project Claude, Google Drive, etc.)

---

## 🎯 Tại Sao Cần Quy Chuẩn?

### 3 Vấn Đề Thường Gặp
1. **File lặp lại** - `BaoCao_final_v2_moi_copy.xlsx` ❌ Người dùng không biết file nào là mới nhất.
2. **Upload sai nơi** - Upload `.xlsx` vào Project Claude → Claude không đọc được, trả lỗi.
3. **Tên file có dấu Việt** - URL lỗi, search không ra → Khó quản lý.

### Giải Pháp: McDonald's Model
- **Nhất quán:** Mọi nhân viên xếp khoang của bạn theo cách riêng — nhưng ở McDonald's, mỗi quầy phải xếp khoan tương ứng (người xếp theo màu, người theo size, người vứt búa) → **khi cần lấy 1 sản phẩm, phải lục cả kho.**
- File trong DN cũng vậy — **quy chuẩn = consistency = scale được.**

---

## 🔄 Quy Trình Quyết Định

### Bước 1: AI Là Người Dùng Chính?
```
Tạo có 1 file mới
    ↓
    ❓ AI là người dùng chính?
       ├─ Người → AI dùng: GOOGLE DRIVE (vận hành hàng ngày)
       └─ Chủ AI cần doc: PROJECT CLAUDE (Knowledge Base cho AI)
```

### Bước 2: Loại File Là Gì?
- ✅ **Upload thẳng:**  `.md` `.txt` `.csv` `.html` 
- ⚠️ **Convert trước:** `.xlsx` `.docx` `.pdf` (chuyển sang `.md` trước khi upload)
- ❌ **Không bộ:** `.binary` hoặc file nhị phân khác

---

## 📝 CÔNG THỨC ĐẶT TÊN FILE

### Format Chuẩn:
```
[LoaiFile]_[MoTaHgan]_[PhamVi]_[ThoiGian].[duôi]
```

**Ví dụ:**
```
BaoCao_DoiSoat_Shopee_T04_2026.xlsx
│       │         │       │       └─ Duôi (extension)
│       │         │       └─ Thời gian
│       │         └─ Phạm vi (nơi dùng)
│       └─ Mô tả hạn gọn
└─ Loại file
```

---

## 🏷️ Phần 1: LOẠI FILE (13 Mã)

Luôn chọn **1 trong 13 mã sau** làm đầu tên file:

| Mã | Dùng Cho | Ví Dụ |
|---|---|---|
| `BaoCao` | Báo cáo định kỳ | BaoCao_DoiSoat_Shopee_T04_2026.xlsx |
| `PhieuChi` | Phiếu chi tiền | PhieuChi_AdsTikTok_05052026.pdf |
| `PhieuThu` | Phiếu thu tiền | PhieuThu_NCCB_28042026.pdf |
| `HopDong` | Hợp đồng | HopDong_NCCB_2026.docx |
| `DoiSoat` | Đối soát sản TMĐT | DoiSoat_Shopee_T04_2026.xlsx |
| `BienBan` | Biên bản họp | BienBan_HopDieuHanh_05052026.docx |
| `DanhSach` | Danh sách | DanhSach_NhanVien_Q2_2026.xlsx |
| `Template` | Mẫu dùng lại | Template_BaoCaoTuan_v1.xlsx |
| `SOP` | Quy trình chuẩn | SOP_DongGoi_Kho_v2.md |
| `ChungTu` | Chứng từ kêm | ChungTu_NhapHang_NCC01_28042026.pdf |
| `KPI` | Bảng KPI | KPI_Ecom_T04_2026.xlsx |
| `Training` | Tài liệu đào tạo | Training_QuyChuanFile_v1.html |
| `Khac` | Loại không thuộc 12 mã trên | Khac_GhiChu_HopNCC_05052026.md |

---

## 🎨 Phần 2: MÔ TẢ HẠN GỌN (MoTaHgan)

- **Là gì?** Nội dung file gọn gọn (2-3 từ)
- **Quy tắc:** Không dấu, không space, PascalCase
- **Ví dụ:**
  - ✅ `BaoCao_DoiSoat_Shopee...` (rõ = Đối Soát)
  - ❌ `BaoCao_Bao Cao Do` (dấu + space)
  - ❌ `a1_pdca_kaizen_framework` (lowercase)

---

## 🌍 Phần 3: PHẠM VI (PhamVi)

Chỉ ra file được dùng ở đâu:

| Phạm Vi | Ý Nghĩa | Ví Dụ |
|---|---|---|
| `Shopee` | Nền tảng / Kênh bán | BaoCao_DoiSoat_**Shopee**_T04 |
| `Lazada` | | BaoCao_DoiSoat_**Lazada**_T04 |
| `TikTok` | | PhieuChi_AdsTikTok_05052026 |
| `CSKH` | Phòng ban | DanhSach_NhanVien_**CSKH**_Q2 |
| `Kho` | | SOP_**Kho**_v2 |
| Tên công ty | | HopDong_**DongGoi**_Kho_2026 |

---

## ⏰ Phần 4: THỜI GIAN (ThoiGian)

Định dạng chuẩn — **5 điều tuyệt đối không:**

| Định Dạng | ✅ ĐÚNG | ❌ SAI | Lý Do |
|---|---|---|---|
| **Tháng** | `T04_2026` | `Thang4` | Dễ sort, dễ tìm |
| **Quý** | `Q2_2026` | `Quy2` | Rõ ràng |
| **Năm đầy đủ** | `2026` | `26` | Tránh nhầm lẫn |
| **Ngày** | `05052026` | `5/5/2026` hoặc `5-5` | Không dấu, không space |
| **Bản** | `_v1`, `_v2`, `_v3` | `_v1_v2`, `_V1`, `v.1` | Lowercase, không space |

### 5 Điều Tuyệt Đối Không:
1. ❌ **Không đầu TV** trong tên file → Không viết: `[Loài File]_[Mô tả]`
2. ❌ **Không dấu space** dùng _ thay → Dùng `_` không phải ` `
3. ❌ **Không dấu -** dùng _ → Dùng `_` không phải `-`
4. ❌ **Không "final"** hoặc `_v1_v2_v3` → Dùng `_v1`, `_v2` thôi
5. ❌ **Không >60 ký tự** tên ngắn gọn → Tên nên ngắn dễ nhớ

---

## 🗂️ CÔNG THỨC SỐ (13 Mã Loại File Hợp Lệ)

### Kiểu: `[Nhóm][Số][Mô tả][Duôi]`

| Nhóm | Khi Nào Dùng | Ví Dụ | Ghi Chú |
|---|---|---|---|
| **A** | Framework từ duy nên tăng | `A1_PDCA_Kaizen_Framework.md` | Hệ thống lý thuyết |
| **B** | Tổ chức + Blueprint | `B1_Master_JD_KPI_50_Nhan_Su.md` | Quy trình + cấu trúc |
| **C** | Chuyên sâu theo chủ đề | `C1_GMV_Max_TikTokShop.md` | Mục tiêu cụ thể |
| **D** | Data + số liệu thật | `D1_PnL_San_TMDT_Framework.md` | P&L, số liệu |
| **SKL_** | Skill files (kỹ năng) | `SKL_PromptCreator_v7_3.md` | File hướng dẫn |

---

## 📁 7 PHÒNG BAN × GOOGLE DRIVE

### Cấu Trúc Thư Mục (Folder Drive)

```
[Tên DN]/
├─ 00_ChungToanCty/          ← SOP chung, Quy chuẩn, Memo, Training
│  └─ _KB/                   ← KB nội bộ cho Claude qua MCP
├─ 10_BanDieuHanh/           ← Biên bản họp, BaoCao tuần CEO
│  ├─ BaoCao/T04_2026/
│  └─ KPI cấp công ty
├─ 20_KeToan/                ← DoiSoat, PhieuChi, PhieuThu
│  ├─ BaoCao/T04_2026/
│  ├─ DoiSoat/T04_2026/
│  └─ _Template/
├─ 30_Ecom/                  ← Listing, Campaign, Ads
│  ├─ Shopee/
│  ├─ Lazada/
│  └─ TikTok/
├─ 40_Marketing/             ← Brand, Content, Strategy
├─ 50_CSKH/                  ← Macro, VOS log, Khiếu nại - KH VIP
└─ 60_KhoVan/                ← SOP đóng gói, Tên kho
   └─ Cycle count, ChungTu
```

### Nguyên Tắc Cốt Lõi:
✅ **Đặt số 10/20/30...** để chứa chọn phòng mới  
✅ **Folder con bao chứa bao gồm:** hợp đồng, báo cáo tuần, phòng mới  
✅ **NV căn tìm là:** NV cần cẩn ghi → folder phòng mong → tên theo quy chuẩn  
✅ **_KB:** Folder phòng mựng ứng — lấy hết từ là theo thể giới đưa vào

---

## 📊 FORMAT NÀO DÙNG Ở ĐẦU?

### Bảng So Sánh 8 Format

| Format | Dùng Cho | Project KB | Google Drive | Ghi Chú |
|---|---|---|---|---|
| `.md` | Markdown - text thuần | ✅ Ưu tiên #1 | ✅ Tốt | Dễ version control |
| `.txt` | Text thuần | ✅ Tốt | ✅ Tốt | Sạch những thiếu định dạng |
| `.csv` | Data sàng bảng | ✅ Tốt | ✅ Tốt | Tabular dữ liệu |
| `.html` | Trang web có UI | ✅ Tốt | ✅ Tốt | Rich text + interactivity |
| `.xlsx` | Excel | ⚠️ Hạn chế | ✅ Tốt | Phải convert sang `.md` |
| `.docx` | Word | ⚠️ Hạn chế | ✅ Tốt | Phải convert sang `.md` |
| `.pdf` | PDF | ⚠️ Cảnh báo | ✅ OK | Khó chỉnh sửa |
| `.json` `.yaml` | Cấu hình | ✅ (mô tả) | ⚠️ Khó dùng | Lưu mô tả vào `.md` |

---

## 🎯 ĐỀ XUẤT THEO LOẠI TASK

| Task | Drive Nên Dùng | Project KB Nên Dùng | Ghi Chú |
|---|---|---|---|
| **SOP / Quy trình** | `.md` | `.md` | Là nền tảng, viết bằng Markdown |
| **Báo cáo tài chính / P&L** | `.xlsx` | `.md` (extract số chính) | Extract số chính vào KB |
| **JD + KPI nhân sự** | `.xlsx` | `.md` | Bảng JD → Markdown table |
| **Đào tạo NV** | `.html` | `.md` | HTML có layout, KB dùng `.md` |
| **Hợp đồng** | `.docx` hoặc `.pdf` | **KHÔNG vào KB** | Chỉ lưu mô tả hợp đồng `.md` |
| **Biên bản họp** | `.md` hoặc `.docx` | `.md` (nếu quan trọng) | Biên bản quan trọng → `.md` KB |
| **Brand guideline** | `.pdf` | **KHÔNG vào KB** | Chỉ mô tả bằng `.md` |
| **Skill Claude** | `.md` | `.md` | Là skill file, viết bằng Markdown |
| **Diagram / Sơ đồ** | `.svg` hoặc `.png` | `.md` (mermaid) | Dùng Mermaid syntax trong `.md` |
| **Database / Cấu hình** | `.json` `.yaml` | `.md` (mô tả) | Giải thích cấu trúc bằng `.md` |

### ✅ Nguyên Tắc Cốt Lõi
```
Nếu file không phải .md / .txt / .csv / .html 
→ KHÔNG bộ vào Project KB
→ Phải convert trước (xlsx→csv→md, docx→md, pdf→md)
→ Bản gốc (xlsx/docx/pdf) giữ ở Google Drive
```

---

## 📋 KIỂM TRA NHANH

### ✅ ĐÚNG QUY CHUẨN
- `BaoCao_DoiSoat_Shopee_T04_2026.xlsx`
- `PhieuChi_AdsTikTok_05052026.pdf`
- `SOP_DongGoi_Kho_v2.md`

### ❌ SAI QUY CHUẨN
- `baocao doanh thu shopee thang 4 xlsx` ← Dấu, space, thứ tự sai
- `baocao-final-v2-moi-copy.xlsx` ← Dùng dấu `-`, có "final", copy lặp
- `SOP-DongGoi-Kho docx` ← Dùng dấu `-`, không duôi, không version

---

## 🚀 CÁC BƯỚC ÁP DỤNG

### 1️⃣ **Kiểm Tra Loại File**
   - Chọn **1 trong 13 mã** loại file ở Phần 1

### 2️⃣ **Viết Mô Tả Hạn Gọn**
   - 2-3 từ, PascalCase, không dấu, không space

### 3️⃣ **Xác Định Phạm Vi (PhamVi)**
   - Phòng ban / Nền tảng / Công ty liên quan

### 4️⃣ **Thêm Thời Gian**
   - `T##_YYYY` (tháng), `Q#_YYYY` (quý), `DDMMYYYY` (ngày), `_v#` (phiên bản)

### 5️⃣ **Chọn Duôi File Đúng**
   - Google Drive: xlsx/docx/pdf OK
   - Project KB: Phải là .md/.txt/.csv/.html (convert trước nếu cần)

### 6️⃣ **Upload Đúng Nơi**
   - **Google Drive:** Mọi format OK, lưu gốc
   - **Project KB:** Chỉ .md/.txt/.csv/.html → KB nội bộ cho Claude

---

## 💡 Mẹo & Lưu Ý

| Mẹo | Nội Dung |
|---|---|
| 🔍 **Sort dễ** | Dùng số trước (10/20/30...) hoặc ngày (DDMMYYYY) → dễ sort |
| 🔄 **Version control** | Dùng `_v1`, `_v2` thay vì `_final`, `_old` |
| 📌 **Tìm file nhanh** | Tên rõ ràng → Search trong 5 giây, 80% tìm được |
| ⚠️ **Tránh nhầm** | `baocao-final-v2-moi-copy.xlsx` = người dùng không biết file nào mới nhất |
| 🎯 **Consistency = Scale** | McDonald's model: quy chuẩn giúp tổ chức phát triển mà không xáo trộn |

---

## 📞 Hỗ Trợ Thêm

- ❓ **File này đi đâu?** → Quyết định trong 5 giây → Đặt tên theo 4 phần → Upload đúng nơi
- 🔧 **Convert file?** → xlsx/docx/pdf → csv/md → Upload KB
- 📚 **Tham khảo template?** → Folder `_Template` trong mỗi phòng ban

---

**Last Updated:** 2026-05-10 | **Version:** v1.0
