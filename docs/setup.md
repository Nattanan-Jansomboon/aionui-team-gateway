# คู่มือติดตั้งและตั้งค่า

คู่มือทีละขั้นสำหรับติดตั้งครั้งแรก ถ้าแค่อยากรันเร็ว ๆ ดูหัวข้อ "เริ่มใช้งานเร็ว" ใน [README.md](../README.md)

สารบัญ

1. [สิ่งที่ต้องมี](#สิ่งที่ต้องมี)
2. [เตรียม AionUi (pairing)](#เตรียม-aionui-pairing)
3. [ติดตั้ง Python และแพ็กเกจ](#ติดตั้ง-python-และแพ็กเกจ)
4. [ตั้งค่าตัวแปรสภาพแวดล้อม](#ตั้งค่าตัวแปรสภาพแวดล้อม)
5. [ใส่ session ครั้งแรก](#ใส่-session-ครั้งแรก)
6. [รัน gateway และทดสอบ](#รัน-gateway-และทดสอบ)
7. [รันหน้าเว็บ](#รันหน้าเว็บ)
8. [ติดตั้ง MCP server](#ติดตั้ง-mcp-server)
9. [ใช้ Windows + WSL](#ใช้-windows--wsl)

---

## สิ่งที่ต้องมี

- AionUi ติดตั้งแล้ว และมี **Team** ที่ใช้งานในแอปได้จริง
- Python **3.10 ขึ้นไป** (เช็กด้วย `python --version`)
- เบราว์เซอร์ที่มี DevTools (Chrome / Edge / Firefox)
- Terminal (PowerShell บน Windows, Terminal บน macOS/Linux หรือ Ubuntu บน WSL)
- ถ้าจะใช้ MCP กับ Claude Desktop: ติดตั้ง Claude Desktop แล้ว

## เตรียม AionUi (pairing)

1. ติดตั้ง AionUi จาก https://www.aionui.com/ หรือหน้า Releases https://github.com/iOfficeAI/AionUi/releases แนะนำเวอร์ชันล่าสุด
2. เปิดแอป แล้วลองพิมพ์คำถามหา Team ให้ตอบได้ก่อน ถ้าขั้นนี้ยังไม่นิ่ง การต่อเว็บจะหาต้นเหตุยากมาก
3. เปิดโหมด WebUI ในแอป (Settings > WebUI ชื่ออาจต่างตามเวอร์ชัน) แล้วจด **พอร์ต** (ตัวอย่างในเอกสารใช้ `25808`)
4. เปิดเบราว์เซอร์ไปที่ `http://127.0.0.1:25808` จะเจอหน้า **Connect to AionUi Desktop WebUI**
   - ไม่มี username/password ใช้ **pairing code** แทน
   - รหัสแสดงในแอปเดสก์ท็อป เช่น `ABCD-12` และหมดอายุเร็ว (ประมาณ 1 นาที)
   - พิมพ์รหัสแล้วกด **Pair** จากนั้นต้องกดอนุมัติในหน้าต่างยืนยันบนเดสก์ท็อป
5. หลัง pair สำเร็จ ลองคุยกับ Team ผ่านหน้า WebUI ให้ได้ก่อน

pairing ต้องมีคนกดอนุมัติบนเดสก์ท็อป gateway จึง pair เองไม่ได้ วิธีที่ใช้คือ pair ด้วยมือในเบราว์เซอร์ แล้วเอา session ที่ได้ให้ gateway ใช้ซ้ำ (หัวข้อ "ใส่ session ครั้งแรก")

## ติดตั้ง Python และแพ็กเกจ

ติดตั้ง Python ถ้ายังไม่มี

- **Windows:** https://www.python.org/downloads/ ตอนติดตั้งติ๊ก "Add python.exe to PATH"
- **Ubuntu / WSL:** `sudo apt install -y python3 python3-venv python3-pip`
- **macOS:** `brew install python`

สร้าง virtual environment ที่รากโปรเจกต์ แล้วติดตั้งแพ็กเกจ

```bash
python -m venv .venv
source .venv/bin/activate          # Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -c "import fastapi, uvicorn, httpx, websockets, mcp; print('ok')"
```

ต้องเห็นคำว่า `ok` ถ้า PowerShell ฟ้องว่ารันสคริปต์ไม่ได้ ให้รัน `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` หนึ่งครั้ง แล้ว activate ใหม่ ทุกครั้งที่เปิด terminal ใหม่ต้อง activate venv ก่อน

## ตั้งค่าตัวแปรสภาพแวดล้อม

ตัวแปรทั้งหมดอยู่ใน [`.env.example`](../.env.example) คัดลอกเป็น `.env` แล้วแก้ค่า ส่วนวิธีโหลดเข้า terminal ดูใน [README.md](../README.md)

| ตัวแปร | จำเป็น | ความหมาย | ค่าตั้งต้น |
|---|---|---|---|
| `AION_BASE` | ใช่ | ที่อยู่ WebUI ของ AionUi | `http://127.0.0.1:25808` |
| `AION_TEAM_ID` | ใช่ | id ของ Team | ดูด้านล่าง |
| `AION_LEAD_CONVERSATION_ID` | ใช่ | id conversation ของ lead ใช้อ่านคำตอบ | ดูด้านล่าง |
| `ALLOWED_ORIGIN` | เมื่อใช้เว็บ | ที่อยู่ที่เปิดหน้าเว็บ ต้องตรงตัวอักษรต่อตัวอักษร | `http://localhost:5500` |
| `AION_MAX_WAIT` | ไม่ | รอคำตอบของทีมนานสุดกี่วินาที | `300` |
| `AION_IDLE_GRACE` | ไม่ | หลังรอบงานจบ ทุกสมาชิกต้องว่างต่อเนื่องกี่วินาที | `5` |
| `AION_ANSWER_MODE` | ไม่ | วิธีเลือกคำตอบจากข้อความของ lead (`smart` / `longest` / `last` / `all`) | `smart` |
| `AION_PING_MINUTES` | ไม่ | เช็ก session ทุกกี่นาที (0 = ปิด) | `10` |
| `AION_WARN_HOURS` | ไม่ | เตือนเมื่อ cookie เหลือน้อยกว่ากี่ชั่วโมง | `24` |
| `AION_REFRESH_MARGIN_HOURS` | ไม่ | ต่ออายุล่วงหน้าเมื่อโทเค็นเหลือน้อยกว่ากี่ชั่วโมง | `24` |
| `AION_WS_URL` | ไม่ | ที่อยู่ WebSocket ถ้าไม่ใช่ `AION_BASE` + `/ws` | อนุมานจาก `AION_BASE` |
| `AION_SESSION_FILE` | ไม่ | ที่เก็บไฟล์ session | `session_state.json` ที่รากโปรเจกต์ |
| `MCP_MODE`, `MCP_PORT` | ไม่ | โหมดของ MCP server (`stdio` / `http`) และพอร์ตโหมด http | `stdio`, `8001` |

ค่าตั้งต้นของ `AION_TEAM_ID` และ `AION_LEAD_CONVERSATION_ID` ในโค้ดเป็นค่าของเครื่องผู้เขียนเดิม ต้องตั้งของคุณเองเสมอ

### หา Team ID และ Lead Conversation ID

เปิด DevTools (F12) แท็บ **Network** ในหน้า WebUI ที่ pair แล้ว

- **Team ID:** ส่งข้อความหา Team หนึ่งข้อความ จะมี request `POST /api/teams/<id>/messages` ส่วน `<id>` คือ Team ID (รหัสภายใน ไม่ใช่ความลับระดับรหัสผ่าน)
- **Lead Conversation ID:** Team มีหลาย conversation (lead หนึ่งคน และสมาชิกอีกหลายคน) คำตอบสุดท้ายอยู่ใน conversation ของ **lead** ตอนเปิดหน้าแชตของทีมจะมี request `GET /api/conversations/<id>/messages?limit=200&content_mode=compact` ส่วน `<id>` คือค่าที่ต้องการ ถ้าเปิดหลายแท็บให้เลือกแท็บที่เป็น lead

## ใส่ session ครั้งแรก

### ต้องเอาค่าอะไรบ้าง

| ค่า | ใช้ทำอะไร | เอาจากไหน | ตัวอย่างหน้าตา (ค่าสมมติ) |
|---|---|---|---|
| Cookie | ยืนยันตัวตนกับทุก API | Request Headers ของ request ใดก็ได้ | `aionui-session=eyJhbGci...; aionui-csrf-token=3f9a...` |
| x-csrf-token | แนบกับคำขอที่เปลี่ยนข้อมูล เช่น ส่งข้อความ | Request Headers เดียวกัน | `3f9a1c7e...` |
| refresh token | ให้ gateway ต่ออายุเองได้ (ดู [session.md](session.md)) | Response ของ request `refresh` | `eyJhbGci...` |

`session token` ไม่ต้อง copy แยก เพราะคือ `aionui-session` ที่อยู่ในบรรทัด Cookie แล้ว ค่าทั้งหมดเก็บลง `session_state.json` ด้วยสคริปต์ ไม่ต้องตั้งผ่าน env

> ค่าเหล่านี้เทียบเท่ารหัสผ่านของ AionUi ใครได้ไปคุมแอปคุณได้ทั้งหมด ห้าม commit ขึ้น Git ห้ามแปะลงแชตหรือส่งให้ใคร ถ้าจะส่งตัวอย่าง request ให้ใคร (รวมถึงให้ AI ช่วย) ให้ลบค่าเหล่านี้แล้วใส่ `xxx` แทน

ทำ 4 ขั้นต่อไปนี้ติดกันในรอบเดียว (ตัวอย่างใช้ Chrome / Edge ส่วน Firefox ชื่อแท็บอาจต่างเล็กน้อย)

### ขั้นที่ 1: เปิด DevTools ในหน้า WebUI

1. pair กับ WebUI ให้สำเร็จ (หัวข้อ "เตรียม AionUi") จนเห็นหน้าแชต
2. กด `F12` (หรือ `Ctrl+Shift+I`) แล้วเลือกแท็บ **Network**
3. กรองด้วยปุ่ม **Fetch/XHR** ถ้ารายการว่าง ให้กด `F5` โหลดหน้าใหม่

### ขั้นที่ 2: เอา refresh token

ค่านี้ไม่อยู่ในบรรทัด Cookie ปกติ (เป็น HttpOnly และส่งเฉพาะ `/api/auth/refresh`) จึงต้องสั่งต่ออายุหนึ่งครั้งแล้วอ่านจากคำตอบ

1. ไปแท็บ **Console** แล้ววางโค้ดนี้ กด Enter (ถ้า Chrome ไม่ให้วาง ให้พิมพ์ `allow pasting` แล้ว Enter ก่อน)

   ```js
   fetch('/api/auth/refresh', {
     method: 'POST', credentials: 'include',
     headers: { 'x-csrf-token': decodeURIComponent(document.cookie.match(/aionui-csrf-token=([^;]+)/)?.[1] ?? '') }
   }).then(r => console.log('status', r.status))
   ```

2. ต้องเห็น `status 200` ถ้าได้ `401` / `403` แปลว่า session ใช้ไม่ได้แล้ว ให้ pair ใหม่
3. กลับไปแท็บ **Network** คลิก request ชื่อ `refresh` แล้วเปิดแท็บ **Response** (หรือ **Preview**) จะเห็นประมาณนี้ (อาจมีช่องอื่นด้วย)

   ```json
   {
     "token": "eyJhbGciOi...สั้นลงเพื่อเป็นตัวอย่าง",
     "refresh_token": "eyJhbGciOi...อันนี้คือค่าที่ต้องการ"
   }
   ```

4. copy เฉพาะค่าของ `refresh_token` ไม่เอาเครื่องหมาย `"` (ใน **Preview** คลิกขวาที่ค่า > **Copy value** ได้) อย่าสลับกับ `token`

คำสั่งนี้ออกโทเค็นชุดใหม่ จึงต้องทำขั้นที่ 3 และ 4 ต่อทันที และต้อง copy Cookie **หลัง** ขั้นนี้ เพื่อให้ได้ค่าชุดใหม่

### ขั้นที่ 3: เอา Cookie และ x-csrf-token

1. ในแท็บ **Network** กด `F5` แล้วคลิก request ที่ขึ้นต้นด้วย `/api/` สักอัน (ไม่ใช่ `refresh`)
2. แท็บ **Headers** เลื่อนลงไปที่ **Request Headers** (ไม่ใช่ Response Headers) จะเห็นประมาณนี้

   ```text
   Cookie: aionui-session=eyJhbGciOi...; aionui-csrf-token=3f9a1c7e...; aionui-webhost-session=s%3A8d21...
   x-csrf-token: 3f9a1c7e...
   ```

3. คลิกขวาที่ค่า **Cookie** > **Copy value** ให้ได้ทั้งบรรทัด (ชื่อ cookie ในเครื่องคุณอาจมากหรือน้อยกว่าตัวอย่าง copy มาทั้งหมดได้เลย)
4. จด **x-csrf-token** (ปกติตรงกับ `aionui-csrf-token` ในบรรทัด Cookie) ถ้า request ที่เลือกไม่มีหัวข้อนี้ ใช้ค่าจาก `aionui-csrf-token` แทนได้

ถ้าเห็นคำเตือน **Provisional headers are shown** และไม่มี Cookie ให้กด `F5` แล้วเลือก request ใหม่ ถ้าไม่มี Cookie แต่เห็น `Authorization: Bearer ...` แปลว่า session อยู่ใน header นั้นแทน ต้องแก้ `make_client()` ใน `src/gateway.py` ให้แนบ header ตัวนั้น

### ขั้นที่ 4: ใส่ค่าด้วยสคริปต์

ที่รากโปรเจกต์ (activate venv แล้ว)

```bash
python scripts/update_session.py
```

สคริปต์ถามทีละค่า วางแล้วกด Enter (บน Windows วางด้วย `Ctrl+V` หรือคลิกขวา)

```text
วาง Cookie ทั้งบรรทัด (Enter = ไม่เปลี่ยน): aionui-session=eyJhbGciOi...; aionui-csrf-token=3f9a1c7e...
วาง x-csrf-token (Enter = ไม่เปลี่ยน): 3f9a1c7e...
วาง ค่า aionui-refresh (Enter = ไม่เปลี่ยน): eyJhbGciOi...
```

ช่อง `aionui-refresh` คือค่า `refresh_token` จากขั้นที่ 2 (ข้อความแนะนำของสคริปต์บอกให้หาในที่อื่นด้วย แต่ให้ใช้ค่าจาก Response ตามขั้นที่ 2)

ตรวจผล (ไม่แสดงค่าลับ)

```bash
python scripts/update_session.py --status
```

```text
ไฟล์ session: C:\path\to\project\session_state.json
จำนวน cookie: 4  (aionui-session, aionui-csrf-token, aionui-webhost-session, aionui-refresh)
CSRF token: มี
refresh cookie (ต่ออายุเองได้): มี
  aionui-session: หมดอายุ 2027-01-14T10:00:00+07:00  (เหลือ 29 วัน 23 ชั่วโมง)
  aionui-refresh: หมดอายุ 2027-01-14T10:00:00+07:00  (เหลือ 29 วัน 23 ชั่วโมง)
```

จำนวน cookie และวันที่ของคุณจะต่างจากนี้ ที่ต้องเช็กคือ `CSRF token: มี` และ `refresh cookie (ต่ออายุเองได้): มี` เมื่อรัน gateway แล้ว เปิด `http://127.0.0.1:8000/session/status` ต้องได้ `ok: true`

### ปัญหาที่พบบ่อย

| อาการ | สาเหตุที่น่าจะเป็น | วิธีแก้ |
|---|---|---|
| `ค่าที่วางไม่ใช่รูปแบบ Cookie` | copy มาแค่ค่า ไม่มี `ชื่อ=` | copy บรรทัด Cookie ทั้งบรรทัด |
| `refresh cookie ... ไม่มี` | กด Enter ข้ามช่องที่สาม | รันสคริปต์ใหม่ วางเฉพาะช่องที่สาม |
| `ok: false` ทันทีหลังใส่ | Cookie เป็นชุดเก่าก่อน refresh หรือ copy ไม่ครบ | ทำขั้นที่ 2–4 ใหม่ติดกัน |

## รัน gateway และทดสอบ

ตอนที่ activate venv และโหลดตัวแปรแล้ว ที่รากโปรเจกต์

```bash
uvicorn gateway:app --app-dir src --host 127.0.0.1 --port 8000
```

เห็นข้อความทำนอง `Uvicorn running on http://127.0.0.1:8000` แปลว่าสำเร็จ ปล่อยหน้าต่างนี้ไว้ แล้วเปิด terminal ใหม่ทดสอบ

**ทดสอบที่ 1: health check** เปิด `http://127.0.0.1:8000/health` ต้องเห็น `{"ok": true}`

**ทดสอบที่ 2: ยิง /ask ตรง ๆ** (ก่อนต่อหน้าเว็บ)

```bash
curl -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"สวัสดี ช่วยแนะนำตัวหน่อย"}'
```
```powershell
# Windows PowerShell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/ask `
  -ContentType "application/json; charset=utf-8" `
  -Body ([System.Text.Encoding]::UTF8.GetBytes('{"question":"สวัสดี ช่วยแนะนำตัวหน่อย"}'))
```

ต้องได้ `{"answer": "..."}` ก่อนค่อยไปขั้นถัดไป ถ้าได้ error ดู [troubleshooting.md](troubleshooting.md)

## รันหน้าเว็บ

1. เช็ก `GATEWAY_URL` ใน `web/index.html` ว่าตรงกับ gateway ของคุณ (ค่าตั้งต้น `http://127.0.0.1:8000/ask`)
2. เปิด terminal ใหม่ที่รากโปรเจกต์ แล้วรัน web server ง่าย ๆ

   ```bash
   python -m http.server 5500 --directory web
   ```

   ต้องเปิดผ่าน server แบบนี้ ไม่ใช่ดับเบิลคลิก `index.html` ไม่งั้นเบราว์เซอร์มี origin เป็น `null` แล้วติด CORS
3. เปิด `http://localhost:5500` พิมพ์คำถาม กด **ส่งคำถาม** (หรือ Ctrl+Enter) แล้วรอคำตอบ

`ALLOWED_ORIGIN` ต้องตรงกับที่อยู่ที่เปิดหน้าเว็บ **ตัวอักษรต่อตัวอักษร** เช่น เปิดที่ `http://localhost:5500` ก็ต้องตั้งเป็น `http://localhost:5500` (ไม่ใช่ `127.0.0.1:5500`) และถ้าแก้ต้องรีสตาร์ท gateway

## ติดตั้ง MCP server

ทำเมื่ออยากให้ Claude หรือ MCP client อื่นเรียก Team ได้ ต้องผ่านหัวข้อ "รัน gateway และทดสอบ" มาก่อน เพราะ `mcp_server.py` ใช้โค้ดคุยกับ AionUi ตัวเดียวกับ gateway และอ่าน session จาก `session_state.json` ไฟล์เดียวกัน

### โหมด stdio (client ในเครื่องเดียวกัน)

ทดสอบก่อนว่ารันได้ (จะค้างรอ input ซึ่งเป็นเรื่องปกติ กด Ctrl+C ออก)

```bash
python src/mcp_server.py
```

เพิ่มใน config ของ Claude Desktop (Windows: `%APPDATA%\Claude\claude_desktop_config.json`, macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "aionui-team": {
      "command": "C:\\path\\to\\project\\.venv\\Scripts\\python.exe",
      "args": ["C:\\path\\to\\project\\src\\mcp_server.py"],
      "env": {
        "AION_BASE": "http://127.0.0.1:25808",
        "AION_TEAM_ID": "id ของ Team",
        "AION_LEAD_CONVERSATION_ID": "id conversation ของ lead"
      }
    }
  }
}
```

ไม่ต้องใส่ cookie ใน config เพราะ MCP server อ่าน session จากไฟล์ (ต่ออายุเองและใช้ร่วมกับ gateway ได้) แก้ path ให้ตรงกับเครื่องคุณ แล้ว **ปิดและเปิด Claude Desktop ใหม่ทั้งโปรแกรม** จะเห็น tool `ask_team`

กรณี Claude Desktop อยู่บน Windows แต่ Python อยู่ใน WSL

```json
{
  "mcpServers": {
    "aionui-team": {
      "command": "wsl",
      "args": ["bash", "-lc",
        "cd ~/project && source .venv/bin/activate && AION_BASE=http://127.0.0.1:25808 AION_TEAM_ID='id ของ Team' AION_LEAD_CONVERSATION_ID='id conversation ของ lead' python src/mcp_server.py"]
    }
  }
}
```

ถ้าใช้ Claude Code (ตั้งตัวแปรให้ครบก่อน และใช้ python ใน venv)

```bash
claude mcp add aionui-team -- python /path/to/project/src/mcp_server.py
```

### โหมด HTTP (ไม่มีโทเค็น ใช้ในเครื่องเท่านั้น)

```bash
MCP_MODE=http python src/mcp_server.py      # PowerShell: $env:MCP_MODE="http"; python src/mcp_server.py
```

server อยู่ที่ `http://127.0.0.1:8001/mcp` และผูกกับ `127.0.0.1` เท่านั้น เพราะไม่มีการยืนยันตัวตน **อย่าเปิดออกอินเทอร์เน็ต**

งานที่ Team ทำอาจใช้เวลาหลายนาที และบาง MCP client มี timeout ของตัวเอง ถ้าถูกตัดกลางทาง ให้ปรับ timeout ฝั่ง client หรือแตกงานให้เล็กลง

## ใช้ Windows + WSL

ปัญหาที่เจอบ่อยคือ AionUi กับ gateway อยู่คนละฝั่ง (Windows กับ WSL) แล้ว `127.0.0.1` ไม่ได้ชี้ไปเครื่องเดียวกัน

**วิธีที่ง่ายที่สุด:** รันทุกอย่างฝั่งเดียวกัน ถ้า AionUi เป็นแอป Windows ก็รัน gateway ด้วย Python บน Windows (PowerShell)

**ถ้าต้องแยกฝั่ง (AionUi บน Windows, gateway ใน WSL)**

1. หา IP ของ Windows host จากใน WSL แล้วตั้ง `AION_BASE=http://<ip>:25808`

   ```bash
   ip route show | grep -i default | awk '{ print $3 }'
   ```
2. WebUI ของ AionUi ต้องยอมรับการเชื่อมต่อจากภายนอก `127.0.0.1` ของ Windows (ดู WebUI Settings) และ Windows Firewall ต้องไม่บล็อกพอร์ตนั้น
3. ทางเลือก: บน Windows 11 เปิด mirrored networking โดยสร้าง `%UserProfile%\.wslconfig`

   ```ini
   [wsl2]
   networkingMode=mirrored
   ```

   แล้วรัน `wsl --shutdown` และเปิด WSL ใหม่ หลังจากนั้น `127.0.0.1` ใช้ร่วมกันได้

ฝั่งเบราว์เซอร์บน Windows เข้า gateway ที่รันใน WSL ผ่าน `http://localhost:8000` ได้ตามปกติ
