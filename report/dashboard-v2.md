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

---

## 2. Chẩn đoán

### 2.1 Quét năm vùng

| Vùng | Tín hiệu đã thấy (nguồn) | Điều chưa biết | Nhãn |
|---|---|---|---|
| **Sẵn sàng** | Tài liệu quy định do nhóm tự soạn làm mẫu (E4, A7). Người giữ dữ liệu là nhóm, phía BQL chưa có ai. Chưa chạy với BQL thật (E4). Chưa có baseline nghiệp vụ (E4, Q9) | BQL đang lưu quy định chính thức ở dạng nào, ai có thẩm quyền ban hành hoặc sửa, quy định đổi thường xuyên đến mức nào | **Có tín hiệu** |
| **Workflow** | W2 kết thúc ở hotline (E1: 4/4). Đợt test có 3 chủ đề knowledge_gap nhưng không có người nhận (E2). W3 chưa vận hành (E4). BQL nằm ngoài vòng xử lý của agent: ca thiếu tài liệu đi qua điện thoại, không quay về kho | Nhân viên hotline đang trả lời câu hỏi nội quy/phí ra sao, có ghi lại hay không, mất bao lâu | **Có tín hiệu** |
| **Con người** | 8/8 ca test thủ công chạy được trên app thật (E2, mẫu nhỏ). Như vậy mới biết agent *dùng được* trong ca test, chưa nói gì về thái độ hay thói quen | **Chưa phỏng vấn nhân viên BQL.** Chưa biết cư dân có quay lại dùng không và có tin câu trả lời không | **Chưa đủ dữ liệu** |
| **Tin cậy** | Phía agent: trích dẫn đúng nguồn 56/56; không bịa ở ca thiếu tài liệu 4/4; LLM chấm "không bịa và đúng trọng tâm" 135/151 (89%), tức 16/151 câu chưa đạt; đoạn đúng trong 5 đoạn đầu 95% (57 câu), MRR 0,87 (E1). Khi lỗi có đường lui "tạm chưa phục vụ" + hotline (E3: 2/281). **Nhưng** câu trả lời chỉ đúng theo **tài liệu tự soạn**; chưa ai đối chiếu với quy định thật nên chưa chắc đúng quy định hiện hành | Có bao nhiêu trong 26 tài liệu khớp với quy định thật. Cư dân có kênh báo "trả lời sai" không, và báo thì ai nhận | **Có tín hiệu** |
| **Đo lường** | Chỉ có số kỹ thuật và lượt dùng: eval (E1); độ trễ p50 4,4 giây, p95 10,5 giây; 99,91% request không lỗi 5xx; 281 lượt chat trong 7 ngày (E3, tầng Sử dụng) | **Chưa đo:** tỷ lệ lượt câu hỏi rơi vào "chưa có thông tin"; số knowledge_gap BQL đã xử lý; cuộc gọi hotline về nội quy/phí trước và sau; cư dân có quay lại không | **Có tín hiệu** (thiếu đo lường nghiệp vụ) |

**Chọn vùng xử lý:** **Sẵn sàng** và **Workflow**, vì hai vùng này giải thích trực tiếp vì sao W2 dừng ở hotline.
- **Tin cậy** là hệ quả của Sẵn sàng: nguồn chưa được duyệt thì không xác nhận được câu trả lời đúng. Vùng này được xử lý qua A1 và kiểm soát ở mục 3.
- **Đo lường** được xử lý ở Khối B bằng cách đặt baseline.
- **Con người** chưa đủ dữ liệu nên chưa chọn làm nguyên nhân. Mục 2.4 giải thích vì sao.

### 2.2 Tách triệu chứng khỏi diễn giải

- **Triệu chứng (quan sát được):** ở W2, lượt câu hỏi không có tài liệu kết thúc bằng câu "chưa có thông tin" + hotline. knowledge_gap được ghi nhưng không có người hay trạng thái xử lý.
- **Không phải triệu chứng (là giả thuyết phải kiểm):** "cư dân không thích chatbot", "BQL không quan tâm", "AI chưa đủ thông minh".

### 2.3 Nguyên nhân gốc

#### A1 · Sẵn sàng: kho tri thức không có owner phía BQL và không có lịch cập nhật

| Mục | Nội dung |
|---|---|
| **Phát biểu** | 26 tài liệu (202 đoạn) do nhóm tự soạn, chưa có ai phía BQL chịu trách nhiệm duyệt, gắn ngày hiệu lực hay cập nhật. Vì vậy không có ai **có thẩm quyền** bổ sung tài liệu khi thiếu, và "đúng" chỉ có nghĩa là đúng theo bản tự soạn |
| **Bằng chứng** | E4: tài liệu tự soạn làm mẫu đến khi có dữ liệu thật (A7); chưa chạy với BQL thật. Theo phân vai ở mục 1.2, người giữ dữ liệu là nhóm. E2: kho 26 tài liệu / 202 đoạn; W3 chưa vận hành |
| **Giải thích triệu chứng** | Muốn câu hỏi ở W2 có câu trả lời vào lần sau thì kho phải có tài liệu mới. Khi không ai có quyền viết hoặc duyệt tài liệu đó, ca thiếu sẽ mãi đi ra hotline. Cũng vì vậy W1 chưa thể khẳng định "đúng quy định hiện hành" |
| **Phạm vi** | Toàn bộ kho tài liệu của chức năng hỏi đáp Ocean Park 1 (ảnh hưởng cả W1 và W3) |
| **Hạn chế** | Chưa biết có bao nhiêu tài liệu tự soạn lệch với quy định thật: **Chưa đo**, sẽ đo khi BQL duyệt (Gate 1). Chưa hỏi BQL về nguồn văn bản chính thức |
| **Cách giải thích khác đã xét** | (a) *Tìm tài liệu kém nên agent không thấy tài liệu dù có:* **loại phần lớn**, vì đoạn đúng nằm trong 5 đoạn đầu ở 95% câu (57 câu), MRR 0,87, và cả 3 chủ đề trong đợt test đều là chủ đề kho thật sự chưa có tài liệu (E1, E2). Hạn chế: đây là số trên bộ mẫu. (b) *Agent quá thận trọng, từ chối cả khi có tài liệu:* **chưa loại hẳn trên production.** Eval đạt 150/151, nhưng cần rà một mẫu lượt "chưa có thông tin" thật (cách đo ở M2). (c) *Lỗi hệ thống:* **loại**, vì chỉ 2/281 lượt rơi vào "tạm chưa phục vụ" và 99,91% request không lỗi 5xx (E3) |

#### A2 · Workflow: knowledge_gap không được bàn giao sang BQL

| Mục | Nội dung |
|---|---|
| **Phát biểu** | Khi agent ghi một knowledge_gap, bản ghi đó không thành việc của ai: không có người nhận, không có hạn phản hồi, không có đường đưa câu trả lời của BQL quay về kho. Ca thiếu tài liệu đi qua hotline (điện thoại, ngoài hệ thống) và **không để lại dấu vết trong kho** |
| **Bằng chứng** | E2: 3 chủ đề (nuôi chó trong căn hộ, vị trí bể bơi, quy định lên sân thượng) được ghi qua knowledge_gap và chưa có người xử lý. E1: 4/4 ca thiếu tài liệu kết thúc bằng hotline. Số knowledge_gap đã được xử lý: **Chưa đo**, vì chưa có trường hoặc người cập nhật trạng thái |
| **Giải thích triệu chứng** | Agent đã làm đúng phần việc của nó: không bịa, báo hotline và ghi gap. Mạch bị đứt **sau** điểm này: nhân viên BQL trả lời cư dân qua điện thoại nhưng câu trả lời không quay về kho. Vì vậy cùng chủ đề đó vẫn rơi vào W2 ở lần hỏi sau. Đây là suy luận từ thiết kế, sẽ kiểm bằng M2 theo chủ đề |
| **Khác A1 thế nào** | A1 nói về việc **không ai có quyền với nội dung kho**. A2 nói về việc **không có đường đi cho từng ca thiếu**. Có owner mà không có bàn giao thì gap vẫn nằm im trong bảng. Có bàn giao mà không có owner thì không ai duyệt được tài liệu bổ sung. Phải sửa cả hai |
| **Phạm vi** | Ranh giới giữa W2 và W3 |
| **Hạn chế** | Chưa quan sát cách nhân viên hotline đang xử lý. Mẫu gap mới có 3 chủ đề từ đợt test |
| **Cách giải thích khác đã xét** | (a) *BQL không muốn tham gia:* **chưa đủ dữ liệu**, vì chưa hỏi BQL. Giữ lại như giả thuyết; kiểm bằng buổi làm việc với Trưởng BQL trong 0–30 ngày (Gate 1). (b) *Cư dân không chịu gọi hotline:* không giải thích được việc gap bị bỏ lửng, vì gap có xử lý hay không không phụ thuộc vào cư dân |

### 2.4 Framework: chọn theo câu hỏi cần giải và kết quả làm đổi thiết kế

#### Readiness Check (khung của khóa học) cho A1: *đủ điều kiện pilot chưa?*

| Tiêu chí | Đạt / Chưa đạt | Căn cứ |
|---|---|---|
| **1 · Mục tiêu** (use case rõ, vấn đề đo được) | **Đạt** | Use case hẹp: hỏi đáp nội quy/phí có trích dẫn, có đơn vị quan sát, quy tắc loại trừ (mục 1.4) và dữ liệu để đo (`conversation_messages`, `knowledge_gap`). Baseline nghiệp vụ chưa có nhưng đo được trong 0–30 ngày |
| **2 · Điều kiện nền** (dữ liệu hợp lệ, quyền, người vận hành) | **Chưa đạt, sửa được trong phạm vi nhỏ** | Tài liệu tự soạn, chưa được BQL duyệt, không có data owner (E4). Cách sửa: BQL cử 1 data owner và duyệt 26 tài liệu hiện có. Khối lượng này nằm trong một kho nhỏ |
| **3 · Khả năng duy trì** (người vận hành lâu dài, vòng cập nhật, đo được giá trị) | **Chưa đạt, sửa được trong phạm vi nhỏ** | Không có lịch rà soát, không có người nhận knowledge_gap, không có baseline nghiệp vụ (E4, Q9). Cách sửa: lịch rà soát, hàng đợi phiếu gap, đo M2–M4 |

**Kết luận theo quy tắc của khung:** tiêu chí 1 đạt; tiêu chí 2 và 3 thiếu nhưng sửa được trong phạm vi nhỏ. Vậy kết luận là **Pilot trong phạm vi nhỏ** (chức năng hỏi đáp, Ocean Park 1). **Chưa scale.** Không dừng vì use case rõ và rủi ro kiểm soát được.

**Readiness Check làm đổi thiết kế ở 3 điểm:**
1. **Đổi định nghĩa "đúng":** "trích dẫn đúng nguồn" (56/56) được chuyển thành "trích dẫn tài liệu **BQL đã duyệt và còn hiệu lực**". Đây là định nghĩa của M1.
2. **Đặt điều kiện nền thành Gate 1:** chưa có data owner và tài liệu đã duyệt thì không bắt đầu đo pilot.
3. **Khóa phạm vi:** không mở sang đặt tiện ích, báo hỏng hay Digital Twin cho đến khi qua Gate 3.

#### Mollick (Just Me / Delegated / Automated) cho A2: *bước nào AI làm, bước nào người phải giữ?*

| WF | Bước | AS-IS (thực tế) | TO-BE (đề xuất) | Ranh giới, tiêu chí, đường lui |
|---|---|---|---|---|
| W1 | Tìm đoạn và soạn trả lời có trích dẫn | Automated, nhưng trên nguồn **chưa duyệt** | **Automated, có điều kiện** | Agent chỉ được trả lời từ tài liệu đã duyệt và còn hiệu lực. Không có căn cứ thì chuyển sang W2. Nhóm dự án QA theo mẫu (mục 3) |
| W1 | Duyệt tài liệu nguồn | Không ai làm | **Just Me** (data owner BQL) | Agent không tự quyết nội dung quy định |
| W2 | Nhận diện "không có căn cứ", báo hotline, ghi gap | Automated | **Automated** | Rủi ro thấp; đã kiểm 4/4 ca không bịa (E1) |
| W2 | **Trả lời câu hỏi không có nguồn** | **Ngầm giao cho "không ai"**: gap nằm im, cư dân tự gọi hotline | **Just Me** (nhân viên BQL nhận phiếu) | Agent **không** suy luận quy định cho ca thiếu nguồn. Câu trả lời thuộc thẩm quyền BQL |
| W2 | Gộp các gap cùng chủ đề thành 1 phiếu | Không có | **Delegated** (hệ thống gộp, nhân viên BQL xác nhận) | Gộp sai thì nhân viên BQL tách lại phiếu |
| W3 | Soạn nháp tài liệu bổ sung từ câu trả lời của BQL | Nhóm tự soạn, không ai duyệt | **Delegated** (nhóm hoặc AI soạn nháp, data owner duyệt) | Nháp tách rõ khỏi phê duyệt; chưa duyệt thì không nạp vào kho |
| W3 | Duyệt, gắn ngày hiệu lực, lên lịch rà soát | Không có | **Just Me** (data owner BQL) | Chỉ data owner được đánh dấu "đã duyệt" |
| W3 | Nạp tài liệu đã duyệt vào kho (index) | Nhóm làm thủ công | **Automated** sau khi có cờ "đã duyệt" | Nạp lỗi thì gỡ phiên bản mới và giữ bản trước |

**Mollick làm đổi thiết kế ở chỗ:** bảng cho thấy bước "trả lời câu hỏi không có nguồn" đang không thuộc Just Me, Delegated hay Automated. Bước này rơi vào khoảng trống không ai giữ, và đó chính là nơi triệu chứng xảy ra. Vì vậy can thiệp chính của A2 là **gán bước này cho một người BQL có tên**: mỗi gap trở thành phiếu có người nhận và hạn phản hồi. Bảng cũng cho thấy W3 chưa có bước Just Me nào, nên phải bổ sung bước duyệt của data owner. Ở đây A1 và A2 gặp nhau.

**Ranh giới trách nhiệm chốt:** agent chỉ soạn câu trả lời từ tài liệu đã được BQL duyệt. BQL giữ quyền duyệt tài liệu và quyền trả lời mọi ca không có nguồn.

#### Vì sao không dùng ADKAR

ADKAR dùng khi **người dùng không đổi hoặc không giữ được hành vi**. Hiện chưa có bằng chứng phía người dùng: chưa phỏng vấn cư dân hay nhân viên BQL, chưa đo việc cư dân có quay lại (vùng Con người: Chưa đủ dữ liệu). Triệu chứng cũng không nằm ở hành vi cư dân: cư dân *đã hỏi*, và mạch đứt ở phía BQL sau khi gap được ghi. Chấm ADKAR lúc này là đoán. **Điều kiện xem lại:** nếu sau Gate 1 dữ liệu cho thấy cư dân bỏ dùng (tỷ lệ quay lại thấp), hoặc phỏng vấn nhân viên BQL cho thấy họ không muốn hay không làm được bước nhận phiếu, thì mới chấm ADKAR cho đúng nhóm đó.
