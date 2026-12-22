# Build 5.9 — Issue cộng đồng #39, #40, #41 (22/12/2026)

Anh giao 02:54 UTC: kiểm và xử lý cả ba issue.

## Tiêu chí
- **AC-C39-01** (#41) Kênh báo lỗ hổng riêng trên GitHub bật thật, đọc lại qua API; trả lời người báo, không yêu cầu công khai nội dung.
- **AC-C39-02** (#39) Khoá “Tạo và huỷ” và “Chỉ xem tình trạng” đều liệt kê được nhân viên qua REST; có bài kiểm giữ quy tắc. 403 do header Origin phải mang mã `origin_forbidden`, không phải quyền.
- **AC-C39-03** (#39, #40) Hướng dẫn (4 ngôn ngữ) và skill cho agent nói rõ: 403 khác `insufficient_scope` đọc trường `code`; agent kết nối qua MCP/REST/CLI, không điều khiển cửa sổ.
- **AC-C39-04** Hồi quy desktop + web đạt, nguồn đồng bộ GitHub, website công khai có nội dung mới, ba issue được trả lời; chỉ đóng issue đã có kết luận.

Không phát hành bộ cài mới; không đổi quy tắc R33 (chặn Origin).
