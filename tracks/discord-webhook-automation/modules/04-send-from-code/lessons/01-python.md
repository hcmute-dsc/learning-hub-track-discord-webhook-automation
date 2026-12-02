---
uid: 5d851641-8d1c-4c50-b562-05d58c9a376f
slug: python
title: "Gửi bằng Python"
estimatedMinutes: 40
objectives:
  - "Gửi tin nhắn webhook bằng thư viện chuẩn urllib, không cài thêm gì"
  - "Đọc webhook URL từ biến môi trường và dừng có thông báo khi thiếu"
  - "Xử lý lỗi HTTP và lỗi mạng thay vì để script văng traceback"
authors: [github:TienNHM]
terms: [urllib, User-Agent, timeout, .env]
---

# Gửi bằng Python

Chọn **một** trong hai bài của chương này: Python hoặc [Node.js](02-nodejs.md). Cả hai làm cùng một việc.

## Script

Tạo file `send.py`:

```python
import json
import os
import sys
import urllib.error
import urllib.request

url = os.environ.get("WEBHOOK_URL")
if not url:
    sys.exit("Chưa đặt biến môi trường WEBHOOK_URL")

text = " ".join(sys.argv[1:]) or "Xin chào từ Python!"
payload = {"content": text, "allowed_mentions": {"parse": []}}

request = urllib.request.Request(
    url,
    data=json.dumps(payload).encode("utf-8"),
    headers={
        "Content-Type": "application/json",
        # Không đặt User-Agent thì Discord có thể chặn request (403).
        "User-Agent": "dsc-webhook-lesson/1.0",
    },
    method="POST",
)

try:
    with urllib.request.urlopen(request, timeout=10) as response:
        print("Đã gửi, status", response.status)
except urllib.error.HTTPError as error:
    print("Discord trả lỗi", error.code, error.read().decode("utf-8"))
    sys.exit(1)
except urllib.error.URLError as error:
    print("Không kết nối được:", error.reason)
    sys.exit(1)
```

Những điểm đáng chú ý:

- `os.environ.get("WEBHOOK_URL")`: URL nằm ngoài code, nên commit code lên GitHub vẫn an toàn.
- `json.dumps(payload)`: để Python tạo JSON, không tự ghép chuỗi. Tự ghép thì một dấu `"` trong nội dung là JSON hỏng.
- `User-Agent`: thư viện `urllib` gửi tên mặc định `Python-urllib/3.x`, và Discord có thể chặn tên này bằng lỗi `403`. Đặt một tên riêng là đủ.
- `timeout=10`: mạng treo thì script dừng sau 10 giây thay vì chờ mãi.

## Chạy

Đặt `WEBHOOK_URL` như [chương 2](../../02-first-webhook/lessons/02-send-with-curl.md#1-lưu-url-vào-biến-môi-trường) (trong cùng terminal), rồi:

```powershell os=windows
python send.py "Tin nhắn từ Python"
```

```bash os=macos,linux
python3 send.py "Tin nhắn từ Python"
```

Kết quả: `Đã gửi, status 204`. Bỏ trống phần chữ thì script gửi câu mặc định.

## Thử các lỗi

- Mở terminal mới (chưa có `WEBHOOK_URL`) và chạy lại: script dừng với `Chưa đặt biến môi trường WEBHOOK_URL`.
- Đặt `WEBHOOK_URL` thành URL cũ đã xóa webhook: `Discord trả lỗi 404 {"message": "Unknown Webhook", ...}`.

## Gửi embed

Thay `payload` bằng một `dict` có `embeds` như [chương 3](../../03-rich-messages/lessons/02-embeds.md). Python dùng `True`/`False`/`None`; `json.dumps` tự đổi thành `true`/`false`/`null`.

Trường `timestamp` của embed cần thời điểm theo chuẩn ISO 8601 ([chương 3](../../03-rich-messages/lessons/02-embeds.md)). Lấy giờ hiện tại theo UTC rồi đổi sang chuỗi ISO:

```python
from datetime import datetime, timezone

payload = {
    "embeds": [{
        "title": "Tiêu đề",
        "description": "Nội dung",
        "timestamp": datetime.now(timezone.utc).isoformat(),
    }],
    "allowed_mentions": {"parse": []},
}
```

`datetime.now(timezone.utc)` là giờ hiện tại ở múi giờ UTC; `.isoformat()` cho chuỗi như `2026-12-02T08:30:00.123456+00:00`. Discord tự đổi sang giờ của người xem.

## Đọc WEBHOOK_URL từ file .env

Đặt biến môi trường mỗi lần mở terminal thì dễ quên. Cách thường dùng là ghi nó vào file `.env` cạnh script:

```text
WEBHOOK_URL=https://discord.com/api/webhooks/<id>/<token>
```

Thư viện chuẩn của Python không đọc `.env`. Thêm hàm nhỏ này vào `send.py`, ngay dưới các dòng `import`, và gọi nó **trước** dòng `os.environ.get("WEBHOOK_URL")`:

```python
def load_env(path=".env"):
    """Đọc từng dòng KEY=VALUE trong .env vào biến môi trường, nếu file tồn tại."""
    if not os.path.exists(path):
        return
    with open(path, encoding="utf-8") as env_file:
        for line in env_file:
            line = line.strip()
            if line and not line.startswith("#") and "=" in line:
                key, value = line.split("=", 1)
                os.environ.setdefault(key.strip(), value.strip())


load_env()
```

- Dòng trống và dòng bắt đầu bằng `#` (ghi chú) được bỏ qua.
- `split("=", 1)` chỉ cắt ở dấu `=` đầu tiên, vì giá trị có thể chứa `=`.
- `setdefault` không ghi đè biến đã đặt sẵn trong terminal.

**Trước khi `git add`**, tạo file `.gitignore` có dòng `.env`, rồi chạy `git status`: `.env` không được xuất hiện trong danh sách. [Chương 5](../../05-keeping-secrets/lessons/01-webhook-url-is-a-secret.md#giữ-secret-ngoài-git) nói kỹ hơn. Muốn dùng thư viện thì [python-dotenv](https://pypi.org/project/python-dotenv/) làm đúng việc này (`pip install python-dotenv`).

Thư viện [requests](https://requests.readthedocs.io/) viết gọn hơn (`requests.post(url, json=payload)`), nhưng cần `pip install requests`. Bài này dùng `urllib` để chạy được ngay.
