Làm các bước dưới đây **một lần**, trước bài học đầu tiên. Mất khoảng 30 phút (lâu hơn nếu máy chưa có Git).

## 1. Tài khoản và server Discord riêng

Mọi bài trong track gửi tin vào **server Discord của riêng bạn**, không gửi vào kênh của CLB.

1. Đăng nhập Discord (app hoặc <https://discord.com/app>).
2. Ở cột bên trái, bấm dấu **+** (Add a Server) → **Create My Own** → **For me and my friends**.
3. Đặt tên, ví dụ `webhook-lab`. Server mới có sẵn kênh `#general`, dùng kênh đó để thử.

Bạn là chủ server nên có quyền **Manage Webhooks**, cần cho [chương 2](../modules/02-first-webhook/lessons/01-what-is-a-webhook.md#tạo-webhook).

## 2. curl

- **Windows 10/11**: có sẵn. Trong PowerShell gõ `curl.exe` (có `.exe`), vì `curl` trong PowerShell là tên khác của lệnh `Invoke-WebRequest`.
- **macOS**: có sẵn.
- **Ubuntu/Debian**: `sudo apt install curl`.

## 3. Python hoặc Node.js (chọn một, cho chương 4)

- **Python 3.10 trở lên**: <https://www.python.org/downloads/>. Trên Windows, tick **Add python.exe to PATH** khi cài.
- **Node.js 22 (LTS) trở lên**: <https://nodejs.org/>.

## 4. Git và tài khoản GitHub

Cần để nộp bài từ [chương 4](../modules/04-send-from-code/lessons/01-python.md) (bài nộp là một repo GitHub) và cho GitHub Secrets, GitHub Actions ở [chương 5](../modules/05-keeping-secrets/lessons/02-github-secrets.md) và [chương 6](../modules/06-scheduled-automation/lessons/01-cron-schedule.md).

**Tài khoản GitHub:** [đăng ký](https://github.com/signup) nếu chưa có.

**Cài Git:**

- **Windows**: tải [Git for Windows](https://git-scm.com/download/win), giữ các lựa chọn mặc định.
- **macOS**: chạy `xcode-select --install` trong Terminal.
- **Ubuntu**: `sudo apt install git`.

Rồi khai báo tên và email. Git ghi chúng vào mỗi commit; thiếu thì commit báo lỗi `Author identity unknown`. Dùng email của tài khoản GitHub:

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email-github-cua-ban@example.com"
```

Track này chỉ cần vài lệnh Git: tạo repo, `git add`, `git commit`, `git push`. Chưa quen thì đọc [hướng dẫn bắt đầu với Git của GitHub](https://docs.github.com/en/get-started/getting-started-with-git) (tiếng Anh), hoặc học track Git & GitHub của CLB trên Learning Hub trước.

## 5. Tự kiểm tra

```powershell os=windows
curl.exe --version
python --version
node --version
git --version
```

```bash os=macos,linux
curl --version
python3 --version
node --version
git --version
```

Trên macOS và Linux, Python 3 có tên lệnh là `python3` (lệnh `python` có thể không có, hoặc là Python 2 cũ). Trong cả track, các lệnh Python có tab **Windows** (`python`) và **macOS / Linux** (`python3`).

Kết quả đúng: `curl` in ra `curl 7.x` hoặc `curl 8.x`, và ít nhất một trong `Python 3.10+` hoặc `v22.x` trở lên. Máy chỉ cài một trong hai (Python hoặc Node.js) thì lệnh kia báo không tìm thấy, vẫn được.

## 6. Khi bị lỗi

| Lỗi | Cách sửa |
| --- | --- |
| PowerShell báo lỗi lạ khi chạy `curl -H ...` | Dùng `curl.exe` thay cho `curl` |
| Windows: `python` mở Microsoft Store hoặc báo không tìm thấy | Cài lại Python và tick **Add python.exe to PATH**, rồi mở terminal mới |
| macOS/Linux: `python: command not found` | Dùng `python3`. Ubuntu chưa có thì `sudo apt install python3` |
| `Author identity unknown` khi commit | Chạy hai lệnh `git config` ở [mục 4](#4-git-và-tài-khoản-github) |
| Không thấy mục **Integrations** trong Server Settings | Bạn không có quyền quản lý server đó. Tạo server riêng theo [bước 1](#1-tài-khoản-và-server-discord-riêng) |
| Lỗi khác, hoặc chưa hiểu vì sao | Hỏi mentor theo [mục 7](#7-hỏi-ở-đâu) bên dưới, công khai hay **nhắn riêng** đều được |

## 7. Hỏi ở đâu

**Không có câu hỏi nào là ngớ ngẩn.** Mentor viết track này vì muốn bạn hỏi. Câu bạn đang thắc mắc, chắc chắn có người khác cũng đang thắc mắc.

- **Hỏi chung:** kênh Discord của track trên server CLB HCMUTE DSC. Hỏi ở đây thì người khác cũng học được từ câu trả lời.
- **Hỏi riêng:** ngại hỏi trước mọi người thì nhắn riêng (DM) cho mentor của track trên Discord: **@TienNHM**. Hỏi riêng cũng hoàn toàn bình thường.
- **Sau khi nộp bài:** trả lời ngay trong mục "Trao đổi với mentor" dưới nhận xét của bài.

Mọi người trong CLB theo [Quy tắc ứng xử](https://github.com/hcmute-dsc/.github/blob/master/CODE_OF_CONDUCT.md): không ai được chê câu hỏi của bạn, và câu hỏi riêng được giữ kín. Bị đối xử không đúng thì nhắn riêng Ban chủ nhiệm trên Discord.

Khi hỏi, gửi kèm: bạn đang ở bài nào, lệnh đã chạy, và ảnh chụp lỗi. Track này có webhook URL, Client Secret và token: **che phần đó** trước khi gửi ảnh hay dán log. Lỡ dán rồi thì xóa webhook hoặc đặt lại secret ngay ([chương 5](../modules/05-keeping-secrets/lessons/01-webhook-url-is-a-secret.md#khi-lỡ-lộ) chỉ cách), không sao cả.
