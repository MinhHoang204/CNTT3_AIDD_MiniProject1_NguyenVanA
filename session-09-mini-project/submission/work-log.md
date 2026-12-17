# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): expenses.
Bản Antigravity: Không áp dụng; thực hiện trong Copilot SDK in VS Code.
Mô hình agent đã dùng: custom agent `general-purpose`; model cụ thể không được runtime công bố.
Preset quyền (Settings > General > Global Permissions > Permission preset): Không áp dụng/không quan sát được trong môi trường này.
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Chưa ghi nhận.

## 1. Nhật ký làm việc với agent (AI-2)

Mỗi lượt gửi cho agent một dòng, đánh số 1, 2, 3... theo thứ tự gửi. Cột Bước ghi `Brainstorm`, `Plan` hoặc `Task k` (ví dụ `Task 3`). Lượt Brainstorm là các lượt hỏi đáp tới khi agent ghi spec; lượt Plan và lượt đầu của mỗi task gửi ở một hội thoại mới. Cột "Agent đáp" tóm tắt câu agent hỏi (giữ dấu ?), điều agent đề xuất, hoặc việc agent đã làm (tệp nào, lệnh nào, kết quả agent báo). Cột "Quyết định chốt" ghi điều đã chốt sau lượt đó (để trống nếu chưa chốt gì).

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Lời giao mở hỏi đáp nguyên văn. | Hỏi: “Bạn muốn lệnh tính ngân sách hằng ngày áp dụng cho phạm vi nào?” Đề xuất phạm vi tất cả danh mục mặc định và có thể chọn riêng một danh mục. | Chọn A: toàn bộ danh mục mặc định, cho phép chỉ định một danh mục. |
| 2 | Brainstorm | Chọn phạm vi mặc định toàn bộ, cho phép chọn riêng một danh mục. | Hỏi: “Nếu đã vượt hạn mức, ngân sách còn lại mỗi ngày nên hiển thị thế nào?” Khuyên hiển thị 0 và nói rõ số tiền vượt. | Chọn A: hiển thị 0 đ/ngày, báo rõ khoản vượt. |
| 3 | Brainstorm | Chọn 0 đ/ngày và nêu số vượt cho danh mục đã quá hạn mức. | Hỏi: “Khi chia số tiền còn lại cho số ngày, có tính cả hôm nay không?” Khuyên tính cả hôm nay tới hết tháng. | Chọn A: gồm hôm nay và ngày cuối tháng. |
| 4 | Brainstorm | Chọn cả hôm nay trong số ngày còn lại. | Hỏi: “Ở chế độ mặc định, bạn muốn kết quả hiển thị ra sao?” Khuyên từng danh mục và thêm tổng mỗi ngày. | Chọn A: mặc định hiển thị từng mục và tổng; lọc theo danh mục thì chỉ mục đó. |
| 5 | Brainstorm | Chọn hiển thị từng danh mục, tổng/ngày; khi lọc chỉ hiện danh mục. | Hỏi: “Với số lẻ, cách làm tròn đến nghìn nên áp dụng thế nào?” Khuyên làm tròn từng mục rồi cộng để các dòng khớp. | Chọn A: làm tròn tới 1.000 đồng, 500 làm tròn lên; tổng bằng tổng các dòng. |
| 6 | Brainstorm | Chọn làm tròn mỗi mục tới nghìn rồi cộng các mục đã làm tròn. | Đề xuất lệnh riêng `daily [mã danh mục]`, giữ nguyên bốn lệnh hợp đồng; tóm tắt công thức và phạm vi. Hỏi: “Điều gì sai hoặc còn thiếu?” | Xác nhận thiết kế, yêu cầu tiêu chí đầu ra/lỗi cụ thể và ghi spec rồi dừng. |
| 7 | Brainstorm | Xác nhận thiết kế; yêu cầu spec chi tiết theo các quyết định đã chốt. | Ghi `docs/specs/expenses.md`; không sửa tệp khác, không commit và dừng trước khi lập plan. | Spec được agent tạo, sau đó tự duyệt và sửa trước khi commit. |
| 8 | Plan | Lời giao lập plan nguyên văn trong hội thoại mới. | Tạo `docs/plans/expenses.md`, báo 4 task tuần tự bao phủ 18 tiêu chí; không sửa tệp khác, không chạy plan, không commit. | Đọc và duyệt plan; giữ thứ tự add → list/total → daily → delete. |
| 9 | Task 1 | Lời giao Task 1 nguyên văn trong hội thoại mới. | Chỉ sửa `src/app.js`; agent chạy đủ sáu lệnh Run của Task 1 và báo đúng output/mã thoát. | Giữ sau khi tự chạy lại toàn bộ Run, kiểm thêm mã danh mục viết hoa, đọc diff và test. |
| 10 | Task 2 | Lời giao Task 2 nguyên văn trong hội thoại mới. | Chỉ sửa `src/app.js`; agent chạy bốn lệnh Run của Task 2 và báo đúng output/mã thoát. | Giữ sau khi tự chạy lại bốn Run, đọc diff và kiểm test/data. |
| 11 | Task 3 | Lời giao Task 3 nguyên văn trong hội thoại mới. | (chờ kết quả agent) | (chờ tự kiểm) |

## 2. Duyệt spec và plan (AI-0)

Mỗi chỗ đã đọc kỹ khi duyệt là một dòng: chỗ giữ nguyên vì đúng, chỗ tự sửa hoặc thêm. Cột Tài liệu ghi `Spec` hoặc `Plan`. Quyết định ghi `Giữ`, `Sửa` hoặc `Loại bỏ`. Lý do dẫn hợp đồng, dữ liệu hoặc lệnh đã chạy.

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | User story, lệnh `daily`, phạm vi từ hôm nay đến hết tháng | Giữ | Bám yêu cầu Minh về khoản còn được tiêu mỗi ngày; tính cả hôm nay theo tin nhắn thêm. |
| 2 | Spec | Tiêu chí 1 và 3: ví dụ 18/12/2026, chia 14 ngày, rounding 500 lên | Giữ | Đối chiếu hạn mức và tổng tháng trong `docs/contract.md`; 7.000 / 14 = 500, làm tròn theo tin Minh. |
| 3 | Spec | Tiêu chí 6–18: mở rộng kiểm thử bốn lệnh hợp đồng | Sửa | Bản nháp agent chỉ có 5 tiêu chí; thêm lệnh khác nhau, lỗi, mã thường và xóa cũ để vượt yêu cầu 10 tiêu chí/9 lệnh/4 lỗi, đồng thời giữ output của hợp đồng. |
| 4 | Spec | Trạng thái duyệt và Ngoài phạm vi | Sửa | Đổi `(chờ)` thành `Người dùng · đã duyệt`; giữ biểu đồ/Excel ngoài phạm vi và nêu rõ các edge case còn lại vẫn theo hợp đồng. |
| 5 | Plan | Task 1–4, Files/Interfaces và phụ thuộc | Giữ | Bốn task nhỏ, mỗi task chỉ sửa `src/app.js`; xử lý các hàm dùng chung trước khi list/total, daily và delete tiêu thụ chúng. |
| 6 | Plan | Run/Expected gắn với tiêu chí 1–18 | Giữ | Đối chiếu từng nhóm: Task 1 tiêu chí 10–15, Task 2 tiêu chí 6–9, Task 3 tiêu chí 1–5, Task 4 tiêu chí 16–18 và `npm test` 18 ca. |
| 7 | Plan | Task 3, cập nhật cách dùng | Sửa | Bổ sung rõ việc thêm `daily` vào cách dùng toàn cục và thông báo cách dùng riêng khi cú pháp sai; yêu cầu của hợp đồng là mọi lệnh mới phải có trong khối cách dùng. |

## 3. Kiểm từng task (AI-0)

Mỗi task của plan một dòng, ghi sau khi đã tự chạy lệnh kiểm và đọc diff, trước khi commit task đó. Cột Commit ghi 7 ký tự đầu mã commit `Task k` (`git log --oneline`). Cột Ai làm ghi `Agent` hoặc `Tự làm` (khi hết hạn mức). Cột Lệnh kiểm ghi lệnh đã chạy trong dấu `` ` ``. Quyết định ghi `Giữ` (nhận bản agent), `Sửa` (sửa tay hoặc gửi một lượt `Còn lỗi:`) hoặc `Loại bỏ` (bỏ phần agent làm thừa hoặc sai). Ghi chú nói đã sửa gì, bỏ gì, vì sao.

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| 1 | 8546288 | Agent | Sáu lệnh Run của Task 1; `node scripts/try.js add 2026-12-18 35000 AN-UONG`; `npm test` | Sáu Run và probe mã viết hoa đúng; `npm test` 8/18 pass, 10 fail do các lệnh chưa triển khai ở task sau. | Giữ | Diff chỉ đổi `src/app.js`; `data/` không đổi; lỗi in stderr và không ghi dữ liệu. |
| 2 | ab1a24c | Agent | `node scripts/try.js list 2026-11`; `node scripts/try.js list 2026-13`; `node scripts/try.js total 2026-12`; `node scripts/try.js total`; `npm test` | Bốn Run đúng output/mã thoát; `npm test` 14/18 pass, 4 fail còn lại thuộc `delete` chưa triển khai. | Giữ | Diff chỉ bổ sung `list`, `total`, tháng/tổng hợp; `data/` không đổi. |

## 4. Yêu cầu đã gửi

Chép nguyên văn từng lượt đã gửi, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của Minh: "Mình ghi chi tiêu vào ghi chú điện thoại, cuối tháng cộng tay mới biết tháng này lại vượt. Bạn làm giúp mình cái sổ chi tiêu chạy trên máy: ghi khoản chi, xem theo tháng, so với hạn mức từng mục. Với lại giữa tháng mình hay không biết còn tiêu được bao nhiêu nữa."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/expenses.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.

### Lượt 2

A. Tính toàn bộ danh mục mặc định và cho phép chỉ định riêng một danh mục.

### Lượt 3

A. Khi một hạn mức đã vượt, hiện `0 đ/ngày` cho phần còn có thể chi và ghi rõ số tiền vượt ở danh mục đó.

### Lượt 4

A. Tính cả hôm nay và tất cả ngày còn lại đến hết tháng.

### Lượt 5

A. Mặc định in số tiền/ngày của từng danh mục và thêm tổng/ngày; khi truyền mã danh mục thì chỉ in danh mục đó.

### Lượt 6

A. Làm tròn mỗi danh mục đến 1.000 đồng gần nhất (mốc 500 làm tròn lên); tổng/ngày bằng tổng các dòng đã làm tròn.

### Lượt 7

Đúng, không thiếu gì. Ghi spec cho `daily [mã danh mục]`; ghi rõ cách tính hạn mức trừ khoản đã chi trong tháng, chia số ngày tính cả hôm nay, làm tròn tới 1.000 đồng (500 làm tròn lên), báo số vượt và quy ước đầu ra/lỗi cụ thể. Chỉ ghi docs/specs/expenses.md như lượt 1 rồi dừng.

### Lượt 8

Lập plan cho spec đã duyệt docs/specs/expenses.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/expenses.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/expenses.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.

### Lượt 9

Làm Task 1 trong plan docs/plans/expenses.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 10

Làm Task 2 trong plan docs/plans/expenses.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 11

Làm Task 3 trong plan docs/plans/expenses.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
