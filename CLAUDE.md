# TomcaShop38 — Website bán hàng & Fanpage

## Thẻ dự án
- Mục tiêu: website bán hàng + nội dung Fanpage cho TomcaShop38 (đồ trẻ em, vali, cặp).
- Stack: Astro + Tailwind (`web/`), dữ liệu `products/products.csv`, host Cloudflare Pages; đơn hàng về Google Sheets (Apps Script).
- Lệnh: trong `web/`: `npm run dev` · `npm run build`; kiểm giao diện ở 390px và 1280px.
- Đầu phiên đọc: phần cuối `docs/nhat-ky.md`, `docs/can-bo-sung.md`; `brand/` khi làm nội dung hoặc giao diện.
- Không đọc/không đụng: `.env`, `web/dist/`, `web/.astro/`, dữ liệu khách.
- Điểm dừng riêng: đăng bài/chạy quảng cáo thật; bật thanh toán payOS; đổi giá hoặc thông tin sản phẩm ngoài `products.csv`.

## Về shop
- Bán: đồ dùng trẻ em, vali, cặp da trẻ em.
- Khách chính: bố mẹ có con nhỏ, mua trên điện thoại, hay hỏi qua Messenger/Zalo trước khi mua.
- Thương hiệu: đáng yêu, thân thiện, dễ nhận biết. Màu chủ đạo xanh dương + hồng.
  Logo: tôm xanh + cá hồng đối diện nhau trong huy hiệu tròn. Mascot: Cá Baby.
- Chi tiết: thư mục brand/ — ĐỌC TRƯỚC khi viết nội dung hoặc làm giao diện.

## Quy tắc bắt buộc
- Giá, size, chất liệu, tồn kho CHỈ lấy từ products/products.csv. Thiếu thì hỏi tôi, không tự điền.
- Không bịa đánh giá, số đơn đã bán, chứng nhận, công dụng chưa được chứng minh.
- Không dùng từ tuyệt đối: "tốt nhất", "số 1", "100%", "an toàn tuyệt đối", "rẻ nhất".
- Chữ hiển thị cho khách: tiếng Việt có dấu, xưng "shop" – gọi "bố mẹ/ba mẹ".
- Giá: 1.290.000đ. Ngày: dd/mm/yyyy. Điện thoại: 0xxx xxx xxx.
- Không đưa lên Git: file .env, khóa API, số tài khoản, dữ liệu khách hàng.

## Website (thư mục web/)
- Công nghệ: Astro + Tailwind CSS; dữ liệu từ products/products.csv; host Cloudflare Pages.
- Mobile-first (thiết kế cho 390px trước), font hỗ trợ tiếng Việt: Be Vietnam Pro.
- Luôn có: nút Zalo + Messenger + Gọi điện nổi; thanh toán COD (mặc định) + chuyển khoản QR.
- Form địa chỉ dùng danh mục tỉnh/thành – phường/xã hiện hành.
- Đơn hàng giai đoạn 1 gửi về Google Sheets (Apps Script); giai đoạn 2 tích hợp payOS.
- Trước khi báo xong: `npm run build` không lỗi + kiểm tra bằng Playwright ở 390px và 1280px.

## Fanpage (thư mục fanpage/)
- Giọng văn: gần gũi, kể chuyện, kết thúc bằng lời mời nhắn tin.
- 4 trụ cột: Sản phẩm thật 40% · Hữu ích cho bố mẹ 30% · Thương hiệu & Cá Baby 20% · Ưu đãi 10%.
- Mỗi bài: caption + gợi ý ảnh/video + hashtag + giờ đăng đề xuất.
- Trước khi giao: chạy trợ lý con kiem-duyet-qc.

## Cách làm việc
- Việc lớn: lập kế hoạch trước (Plan mode), chờ tôi duyệt rồi mới làm.
- Xong mỗi việc: commit Git với mô tả tiếng Việt, ghi 1 dòng vào docs/nhat-ky.md.
- Trả lời tôi bằng tiếng Việt, ngắn gọn, giải thích thuật ngữ khi cần.
- Khi tôi sửa cùng một lỗi lần thứ hai: đề xuất thêm quy tắc vào file này.

## Luật khóa phiên (Bắt buộc cho cả Claude & Antigravity — Tối ưu token)
1. **Xong 1 việc:** Đúng phạm vi đã duyệt, đúng số liệu `products/products.csv` và chuẩn `brand/`.
2. **Test pass:** Chạy `npm run build` không lỗi và kiểm tra giao diện thực tế (Playwright hoặc trình duyệt) ở **390px** và **1280px** (với bài Fanpage: chạy kiểm duyệt `kiem-duyet-qc`).
3. **Cập nhật nhật ký & Commit theo mốc (không commit lặt vặt):** Nếu làm nhiều bước nhỏ liên tiếp trên cùng 1 công cụ, chỉ cần test pass rồi làm tiếp; chỉ ghi 1 dòng vào `docs/nhat-ky.md` và `git commit` tiếng Việt (kiểm tra không lọt `.env`, khóa API, dữ liệu khách) khi **xong trọn 1 tính năng/đợt việc** hoặc **ngay trước khi đổi công cụ** (ưu tiên gợi ý 1 dòng commit message để người dùng tự commit nếu muốn tiết kiệm token).

## Luật tiếp quản khi hết token / đổi công cụ
- **Tình huống 1 (bên trước đã `git commit` sạch):** Đọc `git log -n 3 --oneline` và `docs/nhat-ky.md` để nắm tiến độ rồi lập kế hoạch ngắn cho bước tiếp theo.
- **Tình huống 2 (bên trước bị ngắt giữa chừng, chưa test/chưa commit):** Không xóa hay sửa đè bừa bãi; chạy `git status -s` và `git diff --stat` trước (chỉ đọc `git diff <tệp>` cần thiết), đối chiếu `CLAUDE.md` + `products/products.csv` + `brand/`, chạy `npm run build` kiểm tra hiện trạng rồi báo ngắn trước khi hoàn thiện nốt và chạy đủ **Luật khóa phiên**.
