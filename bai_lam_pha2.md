# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 09
- **Họ tên:Nguyễn Duy Khánh
- **Lớp:CNTT1
- **Link repository Pha2:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**ChatGPT

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt chỗ workshop ra JSON

**KET QUA AI**

```text
[
  {
    "ma_lop": "NANTAY",
    "ngay_hoc": "2026-12-13",
    "nguoi_lon": 2,
    "tre_em": 1,
    "ca_hoc": "chieu",
    "ghi_chu": null
  },
  {
    "ma_lop": "BANXOAY",
    "ngay_hoc": "2027-01-10",
    "nguoi_lon": 3,
    "tre_em": 0,
    "ca_hoc": null,
    "ghi_chu": "1 người bị đau cổ tay"
  },
  {
    "ma_lop": "VEGOM",
    "ngay_hoc": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "ca_hoc": "sang",
    "ghi_chu": "1 người sử dụng xe lăn"
  }
]
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e5b1-6eb8-83ec-b799-42e35170cbfa

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
Lớp BANXOAY: 550.000 đồng/người lớn

- B1 – Tiền người lớn:
5 × 550.000 = 2.750.000 đồng

- B2 – Tiền trẻ em:
2 × 550.000 × 70% = 770.000 đồng

- B3 – Tiền học trước giảm giá:
2.750.000 + 770.000 = 3.520.000 đồng

- B4 – Giảm giá nhóm 5%:
3.520.000 × 5% = 176.000 đồng

- B5 – Tiền học sau giảm giá:
3.520.000 − 176.000 = 3.344.000 đồng

- B6 – Phí nung và giao 4 sản phẩm:
4 × 80.000 = 320.000 đồng

- B7 – Tổng tiền:
3.344.000 + 320.000 = 3.664.000 đồng
RESULT
[RESULT: 3.664.000 đồng]
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e5db-ff28-83ec-89cb-4b49b4bb20ac

### b) Kiểm tra kết quả AI

Kết quả AI đưa ra là đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "hong_san_pham",
  "so_khach": 3,
  "so_san_pham_bi_hong": 5,
  "tom_tat": "Gia đình 3 người học nặn gốm, nhận hàng có 5 sản phẩm nứt vỡ, đề nghị xưởng giải quyết thỏa đáng."
}
```

**Link trò chuyện:**https://chatgpt.com/share/6b07e661-8a24-83ec-9043-5dac5b170e4a

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
Tiêu chí	Điểm	Minh chứng	Đề xuất sửa

| Đúng thông tin (50%) | 1/5 | - Câu sai: “Lớp vẽ gốm bên em 200k thôi nè” → Giá chuẩn là 250.000 đồng/người lớn, nhân viên báo sai 50.000 đồng.
```

**https://chatgpt.com/share/6b07e7d3-0b20-83ec-ba4d-c2ebcb2ab109
