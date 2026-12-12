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

---

## 3. Thiết kế can thiệp

**Vai dùng trong mục này.**
- **Trưởng BQL:** người quyết định.
- **Data owner BQL:** do Trưởng BQL cử; duyệt tài liệu.
- **Nhân viên hàng đợi BQL:** do Trưởng BQL chỉ định; nhận phiếu câu hỏi.
- **Nhân viên hotline BQL:** nhánh 4.
- **Nhóm dự án:** Sơn phụ trách đo lường; Việt Anh phụ trách workflow, cấu hình và QA.

Hai vai data owner và nhân viên hàng đợi **hiện chưa có người**. Cử được người là điều kiện của Gate 1.

### 3.1 Nối nguyên nhân với thay đổi

| Nguyên nhân | Can thiệp chính | Bước thay đổi | Ai thực hiện | Hoàn thành khi | Chỉ số phản ánh |
|---|---|---|---|---|---|
| **A1** · kho không owner, không lịch cập nhật | **I1 · Cử data owner và duyệt kho.** Trưởng BQL cử 1 data owner. Data owner duyệt từng tài liệu trong 26 tài liệu hiện có, đánh dấu *giữ / sửa / loại*. Mỗi tài liệu được giữ gắn **ngày hiệu lực** và **ngày rà soát kế tiếp**. Lịch rà soát cố định hàng tháng, rà thêm khi BQL ra thông báo mới. Hệ thống **chỉ nạp vào kho tìm kiếm những tài liệu có cờ "đã duyệt" và còn hiệu lực** | W1 (nguồn trả lời), W3 (duyệt, nạp) | Trưởng BQL cử người; data owner duyệt; Việt Anh bật cờ duyệt và bộ lọc khi nạp kho | 26/26 tài liệu có trạng thái và ngày hiệu lực; lịch rà soát được ghi; M1 = 100% | M1, M5 |
| **A2** · knowledge_gap không được bàn giao | **I2 · Đưa knowledge_gap vào hàng đợi BQL** (PRD US-11). Mỗi chủ đề gap thành 1 phiếu "câu hỏi" trong hàng đợi của BQL, có **người nhận có tên**, **hạn phản hồi 3 ngày làm việc** và trạng thái *mới / đã phản hồi / đã thành tài liệu / đóng*. Nhân viên hàng đợi BQL trả lời vào phiếu. Data owner chuyển câu trả lời thành tài liệu đã duyệt. Tài liệu được nạp vào kho để agent trả lời được ở lần hỏi sau | W2 (sau bước ghi gap), W3 (đầu vào) | Việt Anh dựng hàng đợi; nhân viên hàng đợi BQL phản hồi; data owner duyệt | 3 chủ đề tồn từ đợt test (nuôi chó, bể bơi, sân thượng) đi hết vòng; phiếu mới có người nhận trong ngày | M2, M3, M4, M6 |
| (hỗ trợ, không phải giải pháp chính) | **Đổi câu trả lời W2.** Agent nói: "Chưa có thông tin trong tài liệu của BQL. Câu hỏi đã được chuyển BQL bổ sung. Cần gấp, vui lòng gọi 1900 232389 (nhánh 4)." Agent không hứa thời hạn với cư dân | W2 | Việt Anh | Câu mới xuất hiện trong ca test W2 | M2 |

### 3.2 AS-IS / TO-BE theo cùng đơn vị (1 lượt câu hỏi), giữ nguyên điểm bắt đầu và kết thúc

**W1 · Cư dân hỏi nội quy/phí → nhận câu trả lời có trích dẫn**

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Cư dân gửi câu hỏi; ca kết thúc khi câu trả lời có trích dẫn được gửi | **Giữ nguyên.** Tiêu chuẩn hoàn thành chặt hơn: trích dẫn phải trỏ tới tài liệu **đã duyệt và còn hiệu lực** |
| Từng bước | Agent tìm đoạn trong 26 tài liệu tự soạn, soạn trả lời và trích dẫn. Không ai duyệt nguồn | (1) Agent chỉ tìm trong kho đã duyệt. (2) Soạn trả lời có trích dẫn, ghi kèm ngày hiệu lực của tài liệu. (3) Không có đoạn làm căn cứ thì chuyển sang W2. **Data owner** quyết định nội dung nguồn. Agent không quyết định nội dung quy định |
| Bàn giao | Không có | Không có ở ca chuẩn. Ca không đủ căn cứ chuyển sang W2. Ca khẩn cấp chuyển hotline ngay |
| Đường lui | Agent lỗi thì trả "tạm chưa phục vụ" + hotline | Giữ đường lui đó, thêm form `/requests/new` (đã có). Tài liệu bị đánh dấu sai thì bị gỡ khỏi kho, chủ đề đó đi theo W2 cho đến khi sửa xong |

**W2 · Câu hỏi chưa có tài liệu → agent báo "chưa có" + hotline → ghi knowledge_gap**

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Bắt đầu khi agent không tìm được căn cứ. Phiên chat kết thúc ở câu hotline; gap nằm im trong bảng | **Giữ điểm bắt đầu.** Để đo được trước/sau, **phần phiên chat vẫn kết thúc ở cùng mốc** (câu trả lời W2). Thêm mốc kết thúc **của phiếu**: phiếu đóng khi chủ đề đã có tài liệu đã duyệt (hoặc BQL quyết định không bổ sung và ghi lý do) |
| Từng bước | (1) Agent báo chưa có + hotline. (2) Ghi gap. (3) Cư dân tự gọi; nhân viên hotline trả lời qua điện thoại. (4) Không ai nhận gap | (1) Agent báo chưa có + đã chuyển BQL + hotline. (2) Ghi gap; hệ thống gộp theo chủ đề thành phiếu. (3) **Nhân viên hàng đợi BQL** nhận phiếu, trả lời vào phiếu trong 3 ngày làm việc (Just Me). (4) Chuyển phiếu sang data owner ở W3. Cư dân cần gấp vẫn gọi hotline như cũ |
| Bàn giao | Không có (đứt) | H1 và H2 ở mục 3.3 |
| Đường lui | Hotline | Hotline + form `/requests/new`. Phiếu quá hạn được báo lên Trưởng BQL (H1) |

**W3 · BQL bổ sung/cập nhật tài liệu tri thức**

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu / kết thúc | Chưa vận hành; nhóm tự soạn | Bắt đầu khi (a) có phiếu đã phản hồi từ W2, (b) BQL có thông báo hoặc quy định mới, hoặc (c) tài liệu đến ngày rà soát. Kết thúc khi tài liệu đã duyệt được nạp vào kho và **agent trả lời đúng câu hỏi gốc trong ca kiểm tra lại** |
| Từng bước | Nhóm soạn và nạp, không ai duyệt | (1) Nhóm dự án hoặc AI soạn nháp từ câu trả lời của BQL (Delegated). (2) **Data owner duyệt**, gắn ngày hiệu lực và ngày rà soát (Just Me). (3) Hệ thống nạp tài liệu có cờ duyệt (Automated). (4) Việt Anh chạy lại câu hỏi gốc để xác nhận |
| Bàn giao | Không có | H2 và H3 ở mục 3.3 |
| Đường lui | — | Nạp lỗi thì gỡ bản mới và giữ bản trước. Data owner vắng thì Trưởng BQL duyệt thay. Chưa duyệt thì chủ đề vẫn đi theo W2 (không bao giờ nạp bản nháp) |

### 3.3 Bàn giao

| Mã | Điều kiện kích hoạt | Người chuyển | **Người nhận** | Thông tin tối thiểu | Hạn | Quá hạn thì sao |
|---|---|---|---|---|---|---|
| **H1** · W2 → BQL | Agent trả "chưa có thông tin" cho một lượt câu hỏi hợp lệ | Agent (tạo phiếu tự động) | **Nhân viên hàng đợi BQL** | Nội dung câu hỏi **đã bỏ định danh** (không tên, không số căn, không số điện thoại); chủ đề; thời điểm; số lượt cùng chủ đề; các đoạn gần nhất agent tìm được | Nhận trong ngày làm việc; phản hồi ≤ 3 ngày làm việc | Hệ thống nhắc ở ngày 3. Quá 5 ngày làm việc thì phiếu vào báo cáo tuần gửi Trưởng BQL, và Trưởng BQL phân lại người trong 1 ngày làm việc. Tính là ca trượt hạn ở M3 |
| **H2** · Phiếu đã phản hồi → tài liệu | Nhân viên hàng đợi đã ghi câu trả lời vào phiếu | Nhân viên hàng đợi BQL | **Data owner BQL** | Câu trả lời; văn bản căn cứ của BQL nếu có; đề xuất bổ sung vào tài liệu nào | Duyệt ≤ 10 ngày làm việc kể từ khi phiếu mở | Đưa vào lịch rà soát tháng; báo Trưởng BQL. Tính là chưa đạt ở M6 |
| **H3** · Tài liệu đã duyệt → kho | Data owner bật cờ "đã duyệt" và ghi ngày hiệu lực | Data owner | **Nhóm dự án (Việt Anh)**, sau này là người vận hành do BQL chỉ định | Tài liệu, ngày hiệu lực, ngày rà soát, phiếu liên quan | Nạp ≤ 1 ngày làm việc | Báo data owner; chủ đề vẫn đi theo W2 |
| **H4** · Agent lỗi hoặc không truy cập được | Lỗi hệ thống hoặc hết thời gian chờ | Agent | Cư dân được hướng sang **nhân viên hotline BQL** hoặc form `/requests/new` | Câu "tạm chưa phục vụ" + hotline + đường dẫn form | Ngay lúc lỗi | Nhóm dự án kiểm tra log lỗi trong ngày (log tổng hợp, không chép log thô vào repo) |
| **H5** · Báo câu trả lời sai | Cư dân hoặc nhân viên BQL báo sai qua hotline hoặc form `/requests/new` | Nhân viên hotline hoặc hàng đợi BQL | **Data owner BQL** | Chủ đề, tài liệu được trích dẫn, nội dung sai (đã bỏ định danh) | Xử lý ≤ 2 ngày làm việc; nếu có nguy cơ gây hại thì **gỡ tài liệu ngay trong ngày** | Báo Trưởng BQL; áp dụng luật DỪNG ở mục 6 |

### 3.4 Kiểm soát ở ba thời điểm

| Thời điểm | Cơ chế | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| **Trước khi AI xử lý** | Chỉ nạp vào kho tài liệu có cờ "đã duyệt" và ngày hiệu lực còn hạn. Tài liệu quá ngày rà soát sẽ được cảnh báo cho data owner, và bị gỡ nếu quá hạn 10 ngày làm việc. Agent chỉ đọc kho, không đọc dữ liệu cá nhân cư dân. Tin khẩn cấp và tin ngoài phạm vi chuyển đi ngay | Data owner BQL (nội dung); Việt Anh (bộ lọc) | **M1**; số tài liệu quá hạn rà soát |
| **Khi có đầu ra AI** | Câu trả lời bắt buộc có trích dẫn. **Không có đoạn làm căn cứ thì không trả lời nội dung mà chuyển sang W2.** Câu nghe hợp lý nhưng không có nguồn sẽ bị chặn, không đi tiếp | Việt Anh | **M2** (kèm rà mẫu lượt "chưa có" để bắt lỗi agent quá thận trọng); M1 |
| **Sau khi dùng đầu ra** | QA mẫu hàng tuần do data owner chấm. Có kênh báo sai H5. Một tài liệu bị báo sai từ 2 lần trở lên thì bị gỡ khỏi kho, chủ đề đó đi theo W2 cho đến khi sửa xong | Data owner BQL; Sơn tổng hợp | **M5**; số sự cố (mục 6) |

### 3.5 Lộ trình 30–60–90 ngày (mốc triển khai đề xuất, tính từ ngày Trưởng BQL đồng ý pilot)

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu xem | **Điều kiện qua Gate** | Nếu không qua |
|---|---|---|---|---|---|
| **0–30 · Gate 1: nền và baseline** | Buổi làm việc với Trưởng BQL (kiểm cả giả thuyết "BQL không muốn tham gia"). Cử data owner và nhân viên hàng đợi. Duyệt 26 tài liệu. Bật cờ duyệt và bộ lọc khi nạp kho. Dựng hàng đợi phiếu (US-11). Đo baseline M2 (2 tuần) và M4 (2 tuần). Đưa 3 chủ đề tồn đi hết vòng | Trưởng BQL; data owner; Sơn (baseline); Việt Anh (hàng đợi, bộ lọc) | `conversation_messages`, `knowledge_gap`, `scripts/knowledge_gaps.py --days 7`, sổ hotline có gắn nhãn | Có data owner và nhân viên hàng đợi có tên. 26/26 tài liệu có trạng thái. M1 = 100%. **Baseline M2 và M4 đã có số.** Không có sự cố DỪNG | Không cử được data owner: **DỪNG trả lời nội dung**, agent chỉ báo hotline + form, báo cáo Trưởng BQL và không chuyển chặng. Thiếu baseline: kéo dài chặng thêm 2 tuần, **SỬA** cách đo |
| **31–60 · Gate 2: chất lượng và hành vi BQL** | Vận hành hàng đợi. QA mẫu hàng tuần (M5). Đo M3, M6. Sửa điểm vướng. Phỏng vấn ngắn nhân viên hàng đợi về khó khăn khi nhận phiếu (ghi theo vai, không ghi tên) | Nhân viên hàng đợi; data owner; Việt Anh (QA); Sơn (tổng hợp tuần) | Phiếu hàng đợi, bảng QA, `knowledge_gap` | M5 ≥ 95% ở tuần cuối và không tuần nào < 90%. M3 ≥ 80%. Không có sự cố DỪNG | M5 < 90%: gỡ chủ đề lỗi, **SỬA** tài liệu, giữ pilot. M3 < 80%: Trưởng BQL phân thêm người hoặc đổi người, **SỬA**, đo lại 2 tuần. Có sự cố: **DỪNG** theo mục 6 |
| **61–90 · Gate 3: giá trị và duy trì** | So M2 và M4 với baseline. Chạy hết 1 chu kỳ rà soát tháng. Chốt người vận hành lâu dài phía BQL (thay vai của nhóm dự án ở H3). Ghi rủi ro trước khi mở rộng | Trưởng BQL (quyết định); data owner; Sơn (báo cáo so sánh) | M1–M6 theo tuần, báo cáo so sánh trước/sau | M5 ≥ 95%, M3 ≥ 90%, M6 ≥ 80%. **M2 và M4 giảm so với baseline** (cùng định nghĩa ca, cùng kỳ 7 ngày). Có người vận hành phía BQL | Chất lượng đạt nhưng M2/M4 không giảm: **giữ pilot**, không mở rộng; tìm nguyên nhân phía người dùng (lúc này mới xét ADKAR cho cư dân). Chất lượng không đạt: quay lại chặng 31–60 |

### 3.6 Chạy thử ba ca qua TO-BE

| Ca | Diễn biến TO-BE | Ai xử lý | Chỗ phải bổ sung khi thử |
|---|---|---|---|
| **Ca chuẩn · hỏi quy định khu BBQ** (giờ, thủ tục, phí; *việc đặt chỗ là đặt tiện ích, ngoài phạm vi*) | Agent tìm thấy tài liệu nội quy BBQ **đã duyệt, còn hiệu lực**, trả lời có trích dẫn kèm ngày hiệu lực. Nếu cư dân muốn đặt chỗ, agent chỉ hướng dẫn thủ tục, không đặt hộ. Ca kết thúc ở W1 | Agent; data owner chịu trách nhiệm nội dung | Cần kiểm khi duyệt ở Gate 1 xem kho có tài liệu BBQ không và nội dung có đúng không. **Chưa xác minh** |
| **Ca thiếu tài liệu · nuôi chó trong căn hộ** | Agent không có căn cứ, trả câu W2 mới + hotline (không bịa). H1 tạo phiếu, nhân viên hàng đợi trả lời ≤ 3 ngày làm việc. H2: data owner duyệt tài liệu ≤ 10 ngày làm việc. H3: nạp kho. Việt Anh chạy lại câu hỏi và agent trả lời có trích dẫn | Agent → nhân viên hàng đợi → data owner → Việt Anh | Quá hạn thì nhắc và báo Trưởng BQL. Nếu BQL quyết định không ban hành quy định, phiếu đóng với lý do, và agent trả "theo BQL, nội dung này cần liên hệ trực tiếp" (câu chữ do data owner duyệt) |
| **Ca AI trả sai nghe hợp lý** (vd agent trích một tài liệu về phí có trích dẫn hợp lệ nhưng quy định đã đổi, hoặc trích đúng tài liệu mà diễn giải sai) | **Trước:** ngày hiệu lực và lịch rà soát. Khi BQL ra thông báo mới, data owner đánh dấu hết hiệu lực thì tài liệu bị gỡ khỏi kho. **Sau:** cư dân hoặc nhân viên BQL báo sai (H5), data owner sửa ≤ 2 ngày làm việc. QA mẫu M5 bắt được lỗi diễn giải (eval tham khảo: 16/151 câu chưa đạt "không bịa và đúng trọng tâm" trên tài liệu tự soạn, E1). Sai gây hại hoặc có khiếu nại thì **DỪNG** theo mục 6 | Data owner; nhân viên hotline hoặc hàng đợi (nhận báo); Trưởng BQL (quyết định DỪNG) | Thử ca này cho thấy cần **kênh báo sai** (H5) và **quy tắc gỡ tài liệu**. Cả hai đã được thêm vào 3.3 và 3.4 |
