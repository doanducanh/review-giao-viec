---
name: review-giao-viec
description: Review kết quả AI agent đã làm theo prompt giao việc (file giao-viec.md), tự chạy lại các ca kiểm tra, ghi review.md gồm "Cần sửa" và "Lưu ý", rồi in một prompt ngắn để giao agent sửa tiếp, hoặc báo là sẵn sàng commit. Dùng khi người dùng nói "review giao việc", "/review-giao-viec", "agent làm xong rồi, review đi", "xem agent làm thế nào".
---

# Review giao việc

Đầu vào: repo có thay đổi chưa commit do agent làm theo prompt trong `giao-viec.md` (do skill `giao-viec` tạo). Đầu ra: `review.md` và một prompt ngắn in trong khối ```` ```text ````, hoặc câu báo "sẵn sàng commit".

## Bước 1: Đọc

- Tìm thư mục gốc repo (`git rev-parse --show-toplevel`). Đọc `giao-viec.md` ở đó: đây là yêu cầu gốc, gồm phạm vi, cách sửa và các ca kiểm tra.
  - Không có `giao-viec.md`: hỏi người dùng yêu cầu gốc là gì (hoặc lấy từ cuộc trò chuyện nếu có), không đoán.
- `git status`, `git diff`: xem agent đã sửa gì.
- Đọc `review.md` cũ nếu có (agent tự review, hoặc lần review trước) và báo cáo agent nếu người dùng dán vào.

## Bước 2: Đánh giá

Review theo skill `code-review` (`~/.claude/skills/code-review/SKILL.md`), thêm các điểm sau:

- **Đúng yêu cầu:** làm đủ từng mục trong `giao-viec.md` chưa. Có làm lố phạm vi không (sửa file ngoài phạm vi, refactor, đổi luồng phải giữ nguyên).
- **Tự kiểm tra lại, không tin hẳn báo cáo của agent:** chạy lại các ca trong mục "Kiểm tra" của `giao-viec.md` (WP-CLI, test, trình duyệt nếu cần). Thử thêm ca biên mà prompt chưa nghĩ tới. Dọn dữ liệu tạm sau khi chạy.
- **Prompt gốc sai thì nói rõ:** nếu kết quả mong đợi trong `giao-viec.md` hóa ra sai, ghi vào mục "Lưu ý", không bắt agent sửa theo cái sai.
- **Gọn nhất:** code có thể bớt dòng mà vẫn đúng không (người review cuối thường cắt PR về mức tối thiểu).

## Bước 3: Ghi review.md

Ghi đè `review.md` ở gốc repo, tiếng Việt, câu ngắn. Chỉ ghi điểm có vấn đề; mục nào trống thì bỏ.

```markdown
# Review: <branch>

## Cần sửa
1. `<file:dòng>`: <sai gì, vì sao, sửa thành gì>. <Cách kiểm tra sau khi sửa.>

## Lưu ý (không cần sửa)
- <hành vi đổi nhưng đúng, giới hạn có sẵn, chỗ prompt gốc ghi sai>

## Chưa kiểm tra được
- <lệnh không chạy được và lỗi nguyên văn>
```

Mỗi mục "Cần sửa" phải đủ để agent làm được mà không cần hỏi lại: file, dòng, sửa thành gì, kiểm tra thế nào.

## Bước 4: Kết quả

- **Có mục "Cần sửa":** in prompt ngắn. Không nhắc lại những gì đã có trong `giao-viec.md` (chuẩn code, skill, cấm git, môi trường):

  ```text
  Repo: <đường dẫn tuyệt đối repo>, branch <branch> (đang checkout).
  Đọc giao-viec.md (yêu cầu gốc, vẫn áp dụng) và review.md ở thư mục gốc repo. Sửa theo mục "Cần sửa" trong review.md. Mục "Lưu ý" không cần sửa.
  Xong thì báo: đã sửa gì, đã chạy kiểm tra nào và kết quả.
  ```

  Chỉ thêm dòng vào prompt khi có điều mới mà hai file chưa nói (ví dụ: lần này chỉ được sửa file test).
- **Không có mục "Cần sửa":** báo "sẵn sàng commit" và hỏi người dùng có commit không (theo skill `commit`).

## Quy tắc

- Không tự sửa code của agent, trừ khi người dùng bảo. Việc sửa giao lại cho agent.
- Không commit `giao-viec.md`, `review.md`.
- Không tự gửi prompt đi đâu, không tạo session/agent. Chỉ in ra cho người dùng.
- Sau khi in, nói ngắn 1–2 câu: đã chạy lại ca kiểm tra nào, còn gì chưa kiểm tra được.
