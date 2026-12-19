---
name: review-giao-viec
description: Review kết quả AI agent đã làm theo giao-viec.md, tự chạy lại các ca kiểm tra, ghi kết quả vào review-giao-viec.md ("Cần sửa", "Lưu ý"), rồi đưa một câu ngắn để giao agent sửa tiếp, hoặc báo sẵn sàng commit. Dùng khi người dùng nói "review giao việc", "/review-giao-viec", "agent làm xong rồi, review đi", "xem agent làm thế nào".
---

# Review giao việc

Đầu vào: thay đổi chưa commit do agent làm theo `giao-viec.md` (skill `giao-viec` tạo).
Đầu ra: file `review-giao-viec.md` ở gốc repo (ghi đè nếu đã có, không commit). Không đụng vào `review.md`: đó là kết quả agent tự review.

## Các bước

1. **Đọc** ở gốc repo (`git rev-parse --show-toplevel`):
   - `giao-viec.md`: yêu cầu gốc. Không có thì hỏi người dùng hoặc lấy từ cuộc trò chuyện, không đoán.
   - `plan.md` nếu có: các bước và ca kiểm tra, đối chiếu cùng `giao-viec.md` (khác nhau thì theo `giao-viec.md`). Xem agent đã tick checklist đúng với việc đã làm chưa.
   - `git status`, `git diff`: agent đã sửa gì.
   - `review.md` của agent và báo cáo agent (nếu người dùng dán vào).
2. **Đánh giá** theo skill `code-review` (`~/.claude/skills/code-review/SKILL.md`), thêm:
   - Làm đủ từng mục trong `giao-viec.md` chưa, có làm lố phạm vi không.
   - Tự chạy lại các ca trong mục "Kiểm tra" (WP-CLI, test, trình duyệt nếu cần), thử thêm ca biên. Không tin hẳn báo cáo của agent. Dọn dữ liệu tạm sau khi chạy.
   - Kết quả mong đợi trong `giao-viec.md` hóa ra sai: ghi vào "Lưu ý", không bắt agent sửa theo cái sai.
   - Code có thể gọn hơn mà vẫn đúng không.
3. **Ghi `review-giao-viec.md`** theo khung bên dưới.
4. **Báo người dùng:**
   - Có mục "Cần sửa": đưa câu để gửi agent, trong khối ```` ```text ````:
     `Đọc <đường dẫn tuyệt đối repo>/review-giao-viec.md và sửa theo mục "Cần sửa", sửa xong thì chạy lại code review như trong file. Yêu cầu trong giao-viec.md vẫn áp dụng.`
     Chỉ thêm ý khi có điều mới mà hai file chưa nói.
   - Không có: báo sẵn sàng commit, hỏi người dùng có commit không (theo skill `commit`).
   - 1–2 câu: đã chạy lại ca nào, còn gì chưa kiểm tra được.

## Khung review-giao-viec.md

Tiếng Việt, câu ngắn. Chỉ ghi điểm có vấn đề; mục trống thì bỏ. Mỗi mục "Cần sửa" phải đủ để agent làm mà không cần hỏi lại.

Có "Cần sửa" thì luôn kèm mục "Sau khi sửa xong". Thay `<skills>` bằng đường dẫn tuyệt đối của `$HOME/.claude/skills`.

```markdown
# Review giao việc: <branch>

## Cần sửa
1. `<file:dòng>`: <sai gì, vì sao, sửa thành gì>. <Kiểm tra thế nào sau khi sửa.>

## Sau khi sửa xong
Chạy lại code review một lần nữa trên toàn bộ thay đổi của task, theo <skills>/code-review/SKILL.md. Sửa lỗi tìm thấy, cập nhật kết quả vào `review.md`, rồi mới báo cáo.

## Lưu ý (không cần sửa)
- <hành vi đổi nhưng đúng, giới hạn có sẵn, chỗ giao-viec.md ghi sai>

## Chưa kiểm tra được
- <lệnh không chạy được và lỗi nguyên văn>
```

## Quy tắc

- Không tự sửa code của agent, trừ khi người dùng bảo.
- Không commit `giao-viec.md`, `review.md`, `review-giao-viec.md`.
- Không tự gửi đi đâu, không tạo session/agent.
