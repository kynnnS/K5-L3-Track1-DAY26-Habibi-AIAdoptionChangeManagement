# Memo quyết định · SC-19 Trợ lý cư dân Vinhomes Ocean Park 1

**Gửi:** Trưởng BQL (người quyết định) · **Từ:** Nhóm Habibi · **Ngày:** 2026-12-12 · **Chi tiết:** [dashboard-v2.md](dashboard-v2.md)

## Quyết định: **SỬA, giữ pilot trong phạm vi nhỏ.** Đây là đề xuất có điều kiện

Đây là **đề xuất có điều kiện, không phải kết quả đo**. Hệ thống chưa chạy với BQL thật, tài liệu tri thức do nhóm tự soạn (A7), và mọi chỉ số nghiệp vụ đều **Chưa đo**.
- **Đề xuất:** giữ chatbot trong phạm vi hiện tại (hỏi đáp nội quy, thủ tục, phí ở Ocean Park 1). Sửa nền và bàn giao trong 30 ngày, đồng thời đo baseline.
- **Chưa mở rộng.**
- **Chỉ chuyển sang TIẾP TỤC pilot khi qua Gate 1.**

## 1 · Triệu chứng và nguyên nhân

**Triệu chứng.** Cư dân hỏi về nội quy hoặc phí mà kho chưa có tài liệu (W2). Phiên chat kết thúc bằng câu "chưa có thông tin" kèm hướng dẫn gọi hotline 1900 232389 (nhánh 4). Bản ghi knowledge_gap được tạo nhưng không ai trong BQL nhận. Cư dân có gọi thật hay không, và số cuộc gọi có đổi hay không, đều **Chưa đo**.

**Hai nguyên nhân gốc:**
- **A1 · Sẵn sàng:** kho tài liệu không có owner phía BQL, không được duyệt, không có ngày hiệu lực, không có lịch cập nhật.
- **A2 · Workflow:** knowledge_gap không được bàn giao sang BQL, nên không có người nhận, không có hạn, và không có đường đưa câu trả lời về kho.

## 2 · Bằng chứng trước, framework sau

**Bằng chứng** (nhóm tự đo trên bản dùng thử, không phải số đo với BQL):
- **Phía agent làm đúng phần việc của nó.** Trích dẫn đúng nguồn 56/56. Nhóm câu "tài liệu không có" 4/4 đều nói chưa có + hotline, không bịa (eval 151 câu).
- **Lỗi hệ thống thấp trong kỳ 7 ngày đo.** 2/281 lượt chat rơi vào "tạm chưa phục vụ"; 99,91% request không lỗi 5xx (log 7 ngày).
- **Chỗ đứt nằm sau agent.** 3 chủ đề chưa có tài liệu trong đợt test (nuôi chó trong căn hộ, vị trí bể bơi, quy định lên sân thượng) được ghi gap nhưng chưa có người nhận. Tài liệu do nhóm tự soạn, chưa có ai phía BQL giữ (PRD A7).
- **Lỗi truy xuất chưa bị loại trên production.** Trên bộ mẫu, đoạn đúng nằm trong 5 đoạn đầu ở 95% câu (57 câu), MRR 0,87. Đó là số trên bộ câu nhóm tự soạn. Giả thuyết này sẽ được kiểm bằng rà mẫu của M2.
- **281 lượt chat chỉ là tầng Sử dụng**, không chứng minh adoption.

**Hai framework đã đổi thiết kế thế nào:**
- **Readiness Check** (khung của khóa học), dùng cho A1. Tiêu chí 1 đạt; tiêu chí 2 và 3 thiếu nhưng sửa được, nên kết luận là pilot nhỏ, chưa scale. Khung này đổi định nghĩa "đúng": câu trả lời phải trích **tài liệu BQL đã duyệt và còn hiệu lực** (M1), không chỉ "trích đúng nguồn". Nó cũng biến việc duyệt kho thành điều kiện của Gate 1.
- **Mollick**, dùng cho A2. Khung này cho thấy bước "trả lời câu hỏi không có nguồn" đang không có ai giữ. Vì vậy bước này được gán *Just Me* cho nhân viên hàng đợi BQL, và W3 được thêm bước duyệt của data owner.
- **Ranh giới chốt:** agent chỉ soạn câu trả lời từ tài liệu đã duyệt. BQL giữ quyền duyệt tài liệu và quyền trả lời mọi ca không có nguồn.
- **Không dùng ADKAR**, vì chưa có bằng chứng phía người dùng.

## 3 · Can thiệp chính

| A# | Can thiệp | Người phụ trách | Hoàn thành khi |
|---|---|---|---|
| A1 | **I1 · Cử data owner và duyệt kho.** Duyệt 26 tài liệu, gắn ngày hiệu lực và ngày rà soát, đặt lịch rà soát tháng. Hệ thống chỉ nạp tài liệu đã duyệt | Trưởng BQL cử người; data owner duyệt; Việt Anh làm bộ lọc | 26/26 tài liệu có trạng thái và ngày hiệu lực; M1 = 100% ở lần đo đầu |
| A2 | **I2 · Hàng đợi phiếu "câu hỏi"** (PRD US-11). Mỗi gap thành 1 phiếu, có người nhận và hạn phản hồi 3 ngày làm việc. Data owner duyệt tài liệu bổ sung trong 10 ngày làm việc, nạp vào kho để agent trả lời được ở lần sau | Nhân viên hàng đợi BQL; data owner; Việt Anh dựng hàng đợi | 3 chủ đề tồn đi hết vòng; M3 ≥ 80% ở Gate 2 |

**Đường lui:**
- **Agent lỗi:** trả câu "tạm chưa phục vụ" + hotline + form `/requests/new`.
- **Câu trả lời bị báo sai:** data owner xử lý trong 2 ngày làm việc. Nếu có nguy cơ gây hại thì gỡ tài liệu ngay trong ngày.

## 4 · Quyết định và căn cứ

**Vì sao chọn SỬA:**
- **Không DỪNG**, vì chưa có sự cố S1/S2 và agent không bịa ở ca thiếu tài liệu (4/4).
- **Chưa TIẾP TỤC**, vì baseline trước can thiệp của **M2** (tỷ lệ "chưa có thông tin") và **M4** (cuộc gọi hotline về nội quy/phí mỗi tuần) đều **Chưa đo**.
- **M1, M3, M5, M6** chưa có lần đo đầu, vì quy trình tương ứng chưa vận hành.

**Điều kiện đổi quyết định:**

| Mốc | Đổi sang | Điều kiện |
|---|---|---|
| Bất kỳ lúc nào | **DỪNG** | Có câu trả lời sai quy định gây hại hoặc có khiếu nại (S1); lộ dữ liệu cư dân (S2); hoặc không cử được data owner ở Gate 1 |
| Gate 1 (ngày 30) | **TIẾP TỤC pilot** | Có data owner và nhân viên hàng đợi có tên; 26/26 tài liệu có trạng thái; M1 = 100%; baseline M2 và M4 đã có số dùng được |
| Gate 2 (ngày 60) | **TIẾP TỤC pilot** | M5 ≥ 95% ở kỳ cuối và không kỳ nào dưới 90%; M3 ≥ 80% |
| Gate 2 (ngày 60) | Giữ **SỬA** | M5 kỳ cuối từ 90% đến dưới 95%: sửa tài liệu trong 5 ngày làm việc, QA lại 2 kỳ |
| Gate 3 (ngày 90) | **MỞ RỘNG** (chỉ sau Gate 3) | Đạt tất cả: M1 = 100%, M5 ≥ 95%, M3 ≥ 90%, M6 ≥ 80%; **M2 giảm tương đối ≥ 30%** và **M4 giảm tương đối ≥ 20%** so với baseline; có người vận hành phía BQL |

**Ưu tiên khi chỉ số trái chiều:** rủi ro > chất lượng > workflow > giá trị > lượt dùng và tốc độ. Ví dụ, M2 giảm mà M5 xấu thì chọn SỬA, không ghi nhận là tiến bộ.

## 5 · Việc tiếp theo

| # | Ai | Làm gì | Hạn | Kiểm bằng gì | Ngưỡng làm đổi quyết định |
|---|---|---|---|---|---|
| 1 | Việt Anh | Thêm kiểm soát tạm cho W1: câu trả lời ghi "theo tài liệu tham khảo, chưa được BQL xác nhận" + hotline | 2026-12-19 | Chạy lại 8 ca test thủ công; cả 8 phải hiện câu ghi chú | Có ca không hiện câu ghi chú thì sửa trước khi làm việc tiếp |
| 2 | Sơn | Đo baseline M2 (2 kỳ 7 ngày gần nhất, đo hồi cứu) bằng `conversation_messages` và `scripts/knowledge_gaps.py --days 7`. Việt Anh rà mẫu truy xuất 20 lượt mỗi kỳ | 2026-12-19, nếu có quyền đọc DB; nếu không, ghi lại ngày ở tuần 1 | Số tổng hợp ghi vào Khối B (không log thô) | Rà mẫu > 25% "kho có tài liệu nhưng không tìm thấy" thì sửa truy xuất trước. Baseline bằng 0 thật thì xem lại phạm vi triệu chứng |
| 3 | Sơn (nhóm trưởng) | Xin buổi làm việc với Trưởng BQL: trình memo, đề nghị cử data owner và nhân viên hàng đợi, bắt đầu sổ đếm M4 | Gửi đề nghị trước 2026-12-26; buổi làm việc diễn ra trong chặng 0–30 (Gate 1) | Biên bản ngắn ghi tên vai được cử (không đưa vào repo nếu có tên cá nhân) | Không cử được data owner thì **DỪNG** trả lời nội dung; agent chỉ báo hotline + form |
| 4 | Data owner BQL (sau khi được cử) và Việt Anh | Duyệt 26 tài liệu, bật cờ duyệt và bộ lọc, dựng hàng đợi (US-11) | Gate 1 (ngày 30) | M1 ở lần đo đầu; danh sách trạng thái của 26 tài liệu | M1 < 100% thì gỡ tài liệu lỗi trong 1 ngày làm việc |

---

**Sử dụng AI trong bài.**
- **Dùng vào việc gì:** nhóm dùng Claude Code (trợ lý AI) để đọc đề và rubric, soạn nháp dashboard và memo từ các số liệu do nhóm tự đọc trong repo dự án SC-19 (private), rồi rà lại theo rubric.
- **Giữ lại:** toàn bộ số liệu và nguồn (E1–E4) đúng như nhóm cung cấp. AI không thêm số mới; con số 16/151 được tính từ 151 − 135.
- **Đã sửa:**
  - Câu về triệu chứng hotline, chuyển thành "hướng dẫn gọi, chưa đo hành vi gọi".
  - Các câu "đã loại", chỉnh về đúng phạm vi bộ mẫu và kỳ 7 ngày.
  - Công thức M1, M3, M6 (mẫu số và cách tính phiếu quá hạn).
  - Tách baseline khỏi lần đo đầu.
  - Đồng bộ các Gate.
- **Kiểm lại:** đối chiếu từng số với nguồn E1–E4. Thử công thức bằng 4 tình huống **giả định**, không phải số liệu thật: 9/10 câu có nguồn hợp lệ cho M1 = 90%; phiếu đến hạn kỳ này vào mẫu số M3 dù mở kỳ trước; M5 = 92% thì SỬA; M2 và M4 chỉ giảm 1% thì chưa mở rộng. Rà từng tiêu chí trong RUBRIC.md.
