# Dân sự – hợp đồng

Trang học cụm Dân sự – hợp đồng (5 môn: BLDS ds-01, Pháp luật hợp đồng ds-02, Hôn nhân và gia đình ds-03, Lao động ds-04, Sở hữu trí tuệ ds-05). Khuôn dựng từ trang Pháp luật kinh doanh (repo phap-luat-kinh-doanh).

- Bộ não dữ liệu: Google Sheet mã HT-006 (link, ID lấy ở DANH_MUC_NAO; tab MUC, NOI_DUNG, CSPL, SUY_LUAN, HUONG_DAN).
- Trang cũ Luật HNGĐ (HT-001) giữ nguyên đến khi trang này chạy ổn.

## Quy tắc
- Sửa nội dung ở Sheet, không sửa cứng trong `index.html`.
- Trang đọc Sheet qua gviz CSV (Sheet phải để "Bất kỳ ai có đường liên kết – Người xem"); không đọc được thì dùng bản lưu nhúng trong `<script id="snap">`. Bản lưu dựng lại bằng cách xuất 4 tab và nhúng (ngày ở khóa `ngay`).
- Phần đọc Sheet dùng bộ đọc chung (LT-09, 25/12/2026): `/Ky-nang-lap-luan-phap-ly/bo-doc/bo-doc.js` (xem CLAUDE.md repo Ky-nang-lap-luan-phap-ly). Trang chỉ khai `SHEET_ID`, `CUM='DS'`, `TABS`; `render()` nhận `{muc, nd, cs, sl}`. Không chép lại hàm đọc vào trang.
- Liên kết sâu: `#mã nhóm`, `#mã mục`, `#ND-…`, `#CS-…`, `#SL-…`. Kiểm liên kết gãy: mở trang với `?kiem=1`.
- Nhãn tầng Biết/Hiểu/Vận dụng và nút lọc chỉ tính các mục lớp 4 (Kiến thức). Bảng thuật ngữ ở lớp 0.
- Mục không có dòng NOI_DUNG thì không hiện (vd nguon, nhat-ky lúc chưa có nội dung).
- Cột `lien_quan` nhận mã nhóm có trên trang này, hoặc mã cụm khác có tiền tố (DNTM:mã, KN:mã); mã lạ bị bỏ qua (đoạn kiểm `?kiem=1` liệt kê). Trong chữ cũng ghi DNTM:mã; bộ đọc chung tự biến thành liên kết sang trang cụm đó.
- Mỗi căn cứ gắn nhãn "quy định rõ" / "quan điểm hoặc thực tiễn áp dụng" / "chưa xác minh"; cột ma_aqua hiện ở bảng căn cứ.
- Câu hỏi giảng viên giữ nguyên văn.
- Sửa CSS phải kiểm tra lại toàn trang ở 360, 768, 1440, 2560 px.

## Lỗi đã gặp
- 2026-12-22/23: kiểm trên Chrome thật bằng iframe cùng nguồn ở 360, 768, 1440, 2560 px (mở hết mục): không tràn ngang, không chữ bị cắt. Bảng suy luận lúc đầu thiếu nhãn cột khi xem điện thoại (ô `td` phải có `data-l`); đã thêm.
- 2026-12-23: Sheet HT-006 mở chia sẻ "Bất kỳ ai có đường liên kết – Người xem"; trang báo "đọc trực tiếp từ Google Sheet". Nếu trang lại hiện "bản lưu" thì kiểm quyền chia sẻ Sheet trước.
