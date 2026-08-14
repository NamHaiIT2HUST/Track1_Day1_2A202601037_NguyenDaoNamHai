# Memo Teardown — NotebookLM (Google Labs → "Gemini Notebook" từ 7/2026)

**Nhóm:** Track 1 promax
**Thành viên:** Nguyễn Đào Nam Hải - 2A202601037

**Vì sao chọn sản phẩm này:** NotebookLM là sản phẩm AI có đủ lịch sử công khai, từ Project Tailwind (2023) đến Gemini Notebook (2026), để phân tích một chuỗi quyết định sản phẩm lớn. AI là core experience; JTBD cũng mở rộng rõ từ “giúp tôi hiểu những sources đã có” sang “giúp tôi giải quyết một information/research problem và tạo usable knowledge”.

---

## §1. Timeline các cập nhật lớn

| Thời điểm | Quyết định sản phẩm | Context lúc đó | Nguyên lý product được reveal | Nguồn |
|---|---|---|---|---|
| 12/7/2023 | Project Tailwind được đưa ra thị trường với tên **NotebookLM**, định vị là AI-first notebook grounded in tài liệu do user chọn | Chatbot tổng quát tối ưu cho câu trả lời mở, trong khi students, professors và knowledge workers gặp khó khi kết nối insight từ một corpus đã có | **Wedge bằng trust; định nghĩa lại “good AI”.** Với research, “tốt” không chỉ là fluent mà phải traceable về source | [Google — Introducing NotebookLM](https://blog.google/innovation-and-ai/technology/ai/notebooklm-google-ai/) |
| 11/9/2024 | Ra mắt **Audio Overviews**, chuyển corpus thành cuộc thảo luận giữa hai AI hosts | Source-grounded Q&A đã giải quyết việc hỏi tài liệu, nhưng vẫn yêu cầu user chủ động đọc hoặc chat; nhu cầu học khi di chuyển chưa được phục vụ | **x10 interaction model, không chỉ x10 feature.** Một corpus được tiêu thụ bằng một hành vi mới: nghe, tải xuống và học khi đang làm việc khác | [Google — Audio Overviews](https://blog.google/innovation-and-ai/products/notebooklm-audio-overviews/) |
| 13/12/2024 | Thiết kế lại thành ba không gian **Sources–Chat–Studio**, thêm Interactive Audio và ra mắt **NotebookLM Plus** cho power users, teams và enterprises | Audio Overviews đã tạo repeated use; Google ghi nhận hàng triệu users, hàng chục nghìn organizations và hơn 350 năm Audio Overviews được tạo | **Monetize sau khi validate core value; product architecture đi trước scale.** Sources là context, Chat là reasoning, Studio là output; tier trả phí bán limits, team workflow và protection | [Google — New interface & NotebookLM Plus](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-new-features-december-2024/) |
| 2/4/2025 | Ra mắt **Discover Sources**, để AI tìm, đánh giá sơ bộ và đề xuất nguồn web theo topic | Trước mốc này, user phải tự tìm và import toàn bộ sources; NotebookLM chỉ làm việc sau khi corpus đã được chuẩn bị | **Progressive delegation: assist → recommend.** Ranh giới công việc dịch từ “phân tích sources tôi mang tới” sang “giúp tôi hình thành corpus” | [Google — Discover Sources](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-discover-sources/) |
| 19/5/2025 | Ra mắt app iOS/Android với offline Audio, Join và share-to-NotebookLM từ app khác | Mobile là một trong những yêu cầu lặp lại nhiều nhất; workflow nghe và capture source xảy ra ngoài desktop | **Distribution follows validated behavior.** Mobile không tạo JTBD mới, nhưng giảm ma sát ở hai moment quan trọng: capture source và consume insight | [Google — NotebookLM mobile app](https://blog.google/innovation-and-ai/products/notebooklm-app/) |
| 29/7/2025 | Ra mắt **Video Overviews** và Studio mới cho phép tạo nhiều output cùng loại trong một notebook | Một representation không phù hợp với mọi learning goal, audience hoặc vai trò trong team | **One corpus → multiple value surfaces.** Context được tái sử dụng để tạo nhiều representation, làm một notebook hữu ích cho nhiều tình huống hơn | [Google — Video Overviews & Studio](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-video-overviews-studio-upgrades/) |
| 13/11/2025 | Ra mắt **Deep Research**, tự lập research plan, duyệt nhiều website và tạo source-grounded report | Discover Sources mới dừng ở recommendation; user vẫn phải ghép nguồn và thực hiện phần research phức tạp | **Progressive delegation: recommend → execute.** AI nhận một research question và sở hữu nhiều bước hơn của workflow, trong khi user giữ vai trò kiểm chứng | [Google — Deep Research](https://blog.google/innovation-and-ai/models-and-research/google-labs/notebooklm-deep-research-file-types/) |
| 16/7/2026 | Đổi tên thành **Gemini Notebook**, bổ sung secure cloud computer/code execution và đưa notebook context sang Gemini app, sau đó là Search | Grounding, output generation và web research ngày càng dễ xuất hiện trong general-purpose AI; lợi thế feature-level có nguy cơ bị hấp thụ | **Context as infrastructure + ecosystem leverage.** Moat dịch từ một feature sang corpus, artifacts và context có thể tái sử dụng xuyên nhiều bề mặt Google | [Google — Gemini Notebook](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/) |

### Câu hỏi phản biện: đâu là cột mốc nhóm đã cân nhắc rồi loại ra?

Nhóm đã cân nhắc nhưng loại khỏi timeline chính:

- Gỡ nhãn “experimental”: tín hiệu commitment đáng chú ý nhưng không làm đổi value proposition hoặc workflow rõ bằng Discover Sources.
- Mở rộng source types: website URL, Google Slides, YouTube URL, audio, Word và Sheets.
- Mở rộng Audio/Video Overviews sang nhiều ngôn ngữ và các cập nhật customization.
- Các feature học tập riêng lẻ như Flashcards, Quizzes và Learning Guide.
- Public/Featured Notebooks và các model upgrade phía sau sản phẩm.

### Vì sao chúng không đủ tư cách là “quyết định sản phẩm”?

Nhóm sử dụng ba tiêu chí để phân biệt một **product decision** với một **feature update**:

1. **Làm thay đổi đáng kể value proposition hoặc JTBD.** Hỗ trợ thêm YouTube URL chỉ mở rộng input, còn Audio Overviews thay đổi cách user nhận value: từ đọc/chat với tài liệu sang tiêu thụ knowledge dưới dạng hội thoại audio.
2. **Làm thay đổi một phần đáng kể trong workflow của user.** Flashcards hay Quizzes tạo thêm output trong workflow hiện hữu; Deep Research thay đổi workflow từ `User tự tìm nguồn → import → NotebookLM phân tích` thành `User đưa research question → AI tự tìm nguồn → đánh giá/tổng hợp → user kiểm chứng`. Ranh giới công việc giữa user và AI đã thay đổi.
3. **Thể hiện strategic direction có thể giải thích các quyết định tiếp theo.** Audio Overviews, Sources–Chat–Studio, Discover Sources, Deep Research và Gemini Notebook lần lượt cho thấy các directional bet về interaction model, product architecture, progressive delegation và context moat.

> **Câu hỏi chốt:** Sau quyết định này, value proposition, user workflow, target segment hoặc strategic direction của NotebookLM có thay đổi đáng kể không?

Nếu câu trả lời là không, nhóm xem đó là một feature/capability update và gộp nó vào context của một milestone lớn hơn. Engineering effort có thể rất lớn nhưng chưa chắc tạo thành một product decision lớn.

---

## §2. Tệp user & JTBD

Đây là **mở rộng addressable JTBD**, không phải khẳng định demographic shift tuyệt đối; nhóm không có dữ liệu định lượng về tỷ trọng người dùng.

| Tiêu chí | Early wedge: user đã có corpus | Tệp/JTBD đang mở rộng: user có một information problem |
|---|---|---|
| **Chân dung cụ thể** | Graduate/qualitative researcher, professor hoặc writer phải xử lý nhiều papers, interview transcripts và notes | Product/project professional, analyst, writer hoặc team cần biến specs, meeting transcripts và web research thành quyết định/deliverable |
| **Trigger** | “Tôi đã có một đống sources nhưng chưa nhìn ra connections.” | “Tôi có một câu hỏi hoặc nhiệm vụ nhưng chưa có corpus và output hoàn chỉnh.” |
| **JTBD** | **Khi phải tổng hợp một corpus đã có**, giúp tôi kết nối các ý và quay lại evidence để kiểm chứng, để tôi tạo insight mà không phải đọc lại từng tài liệu | **Khi gặp một information/research problem**, giúp tôi đi từ tìm nguồn → tổng hợp → kiểm chứng → usable output, để tôi giảm công việc thủ công nhưng vẫn giữ quyền kiểm soát |
| **Workflow cũ** | PDF/Docs → Ctrl+F → highlight → Notion/Obsidian → manual synthesis | Search → nhiều tabs/PDFs → generic AI → Docs/Slides → manual verification và phối hợp qua nhiều công cụ |
| **Mốc mở rộng job** | NotebookLM launch đặt wedge ở grounded corpus; Audio Overviews mở thêm hành vi consume | Plus mở team/professional use; Discover Sources và Deep Research mở rộng job từ “understand my sources” sang “help solve my research problem” |

### Phân tích 4 Forces

| Lực lượng | Trạng thái | Phân tích chi tiết |
|---|---|---|
| **Push** | Bực bội với workflow cũ | Information overload; đọc và cross-reference thủ công; generic AI buộc user phải tự truy ngược evidence |
| **Pull** | Sức hút của NotebookLM | Source-grounded synthesis, citations, nhiều output format và khả năng đi từ discovery đến research trong cùng context |
| **Habit** | Quán tính của giải pháp cũ | Search/browser tabs, ChatGPT/Gemini, Notion/Obsidian và Docs đã quen tay, kết nối với cộng tác hiện tại và không cần migrate corpus |
| **Anxiety** | Rủi ro cảm nhận khi chuyển | AI vẫn có thể hiểu sai; privacy và dữ liệu nhạy cảm; product longevity; export/portability; ngại giao thêm autonomy cho agent |

**Lực mạnh nhất trong quyết định chuyển đổi:** **Pull** — source-grounding + citations tạo khác biệt trực tiếp với workflow nhiều tabs và generic AI. Nếu general-purpose AI cung cấp grounding/verifiability tốt tương đương, lý do chuyển sang NotebookLM suy yếu nhanh vì Habit và Anxiety vẫn còn.

**Switching cost sau adoption — tách khỏi Habit:** accumulated sources + cách tổ chức notebook + generated artifacts + shared workflow + project context. Đây là **retention moat đang hình thành**, không phải Habit trong Four Forces. Nếu portability trở nên hoàn hảo, phần switching cost này giảm; nhưng workflow và shared context vẫn có thể giữ user ở lại.

---

## §3. Ba dự đoán hướng đi (6–12 tháng tới)

### Dự đoán 1 — Notebook tự theo dõi thay đổi và chạy research theo trigger

**Loại:** Mở rộng tính năng

- **Dự đoán:** Trong 6–12 tháng, Gemini Notebook sẽ cho phép user đặt recurring/event-triggered research cho một số notebook: phát hiện nguồn hoặc dữ liệu thay đổi, chạy lại research, tạo **delta report có citations** và yêu cầu user duyệt trước các hành động bên ngoài.
- **Dẫn từ CP1:** Discover Sources → Deep Research → secure cloud computer/code execution cho thấy delegation tăng từ recommend sang execute. Đồng bộ context với Gemini/Search đã được công bố; prediction của nhóm đi xa hơn announcement ở **khả năng chủ động chạy lại workflow theo trigger**.
- **Dẫn từ CP2:** Professional users không chỉ cần hiểu corpus một lần; họ cần theo dõi một vấn đề liên tục và biến thay đổi thành output có thể kiểm chứng.
- **Tín hiệu kiểm chứng:** Có scheduled/triggered runs, source-diff hoặc change report trong notebook. **Falsify nếu:** sau 12 tháng mọi research run vẫn phải bắt đầu bằng prompt thủ công và sản phẩm chỉ tạo output tĩnh.

### Dự đoán 2 — Monetization chuyển từ volume sang compute/autonomy

**Loại:** Thay đổi mô hình kiếm tiền

- **Dự đoán:** Free/lower tiers tiếp tục giữ grounded Q&A và standard outputs để duy trì adoption, nhưng paid tiers sẽ được phân biệt ngày càng rõ bằng **research-run credits, cloud-compute/tool-execution limits, thời lượng job và governance**, thay vì chủ yếu bằng số notebook/source.
- **Dẫn từ CP1:** NotebookLM Plus chỉ xuất hiện sau khi value loop được validate; secure cloud computer hiện đã gắn với các tier cao. Khi marginal cost và giá trị tăng theo mức autonomy, đơn vị monetization hợp lý chuyển từ storage/volume sang compute/action.
- **Dẫn từ CP2:** Professional users có workflow lặp lại, deadline và willingness-to-pay cao hơn khi AI hoàn thành nhiều bước chứ không chỉ tóm tắt.
- **Tín hiệu kiểm chứng:** Pricing/usage page xuất hiện credits hoặc limits gắn với research runs, compute hay tool actions. **Falsify nếu:** tiering vẫn chủ yếu dựa trên notebook/source quotas và advanced autonomy được cung cấp đồng đều.

### Dự đoán 3 — Từ shared notebook thành governed organizational knowledge layer

**Loại:** Mở rộng segment

- **Dự đoán:** Google sẽ bổ sung lớp quản trị vượt xa shared notebooks hiện có: role-based permission ở notebook/source, audit/retention policy, managed organizational collections và admin-controlled Workspace connectors để biến Gemini Notebook thành một governed knowledge layer cho team.
- **Dẫn từ CP1:** Plus đã có shared team notebooks và protection; Gemini Notebook đưa context sang nhiều Google surfaces. Bước tiếp theo hợp lý là quản trị context ở cấp tổ chức, không phải chỉ thêm một nút share.
- **Dẫn từ CP2:** Khi professional teams cùng dùng corpus, giá trị và rủi ro đều tăng. Accumulated sources, artifacts và shared workflow tạo retention moat chỉ khi organization có quyền quản lý chúng.
- **Tín hiệu kiểm chứng:** Xuất hiện object-level permissions, audit log/retention hoặc managed cross-notebook collections. **Falsify nếu:** collaboration vẫn dừng ở link/domain sharing, không có governance layer mới.

### Câu hỏi phản biện

**Dự đoán nhóm tự tin nhất:** Dự đoán 1 — notebook chủ động chạy lại research theo trigger.

Đây không phải một hướng đi xuất hiện từ một update đơn lẻ mà là continuation của pattern xuyên suốt timeline:

> **Q&A → synthesis → Discover Sources → Deep Research → code execution → recurring/triggered execution.**

Trajectory của sản phẩm và trajectory của JTBD trong CP2 cùng chỉ về một hướng: user ngày càng “thuê” NotebookLM để xử lý nhiều hơn trong toàn bộ research workflow, thay vì chỉ tóm tắt một corpus có sẵn.

**Giả định nếu sai sẽ làm dự đoán này gãy:** người dùng sẵn sàng giao thêm quyền thực thi cho AI nếu Gemini Notebook vẫn duy trì grounding, citations, khả năng kiểm chứng và cơ chế approval rõ ràng.

Nếu user chỉ tin NotebookLM trong vai trò hỗ trợ đọc, tổng hợp và đề xuất nhưng không muốn AI tự thực hiện các bước quan trọng của workflow — hoặc Google đánh giá rủi ro của việc cho agent tác động lên dữ liệu/công cụ bên ngoài quá cao — thì mức độ autonomy sẽ bị giới hạn. Khi đó, Google nhiều khả năng sẽ tiếp tục đầu tư vào synthesis, verification và human-in-the-loop workflows thay vì đưa NotebookLM nhanh chóng trở thành một autonomous research agent.

### Logic xuyên suốt của ba dự đoán

> **AI đảm nhiệm nhiều hơn trong workflow**  
> → compute/autonomy trở thành đơn vị monetization  
> → professional teams đưa thêm context vào notebook  
> → governance + accumulated workflow tạo retention moat.

**Phán đoán tổng thể:** Gemini Notebook sẽ không chỉ cạnh tranh bằng khả năng “hiểu tài liệu tốt hơn”, mà sẽ cố gắng sở hữu ngày càng nhiều phần của research/knowledge workflow — từ tìm nguồn, reasoning và synthesis đến recurring execution, governed collaboration và organizational context.

---

## §4. AI Log

| Việc | AI làm hay nhóm làm? | Nhóm kiểm chứng/phán đoán lại thế nào? |
|---|---|---|
| Research và nguồn | AI hỗ trợ tìm product announcements, lập danh sách khoảng 25–30 candidate milestones và tóm tắt claim | Nhóm mở lại từng nguồn. AI từng gắn sai Google I/O với 7/2023 và dùng Wikipedia/Sider/TechCrunch/9to5Google cho claim chính; nhóm sửa chronology, thay toàn bộ nguồn timeline bằng Google official và loại claim không trace được |
| Chọn 8 mốc | AI đề xuất cả “gỡ experimental”, mở rộng ngôn ngữ/source type, format Audio mới và các model update | Nhóm dùng 3 tiêu chí: đổi **value proposition/JTBD**, đổi **ranh giới workflow**, hoặc reveal **strategic direction**. Nhóm thay hai mốc có strategic weight thấp bằng Discover Sources và Deep Research, rồi tự chốt 8 quyết định |
| Reveal nguyên lý | AI gợi ý nhãn grounding, x10, wrapper/moat, velocity và agentization | Nhóm buộc mỗi nhãn phải giải thích được cơ chế `decision → user value → strategic consequence`. “x10 frequency” được sửa thành hypothesis về interaction/distribution; “khó copy” và “bảo vệ category” được diễn đạt như inference, không phải fact |
| User và JTBD | AI tổng hợp persona và ban đầu viết headline “từ học thuật sang doanh nghiệp” | Nhóm nhận ra không có quantitative demographic data nên sửa thành **mở rộng addressable JTBD**. Nhóm tự viết job statement theo circumstance–progress–outcome và chốt trục “I have sources” → “I have an information problem” |
| Four Forces | AI ban đầu xếp accumulated context/data lock-in vào Habit và chọn Habit là lực mạnh nhất | Nhóm sửa framework: Habit là quán tính của Search/tabs/ChatGPT/Notion/Docs; **Pull** là lực mạnh nhất thúc đẩy switch; accumulated context/workflow được tách thành post-adoption switching cost/retention moat |
| Ba prediction | AI đưa ra nhiều hướng, trong đó có “tích hợp Gemini”, shared notebooks và multilingual expansion | Nhóm loại phần Google đã announce hoặc đã tồn tại, rồi đẩy prediction xa hơn current state: triggered research, monetization theo compute/autonomy và governed organizational knowledge. Mỗi prediction được gắn tín hiệu quan sát và điều kiện falsify |
| Phản biện CP3 | AI hỗ trợ stress-test causal chain và đề xuất giả định | Nhóm tự chọn prediction 1, tự chốt assumption về trust/approval và kiểm tra từng lập luận có dẫn ngược được về ít nhất một mốc CP1 cùng một job/switching force trong CP2 |
| Memo và deck | AI hỗ trợ rút gọn wording, cấu trúc slide, speaker notes và kiểm tra layout | Nhóm duyệt nội dung cuối, giữ inference dưới nhãn “nhóm nhận định”, thêm citations chính thức, bỏ wording tuyệt đối như “không bịa nguồn” và không biến capability đã announce thành prediction |

---
