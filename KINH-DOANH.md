# HƯƠNG® — Kế hoạch kinh doanh & triển khai

> Sổ giỗ & gia lễ cho gia đình Việt — kể cả kiều bào. Bộ sản phẩm hiện tại:
> `index.html` (landing) · `huong.html` (app) · `checkout.html` (thanh toán + mã kích hoạt) · `blog/` (4 bài SEO) · `ket.html` (mẫu thiết kế thêm)

## 1. Vì sao niche này thắng được

- **Xác nhận bằng research (8/2026):** app giỗ hiện có đều *đơn người dùng, offline, không chia sẻ* (Lịch Âm Gia Đình, Nhắc Lịch Việt, GoMoon — đều miễn phí, cũ). Gia phả SaaS (Gia Phả Đại Việt 500k–10M/năm, Đại Việt Phả 1M/năm) đắt và hướng tới quản trị dòng họ, không phải gia đình.
- **Khoảng trống trắng:** sổ giỗ gia đình, giá thấp, có phân công + nhắc mọi thành viên + văn khấn + mâm cỗ. Chưa ai đứng ở vị trí này.
- **Văn hóa không thay đổi:** 100% gia đình Việt có bàn thờ; kiều bào 6 triệu người giữ tục với bàn thờ vọng — nhu cầu có sẵn mỗi năm, không phụ thuộc xu hướng.
- **Mốc cảm xúc cực mạnh:** mất người thân → cần app ngay (49/100 ngày/giỗ đầu/giỗ hết). Khách mới mất người thân là khách trả tiền ngay.

## 2. Sản phẩm (đã xong)

| File | Vai trò | Trạng thái |
|---|---|---|
| `index.html` | Landing page + SEO + FAQ | Xong |
| `huong.html` | App: sổ giỗ, lịch âm thiên văn, mốc tang, mâm cỗ 3 miền, văn khấn 8 loại, phân công, backup | Xong, đã fuzz-test 300 bộ dữ liệu |
| `checkout.html` | Chọn gói → thanh toán (demo) → sinh mã kích hoạt `HUONG-PRO-YYYYMM-XXXX` | Xong |
| `blog/*.html` | 4 bài SEO đường dài (văn khấn, tháng nhuận, 49/100 ngày, mâm cỗ) | Xong |
| `ket.html` | Mẫu landing thứ hai — dùng làm portfolio dịch vụ | Xong |

## 3. Giá & gói

| Gói | Giá | Giới hạn |
|---|---|---|
| Miễn phí | 0 ₫ | 3 người mất · 5 thành viên · 2 phiên mâm cỗ |
| Gói Nhà Pro | 49.000 ₫/tháng · 490.000 ₫/năm | Không giới hạn + nhắc email + chia sẻ |
| Gói Gia tộc | 1.490.000 ₫/năm | Nhiều nhà, họp họ, quỹ dòng họ |

So với đối thủ 500k–10M/năm (gia phả SaaS) và 1M/năm (Đại Việt Phả) → giá của HƯƠNG là **giá phá thị trường** cho phân khúc gia đình.

## 4. Kênh bán hàng (thứ tự ưu tiên)

1. **Nhóm Zalo/Facebook gia đình & dòng họ** — khách mua vì người giới thiệu, không vì quảng cáo. Bài mẫu: "App sổ giỗ miễn phí, không cần cài — nhà nào cũng nên có."
2. **SEO blog** — 4 bài hiện có nhắm đúng query người Việt gõ: "văn khấn ngày giỗ", "giỗ tháng nhuận cúng tháng nào", "cách tính 49 ngày 100 ngày", "mâm cỗ giỗ". Thêm 10–15 bài nữa (văn khấn mùng 1, rằm tháng 7, tất niên, hóa vàng…).
3. **Cộng đồng kiều bào** — nhóm Facebook "Người Việt tại Mỹ/Úc/Đức", diễn đàn. Copy: "Giữ bàn thờ vọng đủ hương khói khi ở xa".
4. **Đối tác dịch vụ tang lễ & đặt đồ lễ** — affiliate 5–10%/đơn (thị trường đồ cúng online đang quá tải mỗi dịp lễ — báo chí xác nhận).

## 5. Thanh toán (từ demo → thật)

- **Giai đoạn 1 (ngay):** `checkout.html` là demo luồng đầy đủ. Triển khai thật bằng **LemonSqueezy/Paddle** (merchant-of-record — không cần công ty): tạo 3 sản phẩm, sau thanh toán webhook gửi mã kích hoạt về email. Mã `HUONG-...` app đã hiểu.
- **Giai đoạn 2:** nối **MoMo/VNPay QR** cho khách Việt (mã QR tĩnh theo gói → tự động gửi mã sau khi xác nhận chuyển khoản, hoặc cổng chính thức).
- **Giai đoạn 3 (kiều bào):** **Stripe** — lưu ý Stripe không hỗ trợ công ty đăng ký Việt Nam, cần công ty nước ngoài (Stripe Atlas) hoặc **Zalo Mini App + ZaloPay** (kiều bào dùng Zalo sẵn).

## 6. Deploy (ĐÃ XONG — 14/8/2026)

- **Site đang sống:** https://minhduc280903.github.io/huong-gia-le/
- App: `.../huong.html` · Thanh toán: `.../checkout.html` · Blog: `.../blog/`
- QR code in: `qr-huong.png` (mang mã nguồn `?src=qr`)
- Cách cập nhật: sửa file → `git add -A && git commit -m "..." && git push` → GitHub Actions tự deploy sau ~30 giây
- Domain riêng khi muốn: mua `huong.app` (~250k/năm), vào repo Settings → Pages → đăng ký custom domain
- **Tiếp theo: Google Search Console** → thêm URL `https://minhduc280903.github.io/huong-gia-le/` → gửi index 5 URL chính + blog. (Cần đăng nhập Google của bạn — tôi không làm được.)

## 7. KPI 90 ngày đầu

| Mốc | Mục tiêu |
|---|---|
| Ngày 1–7 | Deploy + gửi vào 10 nhóm Zalo/FB gia đình |
| Ngày 30 | 500 lượt mở app · 50 người dùng thường xuyên |
| Ngày 60 | 5–15 gói trả phí đầu tiên (49k–490k) |
| Ngày 90 | 30+ khách trả phí, ~2–5 triệu/tháng doanh thu, blog lên top tìm kiếm "văn khấn" |

Sau 90 ngày có số liệu thật → quyết định: làm Zalo Mini App (tiếp cận 75 triệu người dùng Zalo) hay bán license B2B cho dịch vụ tang lễ/chùa.

## 8. Điều chưa làm (bản thật cần)

- Backend đồng bộ đám mây (share link gia đình) — đây là tính năng "Pro" hứa hẹn, nên làm ở vòng 2
- Thông báo push realtime (hiện: thông báo trình duyệt khi mở app)
- Ảnh người mất + gia phả mini
- Gói dùng thử 14 ngày tự động
- Bản tiếng Anh cho kiều bào thế hệ 2 (Tết, giỗ… bằng tiếng Anh)
