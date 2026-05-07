# Incident Playbook — TaskMind AI
**Workshop 3 | Day 21**
**Startup:** TaskMind AI — AI Chief of Staff cho Project Manager SME Việt Nam

> **Thiết kế để Founder mệt lúc 3h sáng vẫn làm theo được — từng bước, không cần suy nghĩ.**

---

## 🚨 TÌNH HUỐNG

> *9h30 sáng. Customer tweet screenshot: AI digest của TaskMind vừa báo "Sprint 3: ON TRACK" — nhưng thực tế team đó đang block 2 ngày, delivery trễ 5 ngày. 200 retweets trong 30 phút. Đang có signal viral.*

---

## BƯỚC 1 — VERIFY (3 phút)

**Mục tiêu: Xác nhận bug thật hay không trước khi phản ứng.**

### Check log ở đâu?

1. **Helicone Dashboard** (`app.helicone.ai`) → Filter theo `user_id` của customer đó → Tìm request digest buổi sáng → Xem raw AI output
2. **Supabase / Database** → Query bảng `digest_logs` theo `company_id` + `date = today` → Xem dữ liệu Jira đầu vào tại thời điểm generate
3. **Jira API log** → Check `GET /sprint/{sprintId}` call lúc digest được tạo → So sánh `status` field lúc đó vs hiện tại

### Cách verify nhanh: Thật hay photoshop?

```
1. Vào Helicone → tìm request_id khớp với timestamp trong screenshot
2. Nếu có request_id → BUG THẬT → chuyển sang Bước 2 ngay
3. Nếu KHÔNG có request_id tại timestamp đó → Photoshop/fake
   → Reply tweet: "Chúng tôi đã kiểm tra log hệ thống,
     không có request nào tại thời điểm này.
     DM để chúng tôi hỗ trợ xác minh."
```

**Thời gian tối đa cho Bước 1: 3 phút.** Nếu quá 3 phút chưa verify → assume là thật và chuyển sang Bước 2.

---

## BƯỚC 2 — STOP THE BLEEDING (5 phút)

**Chọn 1 trong 4 options:**

| Option | Hành động | Khi nào dùng |
|---|---|---|
| **HARD STOP** | Tắt hoàn toàn AI digest cho tất cả user | Bug ảnh hưởng toàn bộ hệ thống |
| **SOFT STOP** | Pause digest cho company bị ảnh hưởng, giữ user khác | Bug isolated 1 company |
| **BLOCK** | Block Jira integration, switch sang manual digest | Bug từ data Jira sai |
| **TIGHTEN** | Thêm disclaimer bắt buộc "Verify with Jira before acting" | Bug nhẹ, AI không sai hẳn |

### ✅ Quyết định cho tình huống này: **SOFT STOP**

**Lý do:** Bug chỉ xảy ra với 1 customer cụ thể (sprint data sai) → không cần tắt toàn hệ thống. Pause digest cho company đó, giữ service 46 PM còn lại. Điều này bảo vệ revenue 97% user không bị ảnh hưởng trong khi xử lý incident.

**Lệnh thực hiện ngay:**
```bash
# Set company pause flag trong Supabase
UPDATE companies SET digest_paused = true, paused_reason = 'incident-2026-05-07'
WHERE company_id = '[ID của company bị ảnh hưởng]';
```
*Thực hiện trong: 2 phút*

---

## BƯỚC 3 — CUSTOMER COMM (5 phút)

**DM cụ thể cho customer bị ảnh hưởng:**

---

> **[DM — Founder personal account]**
>
> Chị [Tên], em là Tiến — founder TaskMind.
>
> Em vừa xem log và xác nhận: AI digest sáng nay của team chị hiển thị sai status Sprint 3. Đây là lỗi của bọn em — data Jira được pull lúc 6h sáng trước khi team update block status lúc 8h.
>
> Bọn em đã pause digest cho account chị ngay lúc 9h35 để không xảy ra thêm. Em đang fix root cause trong 2 giờ tới và sẽ update chị lúc 11h30.
>
> **Compensation cụ thể:** Bọn em miễn phí 2 tháng subscription tiếp theo cho team chị (trị giá 2 × 990K = 1.98 triệu VND) — không cần chị làm gì thêm, em tự apply vào account.
>
> Chị có thể cho em biết sprint này delay bao lâu và có cần bọn em support gì thêm không?
>
> — Tiến | TaskMind AI | 0912-xxx-xxx

---

**Checklist DM:**
- [x] Founder personal voice (không phải support bot)
- [x] Acknowledge lỗi cụ thể (data pull timing)
- [x] Timeline fix rõ ràng (2 giờ)
- [x] Compensation cụ thể (2 tháng free, số tiền cụ thể)
- [x] Hỏi thêm để hiểu thiệt hại thực tế

---

## BƯỚC 4 — PUBLIC RESPONSE (2 phút)

**1 tweet từ founder account (dưới 280 ký tự):**

> TaskMind AI sáng nay có bug: digest báo sai sprint status do data pull sớm hơn team update. Chúng tôi đã pause cho account bị ảnh hưởng lúc 9:35. Fix đang chạy, done lúc 11:30. DM nếu bạn bị ảnh hưởng — tôi đọc ngay. — Tiến, Founder

*(267 ký tự ✅)*

**Checklist tweet:**
- [x] Acknowledge lỗi thật (không defensive)
- [x] Giải thích nguyên nhân cụ thể (data pull timing)
- [x] Thời gian fix cụ thể (11:30)
- [x] CTA rõ (DM founder trực tiếp)
- [x] Founder ký tên — không phải "TaskMind Team"

---

## POST-INCIDENT (trong 24h)

- [ ] 11:30 — Update tweet: "Fixed. Root cause: thêm 30 phút delay buffer để Jira sync đủ trước khi generate digest. Digest resume từ sáng mai."
- [ ] EOD — Gửi Post-Mortem ngắn cho tất cả user pilot qua email (3 đoạn: happened / fixed / prevented)
- [ ] Tuần sau — Add test case này vào weekly AI spot-check ritual

---

*Playbook version 1.0 — 2026-05-07 | Update khi có incident mới*
