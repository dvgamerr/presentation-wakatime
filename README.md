# หอจารึกกาลรหัส

โฟลเดอร์นี้ถูกแยกให้เปิดใช้งานคนละหน้าจอได้ง่ายขึ้น

- สไลด์ต้นฉบับ: `index.md`
- บทพูดภาษาไทย: `script.th.md`
- แหล่งอ้างอิง: `references.md`
- ไฟล์สไลด์ HTML ที่เปิดในเบราว์เซอร์: `index.html`

## การใช้งานระหว่างพรีเซนต์

- เปิด `index.html` สำหรับฉายสไลด์
- เปิด `script.th.md` ไว้อีกหน้าต่างหนึ่งสำหรับดูบทพูด
- เปิด `references.md` แยกอีกหน้าต่าง ถ้าต้องมีคนช่วยเช็กข้อมูลหรือเปิดลิงก์ประกอบ

## Shortcut ของ HTML slide

- `P` เปิด presenter view
- `O` เปิด overview view
- `F` fullscreen

หมายเหตุ: presenter notes ใน deck ถูกใส่ไว้เป็น cue สั้น ๆ เท่านั้น บทพูดเต็มอยู่ที่ `script.th.md`

## การ render ใหม่จาก Markdown

```bash
npx @marp-team/marp-cli@latest --allow-local-files index.md -o index.html
```

# References

อัปเดตสำหรับเนื้อหาใน deck นี้เมื่อวันที่ **2026-03-30**

## แหล่งอ้างอิงหลัก

| หัวข้อ | แหล่งอ้างอิง | ใช้กับสไลด์ | หมายเหตุ |
| --- | --- | --- | --- |
| ภาพรวม WakaTime และข้อความ “500k+ developers” | [WakaTime Homepage](https://wakatime.com/) | Slide 2, Slide 5, Slide 6 | ใช้ยืนยันภาพรวมผลิตภัณฑ์และข้อความบนหน้าแรก |
| จำนวน developer และจำนวน editor ที่รองรับ | [WakaTime About](https://wakatime.com/about) | Slide 2 | หน้า About ระบุ “Over 500,000 devs” และมีรายการ editor ที่รองรับ |
| วิธี track อัตโนมัติ, AFK, heartbeat ทุก 2 นาที, default timeout | [WakaTime FAQ](https://wakatime.com/faq) | Slide 3, Slide 5 | ใช้กับคำอธิบายเรื่อง heartbeat และ keystroke timeout |
| โครงสร้าง API ของ WakaTime | [WakaTime API Docs](https://wakatime.com/developers) | Slide 9, Slide 10 | ใช้ยืนยันว่ามี API สำหรับดึงข้อมูลสถิติ |
| ภาพรวม Wakapi, features, client setup, Docker run | [Wakapi README](https://github.com/muety/wakapi) | Slide 8, Slide 9 | ใช้ยืนยันว่า Wakapi เป็น WakaTime-compatible backend และรองรับ self-hosted |
| การใช้ `api_urls` แบบ dual-write และ relay | [Wakapi README - WakaTime integration](https://github.com/muety/wakapi#-how-to-use) | Slide 9 | ใช้กับตัวอย่างส่ง heartbeats ไปสองระบบพร้อมกัน |
| การต่อ GitHub profile / gist และ `WAKATIME_BASE_URL` | [abordage/wakatime-box README](https://github.com/abordage/wakatime-box) | Slide 10 | ใช้กับตัวอย่าง GitHub Action ที่รองรับ Wakapi |

## ไฟล์ภาพที่ใช้ใน deck

| ไฟล์ | ที่มา | ใช้กับสไลด์ |
| --- | --- | --- |
| `assets/wakatime-editor-dashboard.png` | ภาพประกอบจากงานเดิมในโปรเจกต์ | Slide 2 |
| `assets/wakatime-dashboard.png` | ภาพประกอบจากงานเดิมในโปรเจกต์ | Slide 6 |
| `assets/wakapi-dashboard.webp` | ภาพประกอบจากงานเดิมในโปรเจกต์ | Slide 8 |

## หมายเหตุด้านการตีความ

- ค่าพวกจำนวนผู้ใช้, จำนวน editor, และข้อความเชิงผลิตภัณฑ์อาจเปลี่ยนตามเวลา ควรเช็กจากหน้า official อีกครั้งก่อนนำไปพูดในงานจริงครั้งถัดไป
- ตัวอย่าง config ในสไลด์ตั้งใจใช้เพื่ออธิบายแนวคิดและ flow การใช้งาน จึงควรแทนค่า `api_key`, hostname และ URL ให้ตรงกับ environment จริงก่อนใช้งาน
- ถ้าจะพูดเรื่อง browser plugin ของ Wakapi เพิ่ม สามารถอ้างอิง endpoint `https://<your-host>/api/compat/wakatime/v1` จาก README ของ Wakapi ได้
