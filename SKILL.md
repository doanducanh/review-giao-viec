---
name: review-giao-viec
description: Review kết quả AI agent đã làm theo giao-viec.md, tự chạy lại các ca kiểm tra, ghi kết quả vào review-giao-viec.md ("Cần sửa", "Lưu ý"), rồi đưa một câu ngắn để giao agent sửa tiếp, hoặc báo sẵn sàng commit. Dùng khi người dùng nói "review giao việc", "/review-giao-viec", "agent làm xong rồi, review đi", "xem agent làm thế nào".
---

# Review giao việc

Đầu vào: thay đổi do agent làm theo `giao-viec.md` (skill `giao-viec` tạo), hoặc sửa theo `review-giao-viec.md` của lần review trước.
Đầu ra: file `review-giao-viec.md` ở gốc repo (ghi đè nếu đã có, không commit). Không đụng vào `review.md`: đó là kết quả agent tự review.

## Các bước

1. **Xác định đang review lần nào.** Xem `giao-viec.md`, `review-giao-viec.md`, `git status`, `git diff`, `git log` ở gốc repo:
   - **Chưa làm xong `giao-viec.md`** (chưa có thay đổi nào, hoặc còn thiếu mục): báo người dùng còn thiếu gì. Chưa có thay đổi nào thì dừng ở đây.
   - **Lần đầu:** làm xong rồi, chưa có `review-giao-viec.md` của task này. Review toàn bộ theo `giao-viec.md`.
   - **Lần sau:** đã có `review-giao-viec.md` của task này, tức là agent đã được giao sửa theo file đó. Đọc file này **trước khi ghi đè**, rồi kiểm tra từng mục "Cần sửa" theo bước 3.
   - `review-giao-viec.md` ghi branch khác hoặc nói về task khác: là file cũ, coi như lần đầu.
   - Phần làm trước có thể đã commit: xem cả `git diff origin/<master>...HEAD`, không chỉ thay đổi chưa commit.
2. **Đọc** ở gốc repo (`git rev-parse --show-toplevel`):
   - `giao-viec.md`: yêu cầu gốc. Không có thì hỏi người dùng hoặc lấy từ cuộc trò chuyện, không đoán.
   - `plan.md` nếu có: các bước và ca kiểm tra, đối chiếu cùng `giao-viec.md` (khác nhau thì theo `giao-viec.md`). Xem agent đã tick checklist đúng với việc đã làm chưa.
   - `git status`, `git diff`: agent đã sửa gì.
   - `review.md` của agent và báo cáo agent (nếu người dùng dán vào).
3. **Đánh giá** theo skill `code-review` (`~/.claude/skills/code-review/SKILL.md`), thêm:
   - Lần sau: với từng mục "Cần sửa" của file cũ, xác định đã sửa đúng, sửa chưa đúng, hay chưa sửa, bằng cách đọc code và chạy lại ca kiểm tra của mục đó. Mục "Chưa kiểm tra được" của file cũ thì thử kiểm tra lại. Sau đó xem phần sửa có gây lỗi mới không.
   - Làm đủ từng mục trong `giao-viec.md` chưa, có làm lố phạm vi không.
   - Tự chạy lại các ca trong mục "Kiểm tra" (WP-CLI, test, trình duyệt nếu cần), thử thêm ca biên. Không tin hẳn báo cáo của agent. Dọn dữ liệu tạm sau khi chạy.
   - Kết quả mong đợi trong `giao-viec.md` hóa ra sai: ghi vào "Lưu ý", không bắt agent sửa theo cái sai.
   - Code có thể gọn hơn mà vẫn đúng không.
4. **Ghi `review-giao-viec.md`** theo khung bên dưới. Lần sau thì ghi đè: mục đã sửa đúng thì bỏ, mục chưa đạt thì giữ lại và ghi rõ còn sai gì, thêm lỗi mới nếu có.
5. **Báo người dùng:**
   - Có mục "Cần sửa": đưa câu để gửi agent, trong khối ```` ```text ````:
     `Đọc <đường dẫn tuyệt đối repo>/review-giao-viec.md và sửa theo mục "Cần sửa", sửa xong thì chạy lại code review như trong file. Yêu cầu trong giao-viec.md vẫn áp dụng.`
     Chỉ thêm ý khi có điều mới mà hai file chưa nói.
   - Không có: báo sẵn sàng commit, hỏi người dùng có commit không (theo skill `commit`).
   - Lần sau: nói rõ mấy mục "Cần sửa" đã đạt, mục nào chưa đạt.
   - 1–2 câu: đã chạy lại ca nào, còn gì chưa kiểm tra được.

## Khung review-giao-viec.md

Tiếng Việt, câu ngắn. Chỉ ghi điểm có vấn đề; mục trống thì bỏ. Mỗi mục "Cần sửa" phải đủ để agent làm mà không cần hỏi lại.

**Không chỉ cách sửa** trong "Cần sửa": nêu lỗi, cách tái hiện, yêu cầu đạt được, điều phải giữ nguyên; không ghi code mẫu.
- Yêu cầu ghi cho cả nhóm lỗi, không chỉ ví dụ vừa tìm thấy (ví dụ "dữ liệu sai dạng không được làm chết request, với mọi type", không phải chỉ liệt kê các type đã gặp).
- Bẫy đã biết thì ghi thành kết quả phải giữ. Claude nên tự thử một cách sửa trên bản sao để chắc yêu cầu làm được, nhưng không đưa code đó vào file.
- Ghi thẳng cách sửa khi: việc nhỏ chỉ có một cách làm (chính tả, CHANGELOG, code thừa, dữ liệu test); cách làm đã được người dùng hoặc người review chốt (ghi kèm ai chốt); hoặc agent đã sửa mục đó một lần mà chưa đạt.

Có "Cần sửa" thì luôn kèm mục "Sau khi sửa xong". Thay `<skills>` bằng đường dẫn tuyệt đối của `$HOME/.claude/skills`.

```markdown
# Review giao việc: <branch>

## Cần sửa
1. `<file:dòng>`: <sai gì, vì sao>.
   - Tái hiện: <làm gì → hiện ra gì>.
   - Yêu cầu: <kết quả phải đạt, cho cả nhóm lỗi>.
   - Phải giữ nguyên: <hành vi đang đúng, chỗ dễ hỏng khi sửa>.
   - Kiểm tra: <test cần có, lệnh chạy>. Test mới phải fail trên code cũ.
2. (Việc nhỏ chỉ có một cách làm) `<file:dòng>`: <sai gì, sửa thành gì>.

Tự chọn cách sửa cho các mục không ghi sẵn cách: so sánh ít nhất 2 cách, chọn cách ít thay đổi nhất mà đạt đủ yêu cầu. Tự rà xem lỗi cùng loại còn ở chỗ nào khác trong phần code của task. Báo cáo ghi rõ đã chọn cách nào, vì sao.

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
