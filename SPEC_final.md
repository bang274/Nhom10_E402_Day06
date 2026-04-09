# SPEC final

# 1. AI Product Canvas (Value / Trust / Feasibility)

| Value | **Trust** | **Feasibility** |
| --- | --- | --- |
| **User nào?**  <br>→ Dev (tạo PR), Reviewer / Tech Lead (duyệt PR)  
**Pain là gì?**  → Dev: Viết PR description qua loa, thiếu context → Reviewer: Đọc diff tốn thời gian, khó hiểu intent tổng thể. 
 **AI làm gì?**  → Auto-generate PR description → Summarize git diff (bullet points)  → Highlight potential risks → Gửi notification có context | **Khi AI sai → user bị gì?** → Nhẹ: Tóm tắt thiếu ý, sai terminology → Nặng: Miss critical risk → bug lọt production 
**Sửa như thế nào?** → Dev phải review trước khi submit PR  → Reviewer có thể downvote / chỉnh sửa summary → Hiển thị confidence (High / Medium / Low) **Learning signal?**  → Acceptance rate (Dev có chỉnh nhiều không) → Downvote / feedback từ Reviewer → Edit distance giữa draft và final | **Cost?** → Token cost (diff lớn)  → Server (webhook + queue)  → Integration (GitHub, Slack) 
**Latency?** → Cần near real-time (<30s) **Risk chính?**  → Context limit (PR lớn) → Security (leak code) → API rate limit 
**Khả thi?** → Có thể triển khai với LLM + queue + chunking |

**Positioning:** Augmentation (Decision Support, không tự động hóa hoàn toàn)

---

# 2. User Stories (4 paths)

## Hỗ trợ viết PR

| Path | Câu hỏi thiết kế | Mô tả |
| --- | --- | --- |
| Happy | User thấy gì? Flow kết thúc? | AI auto-fill PR description rõ ràng → user accept → tạo PR |
| Low-confidence | System báo sao? | Hiện 2 version (technical / business) → user chọn |
| Failure | User biết sai thế nào? | Nội dung không khớp code → user regenerate / xoá |
| Correction | User sửa ra sao? | Edit trực tiếp → lưu để cá nhân hóa |

---

## Tóm tắt PR

| Path | Câu hỏi thiết kế | Mô tả |
| --- | --- | --- |
| Happy | User thấy gì? | Summary dạng bullet → hiểu nhanh không cần đọc hết diff |
| Low-confidence | System báo sao? | Hiển thị "chỉ chắc ~60%" → cho expand chi tiết |
| Failure | User biết sai thế nào? | Miss risk → reviewer phát hiện khi đọc code → downvote |
| Correction | User sửa ra sao? | Reviewer bổ sung → system update summary |

---

## Gửi thông báo

| Path | Câu hỏi thiết kế | Mô tả |
| --- | --- | --- |
| Happy | Flow kết thúc? | Slack noti + summary + link → click review |
| Low-confidence | System báo sao? | "AI đang phân tích..." → user có thể xem raw diff |
| Failure | User biết sai? | Sai channel / lỗi link → retry webhook |
| Correction | User sửa ra sao? | Config lại rule notify → lưu preference |

---

# 3. Eval Metrics (Đo lường)

### Metric 1: Acceptance Rate

- **Signal:** Implicit
- **Cách đo:** % PR accept hoặc edit <20%
- **Target:** >70%
- **Red flag:** <40%

---

### Metric 2: Risk Assessment Precision

- **Loại:** Precision (ưu tiên hơn recall)
- **Cách đo:** PR AI đánh "low risk" nhưng thực tế lỗi nặng
- **Target:** >90% precision
- **Red flag:** 1 critical miss

---

### Metric 3: Latency

- **Cách đo:** Webhook → summary/noti
- **Target:** <30s
- **Red flag:** >2 phút hoặc >15% fail do context limit

---

# 4. Top 3 Failure Modes

### 1. Hallucination

- **Trigger:** Diff phức tạp, thiếu context
- **Hậu quả:** AI mô tả sai logic → reviewer hiểu sai
- **Mitigation:**
    - Strict diff-based summarization
    - Label "AI-generated"
    - Cho user verify

---

### 2. Secret Leakage

- **Trigger:** Dev push API key / secret
- **Hậu quả:** Lộ thông tin nhạy cảm qua API
- **Mitigation:**
    - Regex masking local
    - Warning trong output

---

### 3. Context Limit

- **Trigger:** PR quá lớn (> context window)
- **Hậu quả:** Mất thông tin → summary sai
- **Mitigation:**
    - Chunk diff
    - Summarize từng phần → aggregate

---

# 5. ROI (3 kịch bản)

*(1 giờ = $30)*

|  | Conservative | Realistic | Optimistic |
| --- | --- | --- | --- |
| Assumption | 100 user, 60% hài lòng | 500 user, 80% | 2000 user, 90% |
| Cost | $50 | $200 | $500 |
| Benefit | $60 (2h saved) | $240 (8h) | $600 + retention |
| Net | +$10 | +$40 | +$100 |

---

### Kill Criteria

- Cost > Benefit trong **2 tháng liên tục**

---

# 6. Mini AI Spec (1 trang)

## Input

- GitHub Webhook (`pull_request`)

---

## Pipeline

1. **Extract**
    - Lấy diff qua GitHub API
2. **Filter**
    - Remove file không cần thiết
    - Mask sensitive data
3. **Chunking**
    - Split nếu vượt context
4. **LLM Processing**
    - Prompt role: Tech Lead
    - Tasks: summarize, detect risk
5. **Post-process**
    - Format Markdown / Slack Block

---

## Output

- **GitHub**
    - PR description (auto)
    - Comment summary + risk
- **Slack / Discord**
    - Notification card
    - Summary + CTA "Review Now"

---

## Key Technical Decisions

- Queue xử lý webhook (tránh rate limit)
- Chunk + hierarchical summarization
- Confidence scoring
- Feedback loop (learning signal)

---

## Final Insight

- Core value không nằm ở viết PR
- Nằm ở: **giảm cognitive load + highlight risk**

→ Nếu phải ưu tiên:

**Risk Detection > Summarization > PR Writing**