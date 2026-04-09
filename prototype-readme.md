# Team Members
- Trần Khánh Bằng 2A202600458 
- Đỗ Hải Nam 2A202600038 
- Trần Thái Thịnh  2A202600310 
- Nguyễn Văn Thạch 2A202600237 
- Lê Trung Anh Quốc  2A202600108 
- Nguyễn Đức Cường 2A202600147

# Prototype

![[Pasted image 20260409224514.png]]
# Prototype – PR Intelligence Agent Platform

## Mô tả
Hệ thống tự động hóa việc tóm tắt và đánh giá rủi ro Pull Request (PR). AI tự động phân tích git diff, tóm tắt các thay đổi quan trọng, phát hiện rủi ro bảo mật/hiệu năng và gửi thông báo Real-time tới Slack/Discord, giúp các kỹ sư nắm bắt ngữ cảnh nhanh chóng mà không cần đọc từng dòng code.

## Level: Functional Prototype
- Luồng chính chạy thật với Gemini API: Nhận webhook → Phân tích code → Gửi thông báo.
- Giao diện Console hiển thị tiến trình phân tích và nhật ký suy luận của Agent.
- Tích hợp gửi thông báo đa kênh kèm nhãn phân loại rủi ro (High/Medium/Low).

## Links
- Prototype: [RepoCode](https://github.com/baeGil/lab_6_hackathon.git)
- Prompt test log: xem file `prototype/prompt-tests.md`
- Video demo (backup): [Link Demo](https://drive.google.com/file/d/1JUjRvzjEyiQOX874nw_pGUVXeyxgdjyb/view?usp=drive_link)

## Tools
- **UI**: Next.js, Shadcn/UI, Lucide Icons.
- **AI/Orchestration**: Google Gemini 2.0 Flash (via AI Studio), LangGraphJS, Inngest.
- **Infrastructure**: GitHub Webhooks, Slack/Discord API.

## Phân công

| Thành viên | Phần | Output |
| :--- | :--- | :--- |
| Trần Thái Thịnh | AI Engine & Heuristics | `packages/ai-core`, AI Provider, Prompt Engineering |
| Đỗ Hải Nam | AI Agent Orchestration | `packages/ai-graph`, LangGraphJS State machine |
| Nguyễn Đức Cường | GitHub Integration | `packages/integrations/github`, GitHub API logic |
| Nguyễn Văn Thạch | Messaging & Delivery | `packages/integrations` (Slack, Discord), `packages/workflows` |
| Trần Khánh Bằng | Frontend & Console | `apps/web`, Real-time Monitoring UI |
| Lê Trung Anh Quốc  | BackEnd & API | `packages/test-harness`, `packages/observability` |
