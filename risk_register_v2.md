# Risk Register v2 — TaskMind AI
**Lab 4 | Day 21 — AI-Augmented**
**Startup:** TaskMind AI — AI Chief of Staff cho Project Manager SME Việt Nam
**Burn rate:** ~$3,500/tháng | **Runway hiện tại:** 8 tháng
**Version:** v2 — 12 risks (tăng từ 3 risks manual Workshop 2)
**AI augmentation:** 3 risks được AI tìm ra (đánh dấu 🤖)

---

## Cover 5 Risk Types

| Type | Số risks | Risks |
|---|---|---|
| Vendor | 3 | V1, V2, V3 |
| Customer | 3 | C1, C2, C3 |
| Founder | 2 | F1, F2 |
| Regulatory | 2 | R1, R2 |
| Reputational | 2 | RP1, RP2 |

---

## VENDOR RISKS

---

### V1 — OpenAI Pricing Shock *(từ Workshop 2, refined)*

**If:** OpenAI tăng giá GPT-4o API 3× (đã xảy ra với Codex tháng 3/2023) hoặc thắt chặt rate limit tier Starter mà TaskMind đang dùng cho 47 PM pilot,

**Then:** Chi phí AI per-user tăng từ $0.018/ngày → $0.054/ngày, gross margin giảm từ 72% → ~35%, unit economics âm,

**Leading to:** Mất **2.5 tháng runway** — phải bù lỗ API trong khi locked contract 6 tháng không raise giá được.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 4/5 | 4/5 | **16/25** | 🔴 KILL ZONE |

---

### V2 — Jira/Atlassian API Deprecation 🤖 *(AI discovered)*

**If:** Atlassian deprecated REST API v2 và bắt buộc migrate sang v3 OAuth2 trong 90 ngày (Atlassian đã làm với Jira Server → Cloud năm 2024), hoặc tăng API rate limit tier Free từ 500 → 100 req/ngày,

**Then:** TaskMind core feature (auto-digest từ Jira) bị break hoàn toàn, 47 PM pilot không dùng được sản phẩm trong khi Founder phải viết lại integration từ đầu (ước tính 2–3 tuần dev),

**Leading to:** Churn 60% pilot trong thời gian downtime + mất **2 tháng runway** (mất MRR + thêm chi phí dev emergency).

> 🤖 **Tại sao AI tìm ra risk này:** Founder tập trung vào OpenAI là vendor risk chính, nhưng Jira là *nguồn dữ liệu* của toàn bộ sản phẩm — nếu Jira API chết, OpenAI fallback cũng vô dụng. Đây là single point of failure ẩn mà founder thường bỏ qua.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 3/5 | 4/5 | **12/25** | 🔴 KILL ZONE |

---

### V3 — Supabase Pricing Lock-in

**If:** Supabase thay đổi pricing, tăng cost lên 3× hoặc thay đổi ToS giới hạn row-level security cho multi-tenant (TaskMind đang dùng RLS để isolate data giữa các company),

**Then:** Phải migrate toàn bộ database sang PostgreSQL self-hosted hoặc PlanetScale, ước tính 3–4 tuần engineering,

**Leading to:** Mất **1 tháng runway** — chi phí migration engineer + downtime partial trong quá trình chuyển.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 2/5 | 3/5 | **6/25** | 🟡 MONITOR |

---

## CUSTOMER RISKS

---

### C1 — AI Digest Sai Trạng Thái Sprint → Viral *(từ Workshop 2, refined)*

**If:** AI digest của TaskMind báo "Sprint ON TRACK" trong khi team đang bị block, PM tin digest không check Jira thực tế, delivery của client bị trễ,

**Then:** PM post case study tiêu cực trên LinkedIn/Reddit kèm screenshot — viral tương tự Air Canada chatbot (Feb 2024), 200+ retweet trong 30 phút,

**Leading to:** Churn 30–40% pilot trong 2 tuần, mất trust → mất **3 tháng runway** (doanh thu collapse + $800 crisis comms + refund).

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 3/5 | 5/5 | **15/25** | 🔴 KILL ZONE |

---

### C2 — AI Task Priority Recommendation Sai Gây Project Failure

**If:** AI của TaskMind gợi ý prioritize task sai (ví dụ: đẩy technical debt task lên trên client deadline task vì AI không đọc được context ngoài Jira), PM follow recommendation, dự án của client bị miss deadline,

**Then:** Client của PM đó phạt PM theo SLA, PM blame TaskMind công khai, viết review 1 sao trên G2/Capterra,

**Leading to:** Mất **1.5 tháng runway** — 3–5 churn tiếp theo do review tiêu cực + founder mất 2 tuần handle PR crisis thay vì build.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 3/5 | 3/5 | **9/25** | 🟠 HIGH |

---

### C3 — Silent Stale Data: User Không Biết Digest Là Dữ Liệu Cũ 🤖 *(AI discovered)*

**If:** Jira webhook bị timeout hoặc rate-limited ngầm (không có error visible), TaskMind tiếp tục generate digest từ cache dữ liệu 6–12 giờ trước — AI không biết data stale, user không biết data stale,

**Then:** PM ra quyết định dựa trên digest "trông đúng" nhưng sai thực tế trong nhiều ngày liên tiếp mà không ai phát hiện. Bug này không viral ngay nhưng âm thầm phá hủy trust,

**Leading to:** 4–6 tuần sau: churn hàng loạt khi user "tự nhiên" thấy digest không accurate, không biết tại sao → mất **2 tháng runway** mà không có incident rõ ràng để fix.

> 🤖 **Tại sao AI tìm ra risk này:** Silent failure nguy hiểm hơn loud failure — không có alert, không có viral tweet, chỉ có user dần mất tin và churn. Founder thường chỉ build alert cho lỗi rõ ràng, không build alert cho "data quality drift" ngầm.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 4/5 | 3/5 | **12/25** | 🔴 KILL ZONE |

---

## FOUNDER RISKS

---

### F1 — Founder Illness + Critical Bug + Data Leak *(từ Workshop 2, refined)*

**If:** Founder (sole technical co-founder) bị ốm/tai nạn 3 ngày, xảy ra đồng thời với critical bug khiến AI digest leak data giữa 2 công ty pilot (Supabase RLS misconfiguration),

**Then:** Bug không fix trong 72h, 2 công ty phát hiện data của nhau → PDPA/GDPR violation,

**Leading to:** Mất toàn bộ 47 PM pilot + bị kiện → mất **toàn bộ runway (8 tháng)** + không raise được tiếp.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 2/5 | 5/5 | **10/25** | 🟠 HIGH |

---

### F2 — Founder Burnout: Silent Decision Degradation 🤖 *(AI discovered)*

**If:** Founder làm 70+ giờ/tuần trong 3 tháng liên tiếp (rất phổ biến với solo founder giai đoạn pilot), dẫn đến cognitive fatigue — ra quyết định kém hơn mà không nhận ra: chọn sai feature priority, negotiate kém với investor, bỏ qua user signal quan trọng,

**Then:** Sản phẩm drift khỏi market need trong 6–8 tuần — không có incident rõ ràng, chỉ có NPS giảm dần và pilot không convert sang paid,

**Leading to:** Fail to convert pilot → mất **3 tháng runway** (không có revenue mới) + mất window raise pre-seed tốt nhất (Q3 2026).

> 🤖 **Tại sao AI tìm ra risk này:** Founder burnout không bao giờ xuất hiện trong risk register vì nó không có single event trigger. Nhưng đây là leading cause của early-stage startup failure — founder không nhận ra mình đang suy giảm quyết định cho đến khi quá muộn.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 4/5 | 3/5 | **12/25** | 🔴 KILL ZONE |

---

## REGULATORY RISKS

---

### R1 — PDPA Vietnam / GDPR Cross-Tenant Data Breach

**If:** Lỗi Supabase RLS hoặc query bug khiến company A có thể access sprint data của company B — dù chỉ 1 request, dù vô tình — trong môi trường multi-tenant của TaskMind,

**Then:** Cả 2 công ty phát hiện + báo lên cơ quan bảo vệ dữ liệu (Bộ TT&TT Việt Nam theo Nghị định 13/2023/NĐ-CP, hoặc GDPR nếu có user EU),

**Leading to:** Bị điều tra + phạt hành chính (tối đa 5% doanh thu theo GDPR, tối đa 100 triệu VND theo NĐ 13) + mất toàn bộ user → **existential: mất toàn bộ runway**.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 2/5 | 5/5 | **10/25** | 🟠 HIGH |

---

### R2 — Vietnam AI Regulation Enforcement (Nghị định AI 2026)

**If:** Chính phủ Việt Nam ban hành nghị định về AI (đang soạn thảo 2025–2026) yêu cầu AI applications trong B2B phải có "AI output disclosure" rõ ràng, audit trail, hoặc human-in-the-loop cho quyết định business quan trọng,

**Then:** TaskMind phải rebuild UI để add disclosure layer + human approval flow trước khi AI recommendation được act on — ước tính 4–6 tuần dev,

**Leading to:** Mất **1 tháng runway** — chi phí dev + delay go-to-market thêm 1 quý, competitor không AI-native có thể lấy deal trong giai đoạn này.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 3/5 | 3/5 | **9/25** | 🟠 HIGH |

---

## REPUTATIONAL RISKS

---

### RP1 — PM Influencer Viết Case Study Tiêu Cực

**If:** Một PM nổi tiếng trong cộng đồng (5K+ follower LinkedIn, active trong PMI Vietnam / Agile Vietnam community) gặp incident với AI digest sai, viết detailed case study "Tại sao tôi không dùng TaskMind nữa" với data cụ thể,

**Then:** Case study được share trong các group PM Vietnam (tổng ~15K member), nhiều pilot đang xem xét convert sang paid quyết định dừng,

**Leading to:** Mất 50–70% pipeline conversion trong Q3 2026 → mất **3 tháng runway** (không đạt revenue target để extend runway).

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 3/5 | 4/5 | **12/25** | 🔴 KILL ZONE |

---

### RP2 — Competitor Copy Core Feature, Better Marketing

**If:** Một startup khác (hoặc Jira/Notion ra native AI feature) launch tính năng AI digest tương tự TaskMind với marketing budget lớn hơn 10×,

**Then:** PM pilot bị pull về competitor bởi "familiar brand trust" mặc dù product parity,

**Leading to:** Mất **1.5 tháng runway** — churn 20% pilot + CAC tăng gấp đôi do cạnh tranh ads.

| Likelihood | Impact | Score | Zone |
|---|---|---|---|
| 4/5 | 2/5 | **8/25** | 🟡 MONITOR |

---

## 2×2 Risk Matrix — Full View

```
     IMPACT (tháng runway mất)
              Low(1-2)    Mid(3-4)    High(5+/existential)
             ┌───────────┬───────────┬──────────────────────┐
High         │           │ F2 (12)   │                      │
(4-5)        │  RP2 (8)  │ C3 (12)   │  V1 🔴 (16)          │
             │           │           │                      │
LIKE-        ├───────────┼───────────┼──────────────────────┤
LIHOOD       │           │ V2 (12)   │  C1 🔴 (15)          │
Mid (3)      │  V3 (6)   │ RP1 (12)  │                      │
             │  C2 (9)   │           │                      │
             │  R2 (9)   │           │                      │
             ├───────────┼───────────┼──────────────────────┤
Low          │           │           │  F1 (10)             │
(1-2)        │           │           │  R1 (10)             │
             │           │           │  (existential)       │
             └───────────┴───────────┴──────────────────────┘
                                      ←← KILL ZONE ←←
```

---

## TOP 5 KILL ZONE — Mitigation Plans

*Founder-implementable trong 1 tuần, <$500/tháng*

---

### 🔴 #1 — V1: OpenAI Pricing (Score 16)

**Mitigation:** Multi-model fallback — nếu OpenAI cost vượt $X/tháng, auto-switch sang Gemini Flash hoặc Claude Haiku cho digest routine.

| Step | Action | Timeline | Cost |
|---|---|---|---|
| 1 | Wrap OpenAI calls trong `llm_provider.py` abstraction layer | Ngày 1-2 | $0 |
| 2 | Setup Gemini Flash API key + test digest quality | Ngày 3 | $0 |
| 3 | Add cost threshold alert trong Helicone (notify khi > $80/tháng) | Ngày 4 | $0 |
| 4 | Document fallback playbook trong Notion | Ngày 5 | $0 |

**Tổng cost: $0/tháng thêm** ✅ | **Implement trong 5 ngày** ✅

---

### 🔴 #2 — C1: AI Sai Status Viral (Score 15)

**Mitigation:** Helicone monitoring + Guardrails AI validator + mandatory disclaimer "Verify with Jira before acting" trong mỗi digest.

| Step | Action | Timeline | Cost |
|---|---|---|---|
| 1 | Setup Helicone, flag output có "ON TRACK" khi Jira có open blocker | Ngày 1 | $20/tháng |
| 2 | Deploy Guardrails AI validator (self-host Railway) | Ngày 2-3 | $5/tháng |
| 3 | Add disclaimer banner vào digest template | Ngày 4 | $0 |
| 4 | Weekly spot-check ritual (từ Workshop 1) | Ongoing | $0 |

**Tổng cost: $25/tháng** ✅ | **Implement trong 4 ngày** ✅

---

### 🔴 #3 — C3: Silent Stale Data (Score 12)

**Mitigation:** Data freshness indicator — mỗi digest hiển thị "Data last synced: X phút trước" + alert Slack nếu sync chưa xảy ra trong 2h.

| Step | Action | Timeline | Cost |
|---|---|---|---|
| 1 | Add `last_synced_at` field vào digest output template | Ngày 1 | $0 |
| 2 | Cron job check: nếu `last_synced_at > 2h` → Slack alert founder | Ngày 2 | $0 |
| 3 | Add health check endpoint `/api/data-freshness` | Ngày 3 | $0 |
| 4 | Update user-facing digest header với freshness badge | Ngày 4 | $0 |

**Tổng cost: $0/tháng** ✅ | **Implement trong 4 ngày** ✅

---

### 🔴 #4 — RP1: PM Influencer Case Study (Score 12)

**Mitigation:** Proactive PM advocate program — identify top 5 vocal PMs trong pilot, onboard họ vào "Founding PM Advisory" với early access + monthly Founder call.

| Step | Action | Timeline | Cost |
|---|---|---|---|
| 1 | List 5 PMs có LinkedIn > 1K follower trong pilot | Ngày 1 | $0 |
| 2 | DM từ Founder: mời vào Founding PM Advisory (beta access vĩnh viễn) | Ngày 2 | $0 |
| 3 | Setup monthly 30-min call với group (Google Meet) | Ngày 3 | $0 |
| 4 | Tạo private Slack channel cho feedback trước khi public | Ngày 4 | $0 |

**Tổng cost: $0/tháng** ✅ | **Implement trong 4 ngày** ✅

---

### 🔴 #5 — F2: Founder Burnout (Score 12)

**Mitigation:** Weekly founder health check — 15-phút Friday review với 3 câu hỏi cố định + monthly sync với mentor/advisor để spot decision degradation từ bên ngoài.

| Step | Action | Timeline | Cost |
|---|---|---|---|
| 1 | Setup Friday 5:00 PM recurring Notion reminder: 3 câu hỏi tự check | Ngày 1 | $0 |
| 2 | Reach out 1 mentor/advisor trong network, commit monthly 1-1 | Ngày 2-3 | $0 |
| 3 | Track "decision quality" journal (3 dòng/tuần: decision / outcome / lesson) | Ngày 4 | $0 |
| 4 | Hard rule: không làm việc sau 10 PM quá 3 lần/tuần | Ngày 5 | $0 |

**3 câu hỏi Friday check:**
1. *"Tuần này tôi có ra quyết định nào mà sau 24h tôi muốn undo không?"*
2. *"Có signal nào từ user/team mà tôi đã bỏ qua vì quá bận không?"*
3. *"Tôi đang làm việc vì clarity hay vì sợ?"*

**Tổng cost: $0/tháng** ✅ | **Implement trong 5 ngày** ✅

---

## Tổng Cost Top 5 KILL ZONE Mitigations

| Risk | Mitigation | Cost/tháng |
|---|---|---|
| V1 — OpenAI Pricing | Multi-model fallback | $0 |
| C1 — AI Status Viral | Helicone + Guardrails | $25 |
| C3 — Silent Stale Data | Freshness indicator + alert | $0 |
| RP1 — Influencer Case Study | PM Advocate Program | $0 |
| F2 — Founder Burnout | Weekly health check ritual | $0 |
| **TOTAL** | | **$25/tháng** ✅ |

---

## AI Augmentation Summary

| Risk | Tại sao Founder không nghĩ ra | Insight AI tìm ra |
|---|---|---|
| **V2 — Jira API Deprecation** | Founder focus vào AI vendor risk (OpenAI), quên mất data source vendor | Jira là single point of failure ẩn — nếu Jira API chết, mọi AI fallback đều vô nghĩa |
| **C3 — Silent Stale Data** | Founder build alert cho lỗi rõ ràng, không nghĩ đến "lỗi im lặng" | Silent failure nguy hiểm hơn loud failure — không có tweet, chỉ có churn âm thầm |
| **F2 — Founder Burnout** | Không ai tự nhận mình burnout; không có single trigger event | Burnout là leading cause of startup failure nhưng không bao giờ xuất hiện trong risk register |

---

## Quality Check v2

- [x] **≥ 10 risks:** 12 risks ✅
- [x] **Cover 5 types:** Vendor (3) / Customer (3) / Founder (2) / Regulatory (2) / Reputational (2) ✅
- [x] **If-Then-Leading to format** với impact đo bằng tháng runway ✅
- [x] **≥ 2 risks AI tìm ra:** 3 risks (V2, C3, F2) với giải thích tại sao AI tìm ra ✅
- [x] **Top 5 KILL ZONE có mitigation founder-implementable trong 1 tuần, <$500/tháng:** $25/tháng tổng ✅

---

*Risk Register v2 — 12 risks AI-augmented | 2026-05-07*
*Input từ: risk_register.md (v1, 3 risks manual) + AI augmentation*
