# S01-N3: Giữ phần đúng phạm vi, bỏ phần thừa

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
| --- | --- | --- | --- |
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate`, đúng phạm vi yêu cầu đổi tên trường ngày hạn. | `git diff src/filters.js`, `git add src/filters.js` |
| `src/tasks.js` | Giữ | Đổi khóa `due` thành `dueDate` trong mảng `tasks`, đúng phạm vi yêu cầu. | `git diff src/tasks.js`, `git add src/tasks.js` |
| `package.json` | Bỏ | Tự ý tăng `"version": "1.0.1"` ngoài phạm vi yêu cầu. | `git restore package.json` |
| `src/app.js` | Bỏ | Tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1')` ngoài phạm vi yêu cầu. | `git restore src/app.js` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu thừa do agent tạo ra, không nằm trong yêu cầu. | `git status --short`, xóa tệp `src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật của nhóm nằm ngoài git (bị ignore bởi `.gitignore`), không đụng tới. | `git status --short --ignored` |

## Lệnh commit và kiểm tra cuối cùng

```bash
git commit -m "Đổi tên trường ngày hạn thành dueDate"
git show --stat HEAD
git status --short --ignored
npm test
```
