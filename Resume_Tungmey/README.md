# Resume_Tungmey — Lite V6.1 + Document Backup

Private career workspace | Chidchamai Chanamarn | Career Portfolio V6.0.

## เปิดใช้งาน

แตก ZIP แล้วเปิด `website/index.html` ด้วย Chrome โดยเก็บไฟล์ในโฟลเดอร์เดิม ไม่ต้องติดตั้งหรือ build เว็บทำงานแบบ local; ลิงก์ Drive ต้องใช้อินเทอร์เน็ตและสิทธิ์เข้าถึง

- `SKILL.md`: คำสั่ง AI แบบใช้ซ้ำ (แนบพร้อมข้อมูลอ้างอิงเมื่อต้องการใช้ ไม่ได้ติดตั้งอัตโนมัติ)
- `AGENTS.md`: กฎสำหรับ coding agents
- `reference/`: master profile, ทักษะที่ยืนยัน, แหล่งอ้างอิง และการตัดสินใจ
- `website/`: HTML/CSS/JS, รูปโปรไฟล์หนึ่งรูป, รายการ Certificate ใน certificates.js เท่านั้น
- `job-applications/`: Resume V4 ล่าสุด PDF/DOCX สำหรับนนทบุรีและพระราม 9 แยกจากเว็บ พร้อม JD reference
- `GITHUB_SETUP.md`: วิธีอัปโหลดและอัปเดตผ่าน Git
- `MANIFEST.csv`: ทะเบียนไฟล์และ SHA-256 (ไม่รวมตัว manifest เอง)

## ใช้ครั้งต่อไป

แนบ SKILL.md กับไฟล์ใน reference/ ที่เกี่ยวข้อง แล้วสั่ง “ใช้ Resume_Tungmey Skill อัปเดตเรซูเม่ โดยคงประสบการณ์เดิมทั้งหมดและไม่เพิ่มข้อมูลที่ไม่จริง” ใช้ master profile เป็นทะเบียนข้อมูล และรักษาเว็บไซต์ให้ตรงกัน

## นโยบายลดขนาด

ไม่เก็บเว็บ V1–V4, offline HTML ซ้ำ, ZIP ซ้อน, รูป mockup/QA, สำเนา Skill, catalog JSON ที่ซ้ำกับ JavaScript, สำเนาข้อความประสบการณ์, หรือ Resume รุ่นเก่า ในโปรเจกต์นี้ เก็บ PDF และ DOCX ล่าสุดเพราะใช้คนละหน้าที่ (ส่งสมัครงาน/แก้ไข) ใช้ Git history แทนการเก็บไฟล์หลายรุ่น เก็บใบประกาศและหนังสือรับรองต้นฉบับอย่างละหนึ่งชุดใน `local-only/` สำหรับสำรองแบบออฟไลน์; เว็บไซต์ยังเปิดเอกสารจาก Drive ตามลิงก์เดิม; resume1.pdf อยู่ในแชทหรือชุดสำรองเดิม ไม่ได้คัดลอกมาในชุด Lite ไม่มีการลบไฟล์จาก Drive หรือแก้ไขชุดสำรองเดิม

## ความเป็นส่วนตัว

ใช้ Private repository เท่านั้น ไม่เปิด public GitHub Pages เนื่องจากเว็บมีลิงก์โฟลเดอร์ Drive ที่มีเอกสารส่วนตัวและข้อมูลติดต่อ ผู้ที่เข้าถึง HTML สามารถอ่านลิงก์ได้เสมอ ใช้ Restricted ใน Drive สำหรับเอกสารเงินเดือนและหนังสือรับรอง; noindex ไม่ใช่ authentication ไม่มีการเปลี่ยนสิทธิ์หรือ push จริง ชุด V6.1 มีหนังสือรับรองและใบ Certificate จริงใน `local-only/` ซึ่งต้องเก็บเป็นส่วนตัว; ไม่รวมสลิปเงินเดือนหรือไฟล์ที่อยู่บ้านเต็ม

## สถานะ

ประสบการณ์ 3 บริษัท 20 หัวข้อ (9/7/4), 11 ใบประกาศ, Data Analytics case study และ Development/AI ครบ ไม่ได้ตรวจสอบ issuer หรือข้อมูลดิบโดยอิสระ

## V6.0
เพิ่มเมนู Data Analytics และ Web Programming, ปุ่มเปิด Hikari StressCare และ GitHub source, พร้อม PDF เรซูเม่กลางที่ `website/Chidchamai_Chanamarn_Resume.pdf` (ไม่ใช่ Resume เฉพาะตำแหน่ง) เปิดได้จากหน้าเว็บโดยตรงและมี hyperlink ไปยังผลงาน/เอกสารประกอบ. ไม่เพิ่มไฟล์เว็บ Offline ซ้ำ. ลิงก์ Hikari เป็น URL ที่เคยเผยแพร่ ตรวจสอบ uptime ปัจจุบันไม่ได้.

## V6.1 — Original evidence backup
- `local-only/certificates/`: 10 original files representing 11 certificates; D38.pdf contains both Data Analytics certificates.
- `local-only/employment-letters/`: 2 original employment letters (Ocean Life and Ngern Tid Lor). No Abstract letter was supplied.
- `local-only/MANIFEST.csv`: SHA-256 inventory of 12 evidence files. Do not upload `local-only/` to the web or ordinary GitHub repository. The ZIP is not encrypted. Keep a second secure backup outside this device. No payslip is included.
- The V6 website, its downloadable general PDF, and the latest two targeted applications remain unchanged.
