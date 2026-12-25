# Second Brain với Obsidian và Codex

Hướng dẫn dựng một kho kiến thức Markdown cá nhân. Bạn chọn tài liệu, Codex tổng hợp và cập nhật wiki, còn Obsidian giúp đọc ghi chú và lần về nguồn. Bản đầu hoàn thành khi một ghi chú đi qua đủ ba bước ingest, query và lint. [LLM Wiki — Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

## 1. Chuẩn bị vault

1. Tạo một thư mục trống `vault/` và thêm cấu trúc bên dưới. Tạo `wiki/index.md` để điều hướng và `wiki/log.md` để ghi lịch sử cập nhật.
2. Trong Obsidian, mở **Manage Vaults…** → **Open folder as vault**, chọn `vault/` và mở `wiki/index.md`. [Obsidian Help — Manage vaults](https://obsidian.md/help/Files%2Band%2Bfolders/Manage%2Bvaults)
3. Trong Codex desktop, tạo hoặc chọn project cục bộ với `vault/` làm thư mục chính. Mở chat trong project, nhờ Codex xác nhận đường dẫn làm việc và tóm tắt quy tắc trong `AGENTS.md`. [ChatGPT Learn — Local projects](https://learn.chatgpt.com/docs/projects#use-local-projects-for-folders-and-codebases) · [Codex — AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

```text
vault/
├── AGENTS.md
├── raw-source/
└── wiki/
    ├── index.md
    └── log.md
```

### Quy tắc khởi đầu cho `AGENTS.md`

1. **Nguồn gốc.** Giữ nguyên bản gốc trong `raw-source/`. Kiểm tra trùng trước khi tạo tóm tắt. Dẫn về heading hoặc đoạn làm căn cứ cho từng ý chính.
2. **Wiki.** Viết tóm tắt trong `wiki/sources/`. Tạo `wiki/concepts/`, `wiki/entities/` và `wiki/syntheses/` khi có nội dung phù hợp. Nối các ghi chú bằng `[[ten-note]]` và dẫn nguồn gốc bằng liên kết Markdown tương đối.
3. **Mục lục và nhật ký.** Cập nhật `wiki/index.md` để tìm được nội dung theo chủ đề. Sau khi kiểm tra liên kết và nguồn gốc, nối một mục vào `wiki/log.md` ghi ngày, việc đã làm và các file đã cập nhật.
4. **Trả lời và kiểm tra.** Đọc mục lục, đối chiếu nguồn và ghi rõ suy luận hoặc điểm chưa biết. Khi lint, rà liên kết hỏng, nguồn thiếu, ghi chú trùng và nội dung cần xác minh.

Nếu cần metadata thống nhất, dùng YAML với các trường `type`, `created`, `updated`, `domains` và `tags`. Với trang tóm tắt nguồn, thêm `source_path`, `source_date` và `ingested`.

## 2. Chạy thử với một ghi chú

Chọn một ghi chú học tập hoặc tài liệu bạn được phép sử dụng. Thay `note-bai-hoc.md` trong ví dụ bằng tên file của bạn.

### Ingest — thêm nguồn

Đặt ghi chú trong `vault/raw-source/` và chạy prompt dưới đây trong Codex.

> Đọc AGENTS.md và ingest `raw-source/note-bai-hoc.md`. Kiểm tra nguồn trùng, giữ nguyên file gốc, ghi các ý chính có dẫn chứng và nối tới ghi chú liên quan nếu có. Cập nhật mục lục, kiểm tra các file vừa sửa và ghi kết quả vào nhật ký.

### Query — hỏi lại kho kiến thức

> Dựa vào wiki và ghi chú vừa thêm, giải thích một khái niệm chính bằng ví dụ. Dẫn về đúng đoạn nguồn và chỉ rõ điều tài liệu chưa trả lời. Trả lời trong chat.

Trong Obsidian, mở tóm tắt từ mục lục, theo liên kết về bản gốc và đối chiếu một ý trong câu trả lời. Nếu có kết luận đáng dùng lại, lưu nó vào trang wiki phù hợp.

### Lint — kiểm tra phần vừa đổi

> Kiểm tra các trang vừa cập nhật. Rà liên kết giữa ghi chú, đường dẫn về nguồn, metadata theo AGENTS.md, mục lục và khả năng trùng nguồn. Báo mục nào cần kiểm tra bằng tay và ghi kết quả vào nhật ký.

## 3. Checklist nghiệm thu

- [ ] Obsidian và Codex cùng mở đúng thư mục. Từ mục lục mở được bản tóm tắt vừa tạo.
- [ ] Bản gốc còn nguyên. Dẫn chứng trong tóm tắt mở được và khớp nội dung nguồn.
- [ ] Một câu hỏi thực tế được trả lời bằng dẫn chứng kiểm tra được.
- [ ] Lint xác nhận các liên kết mới hợp lệ. Ingest lại cùng file chỉ giữ một trang tóm tắt và một mục nhật ký ingest.

## Tài liệu tham khảo

- [LLM Wiki — Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [How to Build an AI Second Brain with Claude and Obsidian — Ray Fu](https://www.raycfu.com/guides/claude-obsidian-ai-second-brain)
