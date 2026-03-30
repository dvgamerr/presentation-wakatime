---
marp: true
theme: default
paginate: true
size: 16:9
title: หอจารึกกาลรหัส
description: จากความลับของการจดเวลา ไปสู่ WakaTime และ Wakapi
style: |
  :root {
    --bg: #05080d;
    --bg2: #0b1218;
    --ink: #edf7ff;
    --muted: #8ca0b3;
    --green: #79f7c1;
    --cyan: #63d4ff;
    --amber: #ffc35c;
    --line: rgba(121,247,193,.18);
    --line-strong: rgba(99,212,255,.34);
    --panel: rgba(12,18,24,.88);
    --panel-2: rgba(8,12,17,.92);
  }
  section {
    font-family: "IBM Plex Sans Thai", "Anuphan", "Sarabun", "Noto Sans Thai", sans-serif;
    background:
      linear-gradient(rgba(121,247,193,.028) 1px, transparent 1px),
      linear-gradient(90deg, rgba(121,247,193,.028) 1px, transparent 1px),
      radial-gradient(circle at 82% 12%, rgba(99,212,255,.14), transparent 16%),
      radial-gradient(circle at 14% 88%, rgba(121,247,193,.12), transparent 18%),
      linear-gradient(180deg, var(--bg) 0%, var(--bg2) 100%);
    background-size: 28px 28px, 28px 28px, auto, auto, auto;
    color: var(--ink);
    padding: 56px 68px;
    position: relative;
    overflow: hidden;
  }
  section::before {
    content: "";
    position: absolute;
    inset: 18px;
    border: 1px solid var(--line);
    border-radius: 12px;
    box-shadow:
      inset 0 0 0 1px rgba(99,212,255,.06),
      0 0 0 1px rgba(0,0,0,.2);
    pointer-events: none;
  }
  h1, h2, h3, p, ul, ol, pre, table, blockquote, div, img {
    position: relative;
    z-index: 1;
  }
  h1 {
    font-size: 2.3em;
    line-height: 1.02;
    margin: 0 0 .22em;
    color: #fff;
    letter-spacing: .015em;
    font-weight: 700;
    text-shadow: 0 0 24px rgba(99,212,255,.12);
  }
  h2 {
    font-size: 1.44em;
    margin: 0 0 .45em;
    color: #fff;
    padding: 10px 14px;
    border: 1px solid var(--line);
    border-left: 6px solid var(--green);
    background: linear-gradient(90deg, rgba(121,247,193,.09), rgba(0,0,0,0));
    border-radius: 10px;
  }
  h3 {
    font-size: .8em;
    text-transform: uppercase;
    letter-spacing: .16em;
    color: var(--cyan);
    margin: .1em 0 .8em;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  p, li, td, th {
    font-size: .86em;
    line-height: 1.42;
  }
  ul {
    padding-left: 1.05em;
    margin: .2em 0 0;
  }
  strong, b {
    color: #fff;
  }
  a {
    color: var(--cyan);
  }
  code {
    font-family: "JetBrains Mono", "IBM Plex Mono", "Cascadia Code", Consolas, monospace;
    background: rgba(99,212,255,.08);
    border: 1px solid rgba(99,212,255,.14);
    color: #d9f5ff;
    padding: .1em .28em;
    border-radius: 6px;
  }
  pre {
    margin: .35em 0 0;
    background: rgba(7,11,15,.96);
    border: 1px solid var(--line-strong);
    border-radius: 10px;
    padding: 16px 18px;
    box-shadow: inset 0 0 0 1px rgba(255,255,255,.02);
  }
  pre code {
    background: transparent;
    border: 0;
    color: #dbf3ff;
    padding: 0;
    font-size: .76em;
    line-height: 1.35;
  }
  img {
    border-radius: 10px;
    border: 1px solid var(--line);
    box-shadow: 0 10px 22px rgba(0,0,0,.22);
  }
  .eyebrow {
    display: inline-block;
    padding: 8px 14px;
    border: 1px solid var(--line);
    border-radius: 6px;
    background: rgba(121,247,193,.08);
    color: #d8fff0;
    font-size: .68em;
    letter-spacing: .14em;
    text-transform: uppercase;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  .tagline {
    max-width: 860px;
    color: #d7e8f4;
    font-size: 1em;
    line-height: 1.45;
  }
  .muted {
    color: var(--muted);
  }
  .hero-chips,
  .pill-row {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-top: 20px;
  }
  .hero-chips span,
  .pill-row span {
    display: inline-block;
    padding: 7px 12px;
    border-radius: 6px;
    border: 1px solid var(--line);
    background: rgba(10,15,20,.9);
    font-size: .64em;
    letter-spacing: .12em;
    color: #d6fdf0;
    text-transform: uppercase;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  .hero-aside {
    margin-top: 28px;
    max-width: 420px;
    padding: 16px 18px;
    background: rgba(8,12,17,.9);
    border: 1px solid var(--line);
    border-left: 4px solid var(--green);
    color: var(--muted);
    font-size: .78em;
  }
  section.hero {
    padding-top: 98px;
  }
  section.hero h1 {
    font-size: 2.9em;
    max-width: 760px;
  }
  .card-grid {
    display: grid;
    gap: 16px;
    margin-top: 14px;
  }
  .card-grid.two {
    grid-template-columns: repeat(2, 1fr);
  }
  .card-grid.three {
    grid-template-columns: repeat(3, 1fr);
  }
  .card,
  .panel,
  .signal,
  .step,
  .feature {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 18px 20px;
    box-shadow: inset 0 0 0 1px rgba(255,255,255,.02);
  }
  .card b,
  .signal b,
  .step b,
  .feature b,
  .panel b {
    display: block;
    margin-bottom: 6px;
    color: var(--green);
    font-size: .92em;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  .signal-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-top: 14px;
  }
  .columns {
    display: flex;
    gap: 24px;
    align-items: stretch;
  }
  .col {
    flex: 1;
  }
  .flow {
    white-space: pre;
    font-family: "JetBrains Mono", "IBM Plex Mono", "Cascadia Code", Consolas, monospace;
    font-size: .68em;
    line-height: 1.38;
    color: #ddfff4;
    background: var(--panel-2);
    border: 1px solid var(--line-strong);
    border-radius: 10px;
    padding: 18px 20px;
  }
  .band {
    margin-top: 18px;
    padding: 14px 18px;
    border-radius: 8px;
    background: linear-gradient(90deg, rgba(121,247,193,.08), rgba(99,212,255,.06));
    border: 1px solid var(--line);
    border-left: 5px solid var(--cyan);
    font-size: .8em;
    color: #eff7ff;
  }
  .stamp {
    display: inline-block;
    padding: 10px 16px;
    border-radius: 6px;
    background: rgba(121,247,193,.08);
    border: 1px solid var(--line);
    color: #d8fff0;
    font-size: .82em;
    font-weight: 700;
    letter-spacing: .12em;
    margin-bottom: 16px;
    text-transform: uppercase;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  .reveal-card {
    max-width: 660px;
    padding: 22px 24px;
    border-radius: 10px;
    background: rgba(7,11,15,.92);
    border: 1px solid var(--line-strong);
    box-shadow: inset 0 0 0 1px rgba(255,255,255,.02);
    font-size: .92em;
    line-height: 1.48;
  }
  .mini {
    margin-top: 14px;
    color: var(--muted);
    font-size: .66em;
    line-height: 1.45;
    max-width: 720px;
  }
  .steps {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin: 14px 0 18px;
  }
  .step .num {
    display: inline-flex;
    width: 34px;
    height: 34px;
    align-items: center;
    justify-content: center;
    margin-bottom: 10px;
    border-radius: 6px;
    background: rgba(99,212,255,.12);
    border: 1px solid var(--line-strong);
    color: #e6fbff;
    font-weight: 700;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  .stack {
    display: grid;
    gap: 12px;
    max-width: 600px;
  }
  .compare {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;
    margin-top: 12px;
  }
  .feature-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
    margin-top: 14px;
    max-width: 620px;
  }
  .feature b {
    color: var(--cyan);
  }
  .summary-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-top: 18px;
  }
  .closing-note {
    margin-top: 22px;
    max-width: 820px;
    font-size: .94em;
    color: #dbe8ff;
  }
  .small {
    font-size: .72em;
  }
  .tiny {
    font-size: .62em;
  }
  footer {
    color: rgba(220,240,255,.48);
    font-size: .56em;
    font-family: "JetBrains Mono", "IBM Plex Mono", "IBM Plex Sans Thai", "Anuphan", "Cascadia Code", Consolas, sans-serif;
  }
  section.reveal h1 {
    font-size: 2.7em;
    max-width: 700px;
  }
  section.closing h1 {
    font-size: 2.35em;
    max-width: 900px;
  }
---

<!-- _class: hero -->
<div class="eyebrow">mystery tech talk • 15 นาที</div>

# หอจารึกกาลรหัส

<p class="tagline">มีบางสิ่งคอยจดว่าเราใช้เวลาไปกับภาษา โปรเจกต์ และบริบทใดบ้าง<br>โดยที่เราแทบไม่ต้องกดเริ่มหรือหยุดอะไรเลย</p>

<div class="hero-chips">
  <span>silent tracking</span>
  <span>coding habits</span>
  <span>self-hosted ending</span>
</div>

<!-- เปิดด้วย hook สั้น ๆ แล้วเฉลยทันทีในสไลด์ถัดไป -->

---

<!-- _class: reveal -->
![bg right:41%](./assets/wakatime-editor-dashboard.png)

# WakaTime

<div class="reveal-card">WakaTime คือบริการเก็บสถิติการเขียนโค้ดอัตโนมัติจาก plugin และ desktop app โดยส่ง heartbeats ไปประมวลผล แล้วสรุปออกมาเป็น dashboard ส่วนตัวหรือทีม</div>

<div class="pill-row">
  <span>500k+ developers</span>
  <span>89 editors</span>
  <span>open-source plugins</span>
</div>

<div class="mini">วันนี้จะตอบ 3 เรื่องให้ครบ: WakaTime จับเวลาอย่างไร, อ่าน dashboard ยังไงให้ได้ insight, และถ้าอยากคุมข้อมูลเองจะไปต่อกับ Wakapi แบบไหน</div>

<!-- เฉลยเร็ว แล้วพาเข้าเนื้อหาหลักทันที -->

---

## WakaTime จับเวลาได้อย่างไร

<div class="columns">
  <div class="col">
    <div class="flow">Editor / IDE / Browser
        │
        │ edit / save / switch file
        ▼
Plugin / CLI / Desktop app
        │
        │ heartbeat
        ▼
Activity backend
        │
        ├── aggregate durations
        ├── classify by project / language
        └── expose dashboard / API / badges</div>
  </div>
  <div class="col">
    <div class="panel"><b>หัวใจของเรื่องนี้</b>ไม่ใช่ stopwatch แต่คือ heartbeat จากการพิมพ์, save, เปลี่ยนไฟล์ และกิจกรรมต่อเนื่องใน editor</div>
    <div class="panel" style="margin-top:14px"><b>FAQ ของ WakaTime</b>อธิบายว่า plugin จะส่ง heartbeat ทุก 2 นาทีเมื่อยัง active อยู่ในไฟล์เดิม</div>
    <div class="panel" style="margin-top:14px"><b>เรื่อง AFK</b>ถ้าหยุดพิมพ์เกิน keystroke timeout ที่ตั้งไว้ ระบบจะหยุดนับให้เอง</div>
  </div>
</div>

<div class="band">ข้อดีคือเราไม่ต้องกดเริ่มหรือหยุดเอง จึงได้ข้อมูลที่ใกล้กับการทำงานจริงกว่าการจับเวลาด้วยมือ</div>

<!-- อธิบายกลไกให้ชัดตั้งแต่ต้น หลังเฉลยชื่อแล้ว -->

---

## สิ่งที่ WakaTime บอกเราได้

<div class="signal-grid">
  <div class="signal"><b>Project</b>เวลาจริงตกอยู่กับงานไหน มากกว่าที่เราคิดไว้หรือไม่</div>
  <div class="signal"><b>Language</b>สัดส่วนเวลาถูกใช้กับ code, query, config หรือ docs แบบไหน</div>
  <div class="signal"><b>Editor / IDE</b>เรากระจายงานหลายเครื่องมือเกินไปหรือเปล่า</div>
  <div class="signal"><b>File / Entity</b>เวลาส่วนใหญ่ถูกกินโดย feature หลัก หรือจมอยู่กับไฟล์จุกจิก</div>
  <div class="signal"><b>Machine / OS</b>การย้ายเครื่องหรือย้ายบริบทส่งผลต่อ flow ของงานแค่ไหน</div>
  <div class="signal"><b>Trend</b>สัปดาห์นี้ดีขึ้น, หลุดโฟกัส, หรือมี context switching หนักกว่าสัปดาห์ก่อน</div>
</div>

<!-- ใช้สไลด์นี้แทนทั้งประโยชน์และมุมมองการตีความ -->

---

## เริ่มใช้ WakaTime ใน 3 ขั้น

<div class="steps">
  <div class="step"><div class="num">1</div><b>ติดตั้ง plugin</b>เลือก editor หรือ IDE ที่ใช้ทุกวันก่อน 1–2 ตัว</div>
  <div class="step"><div class="num">2</div><b>ใส่ API key</b>ให้ client รู้ว่าจะส่ง heartbeats ไปบัญชีไหน</div>
  <div class="step"><div class="num">3</div><b>ปล่อยให้ข้อมูลสะสม</b>อย่างน้อย 7 วันก่อนเริ่มตีความจริงจัง</div>
</div>

<div class="columns">
  <div class="col">

```ini
# ~/.wakatime.cfg
[settings]
api_key = <your-wakatime-api-key>
```

  </div>
  <div class="col" style="font-size:12px;">
    <div class="panel"><b>สิ่งที่ควรจำ</b>FAQ ของ WakaTime ระบุว่า plugin จะเก็บจากการพิมพ์, save, เปลี่ยนไฟล์ และทุก 2 นาทีเมื่อยัง active อยู่ในไฟล์เดิม</div>
    <div class="panel" style="margin-top:14px"><b>เรื่อง AFK</b>ถ้าหยุดพิมพ์เกิน keystroke timeout ที่ตั้งไว้ plugin จะหยุดนับสถิติให้เอง</div>
  </div>
</div>

<!-- ให้คนดูเห็นว่าการเริ่มใช้จริงง่ายมาก -->

---

![bg right:46%](./assets/wakatime-dashboard.png)

## อ่าน dashboard ยังไงให้ได้ insight จริง

<div class="stack">
  <div class="panel"><b>Projects</b>เช็กว่าเวลาจริงวิ่งไปตามแผนงานหลัก หรือไหลไปกับงานแทรก</div>
  <div class="panel"><b>Languages</b>อ่านบริบทของงาน ไม่ใช่เอาไว้วัดว่าเรา “เป็น dev ภาษาอะไร” เพียงอย่างเดียว</div>
  <div class="panel"><b>Editors / Machines</b>ดูรูปแบบการย้ายบริบทหลายเครื่อง หลาย IDE หรือหลาย workflow</div>
  <div class="panel"><b>Trends</b>เทียบสัปดาห์ต่อสัปดาห์ เพื่อหา bottleneck และช่วงที่โฟกัสดีที่สุด</div>
</div>

<div class="mini">ข้อสำคัญคืออย่าดูแค่ภาษาอันดับ 1 ให้ดูด้วยว่าเวลาหายไปกับ config, docs, query หรือ integration มากแค่ไหน</div>

<!-- ใช้สไลด์นี้ชวนคนดูอ่านสถิติแบบตีความ ไม่ใช่แค่เสพ dashboard -->

---

## เมื่อไรควรขยับจาก WakaTime ไป Wakapi

<div class="compare">
  <div class="panel">
    <h3>อยู่กับ WakaTime ต่อ เมื่อ</h3>
    <ul>
      <li>ต้องการ setup เร็วที่สุด</li>
      <li>อยากได้ dashboard สำเร็จรูปทันที</li>
      <li>ยังไม่ได้กังวลเรื่องเก็บข้อมูลไว้ใน infra ของตัวเอง</li>
    </ul>
  </div>
  <div class="panel">
    <h3>ขยับไป self-hosted เมื่อ</h3>
    <ul>
      <li>อยากคุมฐานข้อมูลและการ deploy เอง</li>
      <li>อยากต่อ observability เช่น Prometheus หรือ Grafana</li>
      <li>ต้องการย้ายระบบอย่างค่อยเป็นค่อยไป โดยยังใช้ client เดิม</li>
    </ul>
  </div>
</div>

<div class="band">Wakapi ไม่ได้บังคับให้เลิกใช้ WakaTime ทันที แต่เป็นทางต่อสำหรับคนที่อยากคุมข้อมูลและ deployment เอง</div>

<!-- ปูทางไป Wakapi โดยชี้ pain point ที่ hosted ไม่ตอบโจทย์ -->

---

![bg right:40%](./assets/wakapi-dashboard.webp)

## Wakapi คือภาคต่อแบบ self-hosted

<div class="panel"><b>Wakapi</b>คือ backend สำหรับสถิติการเขียนโค้ดแบบ free, open-source, self-hosted และรองรับแนวคิดแบบ WakaTime-compatible</div>

<div class="feature-grid">
  <div class="feature"><b>Client เดิมใช้ต่อได้</b>เพราะอาศัย WakaTime client tools ฝั่ง editor</div>
  <div class="feature"><b>Feature หลักครบ</b>มี statistics, badges, weekly reports และ REST API</div>
  <div class="feature"><b>ขยายต่อได้</b>รองรับ Prometheus exports และต่อ Grafana ได้</div>
  <div class="feature"><b>เลือกโหมดได้</b>ใช้ทั้ง <code>wakapi.dev</code> หรือ deploy เองด้วย Docker / Compose</div>
</div>

```bash
docker volume create wakapi-data
docker run -d --init -p 3000:3000 \
  -e "WAKAPI_PASSWORD_SALT=<salt>" \
  -v wakapi-data:/data \
  --name wakapi ghcr.io/muety/wakapi:latest
```

<!-- ให้คนดูเห็นว่า self-hosted ไม่ได้น่ากลัวเกินไป -->

---

## ใช้ WakaTime ร่วมกับ Wakapi ได้ 3 แบบ

<div class="columns">
  <div class="col">
    <h3>แบบ A: เปลี่ยนปลายทางไป Wakapi</h3>

```ini
[settings]
api_url = http://localhost:3000/api
api_key = <your-wakapi-api-key>
```

  </div>
  <div class="col">
    <h3>แบบ B: ส่งสองที่พร้อมกัน</h3>

```ini
[settings]
api_key = defaults-to-this-api-key-when-not-defined-below

[api_urls]
.* = https://wakapi.example.com/api|wakapi-api-key
.* = https://api.wakatime.com/api/v1|wakatime-api-key
```

  </div>
</div>

<div class="panel" style="margin-top:16px"><b>แบบ C: relay ผ่าน Wakapi</b>ใน README ของ Wakapi ระบุว่าสามารถ forward heartbeats ไป WakaTime ได้จากเมนู Integrations เหมาะกับการย้ายระบบแบบไม่สะดุด</div>

<div class="mini">สรุปสั้น ๆ คือ เริ่มที่ WakaTime ได้ ย้ายไป Wakapi ได้ และช่วงรอยต่อก็ให้ทั้งสองฝั่งอยู่ร่วมกันได้</div>

<!-- อธิบายว่า WakaTime กับ Wakapi ไม่ได้เป็นคู่แข่งเสมอไป แต่ทำงานคู่กันได้ -->

---

## เอาสถิติไปใช้ต่อให้เกินกว่า dashboard

<div class="card-grid three">
  <div class="card"><b>GitHub profile</b>ใช้ <code>abordage/wakatime-box</code> ดึงสถิติไปอัปเดต gist อัตโนมัติ</div>
  <div class="card"><b>Badge / public stats</b>โชว์ coding footprint ใน README หรือหน้า profile ได้ทันที</div>
  <div class="card"><b>Observability</b>ถ้าใช้ Wakapi สามารถต่อ Prometheus และ Grafana เพื่อมองภาพรวมเพิ่มได้</div>
</div>

```yaml
- uses: abordage/wakatime-box@v3
  with:
    GH_TOKEN: ${{ secrets.GH_TOKEN }}
    GIST_ID: ${{ secrets.GIST_ID }}
    WAKA_API_KEY: ${{ secrets.WAKA_API_KEY }}
    WAKATIME_BASE_URL: 'https://wakapi.example.com/api'
```

<div class="mini">README ของ wakatime-box ระบุว่ารองรับ self-hosted backend เช่น Wakapi ผ่านตัวแปร <code>WAKATIME_BASE_URL</code></div>

<!-- ปิดด้วยภาพว่า data ชุดนี้เอาไปใช้ต่อได้จริง ไม่ใช่จบแค่ใน dashboard -->

---

<!-- _class: closing -->
## ถ้าจะเริ่มพรุ่งนี้ เลือกได้ 3 ทาง

<div class="summary-grid">
  <div class="panel"><b>เริ่มเร็วที่สุด</b>ใช้ <strong>WakaTime</strong><br>สมัคร, ติดตั้ง plugin, เก็บข้อมูลให้พออ่าน pattern</div>
  <div class="panel"><b>คุมข้อมูลเอง</b>ใช้ <strong>Wakapi</strong><br>deploy เอง, เก็บเอง, ต่อ API และ metrics เอง</div>
  <div class="panel"><b>ย้ายแบบไม่สะดุด</b>ใช้ <strong>WakaTime + Wakapi</strong><br>dual-write หรือ relay จนมั่นใจแล้วค่อยสลับเต็มตัว</div>
</div>

# สุดท้ายแล้ว “หอจารึกกาลรหัส” ไม่ใช่เวทมนตร์

<p class="closing-note">มันคือการเปลี่ยน heartbeat เล็ก ๆ จาก editor ให้กลายเป็นภาพใหญ่ของเวลาการทำงานของเรา และเมื่อถึงวันที่อยากถือสมุดบันทึกเล่มนั้นไว้เอง เราก็มี <strong>Wakapi</strong> เป็นภาคต่อที่สมเหตุสมผล</p>

<!-- ปิดให้จำได้ว่าเรื่องทั้งหมดพาไปจาก mystery สู่ WakaTime แล้วต่อออกไปที่ Wakapi -->
