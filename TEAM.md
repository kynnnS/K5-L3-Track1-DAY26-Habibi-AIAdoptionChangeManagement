# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** Habibi
- **Nhóm trưởng:** Nguyễn Văn Ngọc Sơn · 2A202603600 · GitHub `kynnnS`

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Văn Ngọc Sơn | 2A202603600 | Nhóm trưởng · Điều phối + Đo lường & quyết định | Giữ phạm vi và tiến độ; khóa phạm vi (mục 1); Khối B M1–M6; luật quyết định (mục 6); memo quyết định; nộp link fork |
| 2 | Đặng Việt Anh | 2A202603685 | Workflow + Bằng chứng & QA | Quét năm vùng và nguyên nhân A1/A2 (mục 2); AS-IS/TO-BE, bàn giao, kiểm soát, chạy thử 3 ca (mục 3); rà nguồn từng số (E1–E4); phản biện chéo (mục 7) |

## INDIVIDUAL — Đóng góp của từng thành viên

### NguyenVanNgocSon-2A202603600

- **Công việc đã làm:**
  - Đọc các số liệu tự đo của dự án SC-19 trong repo nhóm build (eval, test thủ công, log độ tin cậy, PRD) và chọn những số được phép dùng.
  - Khóa phạm vi: 1 công cụ, 1 nhóm người dùng, W1–W3, triệu chứng và đơn vị quan sát.
  - Định nghĩa M1–M6: tử số và mẫu số, cách tách baseline khỏi lần đo đầu, ngưỡng.
  - Viết luật DỪNG / SỬA / TIẾP TỤC / MỞ RỘNG và memo quyết định.
  - Duyệt từng bước trước khi commit.
- **Minh chứng:** [report/dashboard-v2.md](report/dashboard-v2.md) mục 1, 5, 6; [report/decision-memo.md](report/decision-memo.md); các commit "Bước 1", "Bước 4", "Bước 5", "Tinh chỉnh dashboard v2".
- **Điều đã học:**
  - 281 lượt chat chỉ là tầng Sử dụng, không phải adoption.
  - Mẫu số phải chứa cả ca trượt: lượt thiếu trích dẫn, phiếu quá hạn mở từ kỳ trước.
  - Khi chưa đo với BQL thật thì quyết định chỉ được là đề xuất có điều kiện.

### DangVietAnh-2A202603685

- **Công việc đã làm:**
  - Quét năm vùng, tách triệu chứng khỏi diễn giải.
  - Viết A1/A2 kèm các cách giải thích khác; giữ lỗi truy xuất làm giả thuyết cạnh tranh và thiết kế rà mẫu M2.
  - Dựng AS-IS/TO-BE cho W1–W3 và các bàn giao H1–H5 có người nhận.
  - Thiết kế kiểm soát ở 3 thời điểm và chạy thử 3 ca. Ca "AI trả sai nghe hợp lý" làm lộ ra việc thiếu kênh báo sai H5.
  - Phản biện dòng A2 → M3 → memo; phát hiện 2 chỗ đứt mạch (phiếu mở lại, quyền quyết định "không bổ sung").
- **Minh chứng:** [report/dashboard-v2.md](report/dashboard-v2.md) mục 2, 3, 4, 7; các commit "Bước 2", "Bước 3", "Bước 6".
- **Điều đã học:**
  - Agent làm đúng (không bịa, có trích dẫn) vẫn chưa đủ: mạch đứt ở phía tổ chức, nơi không ai giữ bước "trả lời câu hỏi không có nguồn".
  - Mỗi bàn giao phải có người nhận, có hạn và có cách xử lý khi quá hạn.
