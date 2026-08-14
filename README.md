# HƯƠNG® — Sổ giỗ & Gia lễ cho gia đình Việt

> Giỗ chạp là việc cả đời. Đừng nhớ nữa — để HƯƠNG nhớ giúp bạn.

**App sổ giỗ điện tử 100% chạy trong trình duyệt:** nhắc giỗ theo lịch âm chuẩn thiên văn, tự xử lý tháng nhuận & tháng thiếu, theo dõi mốc tang lễ (49 ngày · 100 ngày · giỗ đầu · giỗ hết), gợi ý mâm cỗ theo 3 miền kèm giá chợ, soạn văn khấn cổ truyền — và chia việc cho cả nhà.

**Mo app ngay (mien phi, khong can dang ky, khong can cai dat):**
https://minhduc280903.github.io/huong-gia-le/huong.html

**Landing page:** https://minhduc280903.github.io/huong-gia-le/

## Vì sao HƯƠNG khác các app lịch âm thông thường

| Vấn đề | App lịch âm thông thường | HƯƠNG® |
|---|---|---|
| Giỗ tháng nhuận | Cúng nhầm tháng nhuận | Tự chuyển về **tháng chính** (đúng phong tục, theo GS Ngô Đức Thịnh) |
| Giỗ ngày 30 tháng thiếu | Báo nhầm ngày 30 | Tự cúng **ngày 29** |
| Người vừa mất | Chỉ nhắc giỗ năm sau | Theo dõi đủ **49 ngày · 100 ngày · giỗ đầu (365 ngày) · giỗ hết (730 ngày)** |
| Cáo giỗ | Không nhắc | Nhắc **cáo giỗ hôm trước** + chính kỵ sáng hôm sau |
| Mâm cỗ | Không có | 8 dịp × 3 miền, kèm giá chợ, tự chia việc cho từng người |
| Văn khấn | Không có | 8 loại bài khấn theo sách **NXB Văn hóa Thông tin**, soạn tự động theo ngày giỗ |
| Gia đình Công giáo | Chỉ có âm lịch | Mỗi người chọn riêng **âm hoặc dương lịch** |
| Người ở nước ngoài | Cần tài khoản, cần mạng | Chạy offline, không tài khoản, có văn khấn in ra đọc |

## Tính năng

- **Lịch âm chuẩn thiên văn** — thuật toán quốc tế, đã kiểm chứng Tết, Trung thu, tháng nhuận 2025
- **Sổ giỗ** — ghi người mất, vai vế, ngày giỗ, năm mất; tự tính "giỗ lần thứ N"
- **Nhắc lễ** — lễ hôm nay, trong 3 ngày, đếm ngược 12 tháng; thông báo trình duyệt, kèm cáo giỗ hôm trước
- **Mâm cỗ** — Giỗ mặn/chay, mùng 1, Rằm, Rằm tháng 7, Thanh minh (4–5/4 dương), Hàn thực, Đoan Ngọ, tất niên; theo 3 miền, giá sửa được
- **Chia việc** — mỗi thành viên nhận danh sách món của mình, in ra dán tủ lạnh
- **Văn khấn** — giỗ thường/đầu/hết, 49/100 ngày, mùng 1, Rằm, tất niên; in đẹp, copy gửi Zalo
- **Dữ liệu 100% trên máy bạn** — xuất/nhập file backup JSON, không tài khoản, không quảng cáo

## Bảng giá

| Gói | Giá | Gồm |
|---|---|---|
| Miễn phí | 0 ₫ | 3 người mất · 5 thành viên |
| Gói Nhà Pro | 49.000 ₫/tháng · 490.000 ₫/năm | Không giới hạn + nhắc email + chia sẻ người thân ở xa |
| Gói Gia tộc | 1.490.000 ₫/năm | Cho cả dòng họ, nhiều nhà cùng quản lý |

Thanh toán (demo, sẵn sàng nối MoMo/VNPay/Stripe): https://minhduc280903.github.io/huong-gia-le/checkout.html

## Dành cho nhà phát triển

- **Toàn bộ là HTML/CSS/JS tĩnh** — không framework, không build, không backend. Kéo thả lên Netlify/Vercel/GitHub Pages là chạy.
- Lịch âm dùng thư viện [lunar-javascript](https://www.npmjs.com/package/lunar-javascript) (MIT, xem LICENSE-lunar.txt).
- Logic giỗ đã fuzz-test 300 bộ dữ liệu ngẫu nhiên, 1.139 sự kiện, 0 lỗi.
- Cấu trúc thư mục:

```
index.html        landing page + SEO + FAQ
huong.html        app chính (sổ giỗ, lịch, mâm cỗ, văn khấn, nâng cấp)
checkout.html     thanh toán + sinh mã kích hoạt HUONG-PRO-YYYYMM-XXXX
blog/             4 bài SEO (văn khấn, tháng nhuận, 49/100 ngày, mâm cỗ)
assets/blog.css   style dùng chung cho blog
ket.html          mẫu thiết kế landing thứ hai (portfolio dịch vụ)
lunar.js          thư viện lịch âm (MIT)
KINH-DOANH.md     kế hoạch kinh doanh & lộ trình thanh toán thật
BAN-HANG.md       bộ kit bán hàng: kênh, bài viết mẫu, kịch bản trả lời
```

## Liên hệ

hello@huong.app · Làm từ Việt Nam, dùng khắp nơi. © 2026 HƯƠNG®
