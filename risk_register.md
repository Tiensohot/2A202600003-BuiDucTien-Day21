# Risk Register — TaskMind AI
**Workshop 2 | Day 21**
**Startup:** TaskMind AI — AI Chief of Staff cho Project Manager SME Việt Nam
**Burn rate (Day 18):** ~$3,500/tháng | **Runway hiện tại:** 8 tháng

---

## 3 Risks được Identify

---

### RISK 1 — Vendor Risk

**If:** OpenAI thay đổi pricing GPT-4o API tăng 3x (như đã từng làm tháng 3/2023 với Codex) hoặc thắt chặt rate limit với tier Free/Starter mà TaskMind đang dùng cho 47 PM pilot,

**Then:** Chi phí AI per-user tăng từ $0.018/ngày lên $0.054/ngày, khiến unit economics âm — CAC không đổi nhưng gross margin giảm từ 72% xuống còn ~35%,

**Leading to:** Mất **2.5 tháng runway** vì phải bù lỗ chi phí API trong khi chưa raise giá được với user cũ (locked contract 6 tháng).

| Metric | Giá trị |
|---|---|
| **Likelihood** | 4/5 (OpenAI đã tăng giá 2 lần trong 2 năm) |
| **Impact** | 4/5 (mất 2.5 tháng runway) |
| **Score** | **16/25** 🔴 KILL ZONE |

---

### RISK 2 — Customer-Facing AI Risk

**If:** AI digest của TaskMind tóm tắt sai trạng thái sprint (ví dụ: báo "on track" trong khi team đang block), PM tin tưởng digest và không check Jira thực tế, gây trễ delivery cho client của PM đó,

**Then:** PM report bug công khai trên LinkedIn/Reddit, kèm screenshot sai lệch — event viral tương tự Air Canada chatbot incident (Feb 2024),

**Leading to:** Churn 30–40% user pilot trong 2 tuần, mất trust → mất **3 tháng runway** (doanh thu pilot collapse + phải tốn thêm $800 xử lý crisis comms và refund).

| Metric | Giá trị |
|---|---|
| **Likelihood** | 3/5 (AI hallucination vẫn xảy ra ~4% với dữ liệu phức tạp) |
| **Impact** | 5/5 (mất 3 tháng runway nếu viral) |
| **Score** | **15/25** 🔴 KILL ZONE |

---

### RISK 3 — Founder Bandwidth Risk

**If:** Founder (sole technical co-founder) bị ốm/tai nạn 3 ngày liên tục, trong khi có critical bug khiến AI digest bị gửi nhầm data giữa các company (data leak giữa 2 khách hàng pilot),

**Then:** Bug không được fix trong 72 giờ, 2 công ty phát hiện data của nhau → GDPR/PDPA violation risk,

**Leading to:** Mất toàn bộ 47 PM pilot + nguy cơ bị kiện → mất **toàn bộ runway còn lại (8 tháng)** và không thể raise tiếp.

| Metric | Giá trị |
|---|---|
| **Likelihood** | 2/5 (rare nhưng founder solo = single point of failure) |
| **Impact** | 5/5 (existential — mất toàn bộ runway + legal) |
| **Score** | **10/25** 🟡 HIGH |

---

## 2×2 Risk Matrix

```
     IMPACT (tháng runway mất)
         Low (1-2)    Mid (3-4)    High (5+)
        ┌────────────┬────────────┬────────────┐
High   │            │            │            │
(4-5)  │            │  RISK 1 🔴 │  RISK 2 🔴 │
       │            │  (Score 16)│  (Score 15)│
LIKE-  ├────────────┼────────────┼────────────┤
LIHOOD │            │            │            │
Mid    │            │            │            │
(3)    │            │            │  RISK 2    │
       ├────────────┼────────────┼────────────┤
Low    │            │            │  RISK 3 🟡 │
(1-2)  │            │            │  (Score 10)│
       └────────────┴────────────┴────────────┘
                              KILL ZONE →→→
```

---

## KILL ZONE Priority

🔴 **RISK 1 (Score 16) — OpenAI pricing** → Priority cao nhất → Mitigation: Implement multi-model fallback (Gemini Flash / Claude Haiku) trong 2 tuần. Cost fallback ≈ 60% OpenAI. Budget: $0 thêm (API đã có).

🔴 **RISK 2 (Score 15) — AI sai thông tin viral** → Priority cao → Mitigation: Deploy Helicone + Guardrails AI (từ Workshop 1, $25/tháng). Thêm disclaimer "verify with Jira" trong mỗi digest. Implement trong 1 tuần.

---

*Risk Register v1 — 3 risks manual | Input cho Lab 4 AI-augmented*
