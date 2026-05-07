# Rules · Rails · Ritual — TaskMind AI
**Workshop 1 | Day 21**
**Startup:** TaskMind AI — AI Chief of Staff cho Project Manager SME Việt Nam
**Risk được chọn:** AI chatbot tự động trả lời sai thông tin về tính năng/giá sản phẩm cho khách hàng (tương tự Air Canada incident), dẫn đến mất trust và churn hàng loạt.

---

## R1 — RULES (4 dòng cứng)

**1. CẤM cụ thể:**
> AI của TaskMind **không được** tự động cam kết bất kỳ điều khoản giá, SLA, hoặc tính năng chưa launch với khách hàng. Cụ thể: cấm AI tự reply ticket về pricing ngoài price page đã publish tại `taskmind.ai/pricing`.

**2. Allowed alternative (vendor + cost):**
> Mọi câu hỏi về pricing/SLA/roadmap → AI gắn tag `[human-review]` và route sang Founder/CS via Intercom ($39/tháng). AI **chỉ** được confirm thông tin đã có trong knowledge base được approve lần cuối tại Notion link: `notion.so/taskmind/approved-kb`.

**3. Hậu quả vi phạm:**
> Bất kỳ team member nào bypass rule này (hardcode prompt, edit system prompt mà không review) → Founder talk trực tiếp trong 24h. Vi phạm lần 2 → let go. Log vi phạm ghi tại `notion.so/taskmind/incident-log`.

**4. Update mechanism:**
> Rule được review mỗi thứ Hai hàng tuần. Mọi thay đổi knowledge base phải được Founder approve trong Notion trước khi deploy. Link policy sống: `notion.so/taskmind/ai-guardrail-policy` — version-controlled, date-stamped.

---

## R2 — RAILS (2 tool cụ thể chặn tự động)

| Tool | Chức năng chặn risk | Cost |
|---|---|---|
| **Helicone** (`helicone.ai`) | Log 100% AI output, flag câu trả lời có keyword nhạy cảm (price/SLA/guarantee), alert Slack ngay lập tức khi trigger | $20/tháng (Starter) |
| **Guardrails AI** (`guardrailsai.com`) | Validate AI response trước khi gửi tới user — block output chứa cam kết tài chính, số version chưa release, hoặc claim vượt scope knowledge base | $0 (open-source, self-host trên Railway $5/tháng) |

**Tổng cost Rails: $25/tháng** ✅ (dưới $500/tháng)

**Self-check Rails:**
- [x] Helicone setup dưới 2 giờ, có tutorial tại docs.helicone.ai
- [x] Guardrails AI có template sẵn cho "no-financial-commitment" validator
- [x] Cả 2 tool implement được trong 1 tuần ✅

---

## R3 — RITUAL (hàng tuần)

**Ritual:** Every **Monday 9:00 AM** — "AI Output Spot-Check" (15 phút)

**Quy trình:**
1. Mở Helicone dashboard → filter 7 ngày qua → sort by `flagged`
2. Review top 5 AI responses bị flag hoặc có rating thấp từ user
3. Với mỗi response: đúng hay sai? Nếu sai → update knowledge base ngay trong buổi
4. Ghi tóm tắt vào `notion.so/taskmind/weekly-ai-review` (3 dòng: found / fixed / watch)

**1 câu hỏi Founder hỏi Customer mỗi tuần:**
> *"Tuần này có lúc nào AI của bọn em trả lời khiến bạn không chắc chắn hoặc phải hỏi lại không? Kể chi tiết giúp mình."*

**1 câu hỏi Founder hỏi Team:**
> *"Có prompt hoặc edge case nào bạn thấy AI đang xử lý không nhất quán mà chưa report không?"*

---

## Self-Check Cuối

- [x] Tổng cost Rails = **$25/tháng** (dưới $500/tháng ✅)
- [x] Ritual implement được trong **1 tuần** (Helicone + Guardrails setup ≤ 4 giờ ✅)
- [x] Rules đủ 4 dòng: Cấm cụ thể / Allowed alternative / Hậu quả / Update mechanism ✅
- [x] Rails có vendor name + cost cụ thể ✅
- [x] Ritual có question cụ thể cho customer và team ✅
