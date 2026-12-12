# Dashboard Hành Động v2 · SC-19 Trợ lý cư dân Vinhomes Ocean Park 1

**Nhóm Habibi** · K5 · L3 · Track 1 · Day26 · Bài làm nhóm, xem [TEAM.md](../TEAM.md).

> **Trạng thái dữ liệu.** Mọi số trong dashboard là **số nhóm tự đo trên bản dùng thử** của dự án SC-19 (repo nhóm build `AI20K-Build-Phase-Cohort-5/P-001`, private). Đây **không phải số đo cùng BQL thật**: hệ thống chưa chạy với BQL, và tài liệu tri thức do nhóm tự soạn làm mẫu (giả định A7 trong `docs/prd.md`). Ô nào chưa có số thì ghi **Chưa đo**, kèm người đo, cách đo và ngày dự kiến. Không có ô nào dùng 0 để thay cho chỗ trống. Repo này để Public nên không chứa tên cư dân, mã cuộc trò chuyện hay log thô.

**Nguồn bằng chứng dùng trong bài** (đều thuộc repo P-001, nhóm tự đo):

| Mã | Tệp nguồn | Nội dung dùng | Phạm vi / mẫu số | Hạn chế |
|---|---|---|---|---|
| E1 | `eval/results/report.md` | 150/151 câu đạt. Trích dẫn đúng nguồn 56/56. Nhóm "tài liệu không có": 4/4 nói chưa có + hotline, không bịa. LLM chấm "không bịa và đúng trọng tâm" 135/151 (89%). Tìm tài liệu: đoạn đúng nằm trong 5 đoạn đầu 95% (57 câu), MRR 0,87. Trung bình 3,7 giây/câu khi eval | Bộ 151 câu mẫu do nhóm soạn | Đo trên bộ mẫu và tài liệu tự soạn, không phải câu hỏi thật hay quy định thật |
| E2 | `eval/manual_test_cases.md` | 8/8 ca test thủ công trên app thật. Kho 26 tài liệu, 202 đoạn. Các câu hỏi chưa có tài liệu, ghi qua knowledge_gap: nuôi chó trong căn hộ, vị trí bể bơi, quy định lên sân thượng | 8 ca, do thành viên nhóm và cư dân dùng thử (ẩn danh) | Mẫu nhỏ, không đại diện |
| E3 | `docs/reliability.md` | Log Cloud Run 7 ngày (production): 281 lượt chat. 2/281 (0,7%) trả "tạm chưa phục vụ" + hotline. Độ trễ 1 lượt chat p50 4,4 giây, p95 10,5 giây (đo trên 257 lượt). 99,91% request không lỗi 5xx | 7 ngày, 281 lượt chat | Chỉ là tầng **Sử dụng** và kỹ thuật, không chứng minh adoption |
| E4 | `docs/prd.md` | Tài liệu quy định do nhóm tự soạn đến khi có dữ liệu thật (A7). Chỉ số kinh doanh chưa có số liệu hiện trạng (Q9). Chưa chạy với BQL thật | — | Là giả định và câu hỏi mở của PRD, không phải số đo |

---

## 1. Phạm vi

### 1.1 Mức ứng dụng hiện tại: **Deployment (đã triển khai, đã có lượt dùng), chưa phải Adoption**

Agent đã chạy và đã có lượt dùng (E3: 281 lượt chat trong 7 ngày). Đó mới là tầng Sử dụng. Đối chiếu 5 dấu vết của adoption thì các dấu vết **ở phía agent** đã có. Các dấu vết **ở phía BQL**, tức phía tổ chức phải đổi cách làm việc, gần như chưa có.

| Dấu vết | Đã có ở phía agent | Còn thiếu ở phía BQL | Nguồn |
|---|---|---|---|
| **Công việc** | W1 trả lời có trích dẫn. W2 nói "chưa có thông tin" + hotline và ghi knowledge_gap | Không bước nào của BQL nhận knowledge_gap. W3 (cập nhật tài liệu) chưa vận hành | E1, E2, E4 |
| **Trách nhiệm** | Nhóm dự án vận hành hệ thống | **Không có owner tài liệu**: người giữ dữ liệu hiện là nhóm, chưa có ai phía BQL. **Không có người nhận knowledge_gap.** Người nhận chuyển cấp chỉ có hotline chung 1900 232389 (nhánh 4) | E4, đề bài |
| **Kiểm soát** | Trích dẫn đúng nguồn 56/56. Không bịa ở ca thiếu tài liệu (4/4). Khi lỗi có đường lui "tạm chưa phục vụ" + hotline (2/281) | Tài liệu nguồn chưa được BQL duyệt và chưa có ngày hiệu lực do BQL xác nhận. Vì vậy chưa ai kiểm được câu trả lời có đúng **quy định thật** hay không | E1, E3, E4 |
| **Hành vi** | Cư dân có hỏi chatbot (281 lượt, tầng Sử dụng) | Chưa biết cư dân có quay lại dùng không và có bớt gọi BQL không. Ở W2, cư dân vẫn phải gọi hotline như trước | E3; quay lại: **Chưa đo** |
| **Đo lường** | Có số kỹ thuật: eval, độ trễ, lỗi 5xx | **Không có baseline nghiệp vụ**: cuộc gọi hotline về nội quy/phí, mức hài lòng, tỷ lệ knowledge_gap được xử lý (Q9) | E1, E3, E4 |

### 1.2 Công cụ, người dùng, vai và mục tiêu công việc

| Mục | Nội dung |
|---|---|
| **Công cụ AI (1)** | Chatbot SC-19, chỉ xét chức năng **hỏi đáp nội quy / thủ tục / phí có trích dẫn**: RAG trên kho tài liệu của BQL, hiện gồm 26 tài liệu, 202 đoạn (E2) |
| **Ngoài phạm vi công cụ** | Đặt tiện ích, báo hỏng, Digital Twin |
| **Nhóm người dùng chính (1)** | Cư dân Vinhomes Ocean Park 1 hỏi về nội quy và phí |
| **Người quyết định** | Trưởng BQL |
| **Người giữ dữ liệu (data owner)** | Hiện là **nhóm dự án**; phía BQL chưa có ai, đây là khoảng trống |
| **Người nhận ca chuyển cấp** | Nhân viên BQL qua hotline 1900 232389 (nhánh 4) |
| **Mục tiêu công việc** | **Cư dân có câu trả lời đúng quy định hiện hành mà không phải gọi BQL.** Mục tiêu không phải "cư dân dùng chatbot nhiều hơn" |
| **Ca được coi là xong** | Cư dân nhận câu trả lời dẫn từ tài liệu **BQL đã duyệt và còn hiệu lực**. Với câu hỏi chưa có tài liệu, ca xong khi BQL đã trả lời câu hỏi đó và nội dung được bổ sung vào kho, để lần sau agent trả lời được |

### 1.3 Workflow trong phạm vi (W1–W3)

| Trường | **W1 · Cư dân hỏi nội quy/phí → nhận câu trả lời có trích dẫn** | **W2 · Câu hỏi chưa có tài liệu → agent báo "chưa có" + hotline → ghi knowledge_gap** | **W3 · BQL bổ sung/cập nhật tài liệu tri thức** |
|---|---|---|---|
| **Điểm bắt đầu** | Cư dân gửi 1 tin nhắn hỏi về nội quy, thủ tục hoặc phí. Agent nhận đầu tiên | Tại W1, agent không tìm được đoạn tài liệu làm căn cứ cho câu hỏi | Có quy định mới hoặc thay đổi, hoặc có câu hỏi mà kho chưa có (knowledge_gap) |
| **Đầu vào** | Nội dung câu hỏi; kho 26 tài liệu / 202 đoạn | Câu hỏi của cư dân; kết quả tìm tài liệu không có căn cứ | Văn bản quy định hoặc thông báo của BQL; danh sách knowledge_gap |
| **Các bước hiện tại (AS-IS)** | (1) Agent tìm đoạn liên quan trong kho (RAG). (2) Agent soạn câu trả lời kèm trích dẫn nguồn. (3) Gửi cho cư dân. Không có người tham gia | (1) Agent trả "chưa có thông tin" + hotline 1900 232389 (nhánh 4), không bịa. (2) Hệ thống ghi một bản ghi knowledge_gap. (3) Muốn có câu trả lời, cư dân phải tự gọi hotline; nhân viên BQL trả lời qua điện thoại, ngoài hệ thống. (4) **Không ai nhận bản ghi knowledge_gap** | **Chưa vận hành.** 26 tài liệu hiện có do nhóm tự soạn làm mẫu (A7). Không có người BQL duyệt, không có lịch rà soát, không có quy trình nạp tài liệu mới |
| **Đầu ra và điểm kết thúc** | Cư dân nhận câu trả lời có trích dẫn. Ca kết thúc khi câu trả lời được gửi đi | Phiên chat **kết thúc ở câu hotline**, và knowledge_gap nằm lại trong bảng, không có trạng thái xử lý. Chỗ này là **bước bị vướng** | (Mục tiêu) Tài liệu được duyệt, có ngày hiệu lực, được nạp vào kho. Ca kết thúc khi agent trả lời được câu hỏi tương ứng |
| **Ngoài phạm vi** | Đặt tiện ích, báo hỏng, Digital Twin; tin khẩn cấp (chuyển hotline ngay); chào hỏi, tin trống | Lỗi hệ thống ("tạm chưa phục vụ", 2/281 ở E3) thuộc đường lui kỹ thuật, theo dõi riêng, không tính là "chưa có tài liệu" | Soạn hoặc ban hành quy định mới (thẩm quyền của BQL, ngoài lab); tài liệu cho Digital Twin hoặc tiện ích |

Ba workflow có tuyến xử lý riêng: W1 do agent xử lý trọn. W2 là ngoại lệ cần chuyển cho người. W3 là vòng của BQL nhằm giảm số ca phải đi vào W2.

### 1.4 Triệu chứng và đơn vị quan sát

**Triệu chứng.** Cư dân Ocean Park 1 hỏi về nội quy hoặc phí mà kho chưa có tài liệu. Ở **bước cuối của W2**, phiên chat kết thúc bằng câu "chưa có thông tin" + hotline, nên cư dân **vẫn phải gọi BQL như trước khi có chatbot**. Bản ghi **knowledge_gap được tạo nhưng không ai trong BQL nhận hay xử lý**.

| Dấu hiệu | Đã quan sát được | Cách đo tiếp |
|---|---|---|
| Lượt câu hỏi kết thúc bằng "chưa có thông tin" + hotline | 4/4 câu nhóm "tài liệu không có" trong eval (E1). Đợt test thủ công có 3 chủ đề chưa có tài liệu: nuôi chó trong căn hộ, vị trí bể bơi, quy định lên sân thượng (E2) | Tỷ lệ trên production: **Chưa đo**. Lấy từ bảng `conversation_messages` (xem M2) |
| knowledge_gap không được xử lý | 3 chủ đề kể trên được ghi vào knowledge_gap; chưa có người hay quy trình nhận (E2, E4) | Số knowledge_gap đã được BQL xử lý: **Chưa đo**. Lấy từ bảng `knowledge_gap` và `scripts/knowledge_gaps.py --days 7` |
| Cư dân phải gọi hotline | Suy ra từ thiết kế W2: câu trả lời duy nhất cư dân nhận được là số hotline | Số cuộc gọi hotline về nội quy/phí trước và sau: **Chưa đo**. Cần BQL cung cấp (xem M4) |

**Đơn vị quan sát:** **1 lượt câu hỏi của cư dân**, tức 1 tin nhắn có ý định hỏi thông tin về nội quy, thủ tục hoặc phí.

**Quy tắc đưa vào / loại ra:**
- **Đưa vào:** tin nhắn hỏi thông tin về nội quy, thủ tục hoặc phí của Ocean Park 1.
- **Loại ra:** tin trống; chào hỏi hoặc cảm ơn; yêu cầu ngoài phạm vi (đặt tiện ích, báo hỏng, Digital Twin); tin khẩn cấp.
- **Tách riêng, không gộp:** lượt bị lỗi hệ thống ("tạm chưa phục vụ") được đếm ở nhóm lỗi kỹ thuật, không tính là "chưa có thông tin", để lỗi hạ tầng không lẫn vào lỗi thiếu tài liệu.
- **Không tính trùng (quy tắc nhóm đặt):** cư dân hỏi lại cùng một ý trong cùng một phiên thì chỉ tính 1 lượt. Với knowledge_gap, đơn vị đếm workflow là **1 chủ đề thiếu**; nhiều bản ghi cùng chủ đề được gộp thành 1 phiếu khi đếm M3.
- **Kỳ quan sát:** theo tuần (7 ngày), cùng định nghĩa trước và sau can thiệp.
