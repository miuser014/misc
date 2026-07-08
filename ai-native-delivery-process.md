# AI-native Delivery Process

Tài liệu này mô tả quy trình delivery cho team AI-native có các lớp tài liệu và kiểm soát:

```text
Business Input
→ Intake Gate
→ PRD
→ PRD Gate
→ FSD
→ FSD Gate
→ BDD Acceptance Contract
→ BDD Gate
→ Dev Planning
→ Technical Readiness Gate
→ Implementation
→ PR Review Gate
→ Harness / QA Verification
→ QA Gate
→ Acceptance Gate
→ Release / Handover
```

Mỗi bước cần làm rõ:

- Input đầu vào
- Output đầu ra
- Người tham gia
- Người chốt chặn

## Diagram chi tiết

```mermaid
flowchart TD

    A["0. Intake / Tiếp nhận yêu cầu<br/><br/>
    Input:<br/>
    - Business request<br/>
    - Vấn đề cần giải quyết<br/>
    - Mục tiêu mong muốn<br/>
    - Ràng buộc ban đầu<br/><br/>
    Output:<br/>
    - Intake brief<br/>
    - Danh sách câu hỏi làm rõ<br/>
    - Assumptions ban đầu<br/><br/>
    Người tham gia:<br/>
    - Business Owner<br/>
    - PO<br/>
    - BA<br/>
    - QA<br/>
    - Tech Lead<br/>
    - AI Assistant<br/><br/>
    Chốt chặn:<br/>
    PO / Business Owner"]

    B{"Gate 0:<br/>Input đủ rõ chưa?"}

    C["1. PRD Draft / Phân tích sản phẩm<br/><br/>
    Input:<br/>
    - Intake brief approved<br/>
    - Business goal<br/>
    - User needs<br/>
    - Constraints<br/><br/>
    Output:<br/>
    - PRD draft<br/>
    - Scope in/out<br/>
    - Functional requirements<br/>
    - NFR sơ bộ<br/>
    - Success metrics<br/>
    - Open questions<br/><br/>
    Người tham gia:<br/>
    - PO<br/>
    - BA<br/>
    - Business Owner<br/>
    - Domain Expert<br/>
    - QA<br/>
    - Tech Lead<br/>
    - AI Assistant<br/><br/>
    Chốt chặn:<br/>
    PO"]

    D{"Gate 1:<br/>PRD được duyệt chưa?"}

    E["2. FSD / Đặc tả chức năng<br/><br/>
    Input:<br/>
    - PRD approved<br/>
    - Requirement list<br/>
    - Business rules<br/>
    - Wireframe/API notes nếu có<br/><br/>
    Output:<br/>
    - FSD approved draft<br/>
    - Functional behavior<br/>
    - Main / alternative / error flows<br/>
    - Input / output rules<br/>
    - State transition<br/>
    - Error handling<br/>
    - Edge cases<br/><br/>
    Người tham gia:<br/>
    - BA / System Analyst<br/>
    - PO<br/>
    - QA Lead<br/>
    - Tech Lead<br/>
    - Dev<br/>
    - UX nếu có UI<br/>
    - Security nếu có risk<br/>
    - AI Assistant<br/><br/>
    Chốt chặn:<br/>
    BA + QA Lead + Tech Lead"]

    F{"Gate 2:<br/>FSD build-ready chưa?"}

    G["3. BDD Scenario / Acceptance Contract<br/><br/>
    Input:<br/>
    - FSD approved<br/>
    - Acceptance criteria<br/>
    - Business rules<br/>
    - Edge cases<br/><br/>
    Output:<br/>
    - BDD scenarios<br/>
    - Given / When / Then<br/>
    - Acceptance matrix<br/>
    - Scenario priority<br/>
    - Automation/manual status<br/><br/>
    Người tham gia:<br/>
    - QA Lead<br/>
    - QA Engineer<br/>
    - BA<br/>
    - PO<br/>
    - Dev<br/>
    - Domain Expert nếu cần<br/>
    - AI Assistant<br/><br/>
    Chốt chặn:<br/>
    QA Lead + PO/BA"]

    H{"Gate 3:<br/>BDD đủ nghiệm thu chưa?"}

    I["4. Dev Planning / Technical Readiness<br/><br/>
    Input:<br/>
    - PRD approved<br/>
    - FSD approved<br/>
    - BDD approved<br/>
    - Dependency list<br/><br/>
    Output:<br/>
    - Dev tasks<br/>
    - Technical approach<br/>
    - Test strategy cụ thể<br/>
    - API/data contract<br/>
    - Risk log<br/>
    - Environment/test data plan<br/><br/>
    Người tham gia:<br/>
    - Tech Lead<br/>
    - Dev<br/>
    - QA<br/>
    - BA<br/>
    - PM<br/>
    - AI Assistant<br/><br/>
    Chốt chặn:<br/>
    Tech Lead"]

    J{"Gate 4:<br/>Sẵn sàng implement chưa?"}

    K["5. Implementation / Build<br/><br/>
    Input:<br/>
    - Dev tasks<br/>
    - FSD<br/>
    - BDD scenarios<br/>
    - API/data contract<br/>
    - Test data<br/><br/>
    Output:<br/>
    - Source code<br/>
    - Unit/integration tests nếu cần<br/>
    - Updated config/migration<br/>
    - Implementation notes<br/>
    - Pull Request<br/><br/>
    Người tham gia:<br/>
    - Dev<br/>
    - Tech Lead<br/>
    - AI Coding Assistant<br/>
    - QA hỗ trợ clarification<br/>
    - BA hỗ trợ clarification<br/><br/>
    Chốt chặn:<br/>
    Dev tự kiểm + Tech Lead định hướng"]

    L["6. PR Review / Code Quality Gate<br/><br/>
    Input:<br/>
    - Pull Request<br/>
    - Code changes<br/>
    - Linked FSD/BDD<br/>
    - CI result<br/>
    - Test result<br/><br/>
    Output:<br/>
    - PR approved/rejected<br/>
    - Review comments<br/>
    - Updated tests<br/>
    - Technical evidence<br/><br/>
    Người tham gia:<br/>
    - Dev owner<br/>
    - Peer Dev<br/>
    - Tech Lead<br/>
    - QA nếu cần<br/>
    - Security nếu sensitive<br/>
    - AI Reviewer nếu dùng<br/><br/>
    Chốt chặn:<br/>
    Peer Reviewer / Tech Lead"]

    M{"Gate 5:<br/>PR đạt chuẩn merge chưa?"}

    N["7. Test Execution / Harness Verification<br/><br/>
    Input:<br/>
    - Build/deployment<br/>
    - BDD scenarios<br/>
    - Test cases<br/>
    - Test data<br/>
    - CI pipeline<br/><br/>
    Output:<br/>
    - BDD result<br/>
    - Regression result<br/>
    - Bug/defect report<br/>
    - Screenshot/log/video evidence<br/>
    - Test summary report<br/><br/>
    Người tham gia:<br/>
    - QA Lead<br/>
    - QA Engineer<br/>
    - Dev hỗ trợ fix/debug<br/>
    - BA hỗ trợ behavior clarification<br/>
    - PO theo dõi risk<br/>
    - AI Test Assistant<br/><br/>
    Chốt chặn:<br/>
    QA Lead"]

    O{"Gate 6:<br/>QA Pass chưa?"}

    P["8. Acceptance Review / Nghiệm thu<br/><br/>
    Input:<br/>
    - PRD<br/>
    - FSD<br/>
    - BDD acceptance matrix<br/>
    - Test summary<br/>
    - Defect report<br/>
    - Demo/evidence<br/>
    - Known issues<br/><br/>
    Output:<br/>
    - Accept<br/>
    - Conditional Accept<br/>
    - Reject<br/>
    - Partial Accept<br/>
    - Acceptance Decision Record<br/><br/>
    Người tham gia:<br/>
    - PO<br/>
    - QA Lead<br/>
    - BA<br/>
    - Business Owner nếu cần<br/>
    - Domain Expert nếu cần<br/>
    - Tech Lead<br/>
    - Security nếu cần<br/>
    - PM<br/><br/>
    Chốt chặn:<br/>
    PO + QA Lead"]

    Q{"Gate 7:<br/>Output nghiệm thu được không?"}

    R["9. Release / Handover<br/><br/>
    Input:<br/>
    - Acceptance approved<br/>
    - Release notes<br/>
    - Deployment plan<br/>
    - Rollback plan<br/>
    - Monitoring plan<br/><br/>
    Output:<br/>
    - Released feature<br/>
    - Handover package<br/>
    - Monitoring evidence<br/>
    - Post-release issue log<br/><br/>
    Người tham gia:<br/>
    - PO<br/>
    - Tech Lead<br/>
    - Dev<br/>
    - QA Lead<br/>
    - DevOps<br/>
    - PM<br/>
    - Support team<br/><br/>
    Chốt chặn:<br/>
    PO + Tech Lead + QA Lead"]

    Z["Rework / Clarification<br/><br/>
    Output:<br/>
    - Updated input<br/>
    - Updated PRD/FSD/BDD/code/test<br/>
    - Re-run gate"]

    A --> B
    B -->|Có| C
    B -->|Không| Z
    Z --> A

    C --> D
    D -->|Approved| E
    D -->|Rework| Z

    E --> F
    F -->|Approved| G
    F -->|Rework / Split / Clarify| Z

    G --> H
    H -->|Approved| I
    H -->|Rework| Z

    I --> J
    J -->|Ready| K
    J -->|Blocked| Z

    K --> L
    L --> M
    M -->|Approved| N
    M -->|Changes requested| K

    N --> O
    O -->|QA Pass| P
    O -->|QA Fail| K
    O -->|Blocked| Z

    P --> Q
    Q -->|Accept| R
    Q -->|Conditional Accept| R
    Q -->|Reject / Partial / Defer| Z
```

## Bảng tóm tắt các gate chính

| Gate | Câu hỏi kiểm soát | Người chốt chặn |
|---|---|---|
| Gate 0: Intake | Đầu vào đủ rõ để phân tích chưa? | PO / Business Owner |
| Gate 1: PRD | PRD đúng mục tiêu, scope và value chưa? | PO |
| Gate 2: FSD | Dev/test có thể làm mà không cần đoán chưa? | BA + QA Lead + Tech Lead |
| Gate 3: BDD | Scenario đủ làm hợp đồng nghiệm thu chưa? | QA Lead + PO/BA |
| Gate 4: Dev Readiness | Team sẵn sàng implement chưa? | Tech Lead |
| Gate 5: PR Review | Code đủ chuẩn để merge chưa? | Peer Reviewer / Tech Lead |
| Gate 6: QA Pass | Output có đủ test evidence chưa? | QA Lead |
| Gate 7: Acceptance | Output có nghiệm thu được không? | PO + QA Lead |
| Gate 8: Release | Có thể release/handover an toàn chưa? | PO + Tech Lead + QA Lead |

## Nguyên tắc vận hành

- AI có thể tạo draft, kiểm tra thiếu sót và sinh evidence.
- AI không phải người phê duyệt cuối.
- Mỗi gate phải có người chốt chặn rõ ràng, có trách nhiệm và có quyền reject.
- Người tạo artifact không nên là người approve duy nhất.
- Output chỉ được nghiệm thu khi có traceability và evidence đầy đủ.
