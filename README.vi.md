# Paperclip Solo — Hệ Điều Hành Doanh Nghiệp 1 Người (Chuẩn 20/80)

[English](README.md) | **Tiếng Việt**

> **Chuyển thể tinh hoa từ `paperclipai/paperclip` cho Doanh nghiệp 1 người:** Cắt bỏ **80% phần nặng & thừa** (không cài server PostgreSQL dễ lỗi Windows, **thuê kế toán ngoài làm thủ tục xuất VAT & nộp tờ khai**), **GIỮ CHẶT lớp Tự Kiểm Toán Đối Chứng** để chủ DN tự soi chéo không làm sai với thuế + đúng **20% tạo ra 80% doanh thu & tiền mặt thật**: **R&D SP mới · Bán hàng đại lý · Marketing ra đơn · Kiểm soát tồn kho, Đối soát kho 3 chiều, Tiền ra/vào cuối tháng & Tự kiểm toán thuế**.

---

## Chạy Nhanh Trong 3 Giây (Không Cần Cài npm / Python)

```powershell
# 1. Chạy thử Engine đối soát Kho & Tiền cuối tháng
node scripts/calc_solo_starter.mjs --input examples/sample_starter.json --out-dir outputs/starter_demo

# 2. Cài đặt skill vào Claude Code / Codex / Cursor / Paperclip / Antigravity (không dùng symlink, sạch lỗi Windows)
node scripts/install_skills.mjs --target all
```

### Import thẳng vào Paperclip / Clipmart
```bash
npx paperclipai company import --from https://github.com/startoheroproducts/paperclip-solo/tree/main/paperclip-company
```

---

## So Sánh Nhanh Bản FREE (`paperclip-solo`) vs. Bản PRO (`paperclip-solo-pro`)

* **Bản FREE (MIT):** 2 Skill lõi + Template Paperclip 2 Role + Engine kiểm tra cân Kho & Tiền cơ bản xuất Markdown/JSON + Tài liệu SEO/Đăng tải chuẩn Paperclip.
* **Bản PRO (Commercial):** Đủ **5 Pro Skills** + Template Paperclip **4 Role + Trần ngân sách + 3 Nhịp Tim** + Cầu nối trực tiếp tới bộ skill R&D, Lead B2B, xuất Bill Excel/Google Sheets, Video ngắn & Kho của bạn + **Engine xuất Excel 4 tab công thức động thật (58+ công thức)**, cảnh báo ROP/cận date/tồn chậm, chống trùng giao dịch, bảng đòi công nợ quá hạn & tab gom chứng từ gửi **Kế toán thuê ngoài**.

Xem hướng dẫn đăng tải tối ưu từ khóa trên GitHub, Clipmart, `skills.sh`, Agensi và npm tại [`docs/PAPERCLIP_SEO_PUBLISH_PLAYBOOK.md`](docs/PAPERCLIP_SEO_PUBLISH_PLAYBOOK.md).
