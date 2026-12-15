# วิธีเก็บ Resume_Tungmey บน GitHub (Windows)

## แนะนำ: ใช้ Lite ZIP เท่านั้น

1. แตกไฟล์ `Resume_Tungmey_Lite_V6_1.zip` ลงในโฟลเดอร์ที่ต้องการ เช่น Downloads. เปิดโฟลเดอร์ `Resume_Tungmey`.
2. เข้า https://github.com/new ลงชื่อเข้าใช้ ตั้ง Repository name = `Resume_Tungmey`, Description = `Private resume, career portfolio and reusable AI skill`, Visibility = **Private**. ไม่ต้องเลือก Add README, .gitignore หรือ license (ไฟล์มีมาแล้ว). สร้าง repository.
3. เปิด Git Bash หรือ Terminal ของ VS Code ภายในโฟลเดอร์ `Resume_Tungmey` ที่มี README.md อยู่รากโฟลเดอร์. ตรวจ `git --version` ถ้าไม่มีให้ติดตั้ง Git จาก https://git-scm.com/download/win.
4. รันทีละคำสั่ง (แทน YOUR-USERNAME ด้วย username จริง):

```bash
git init
git branch -M main
git add .
git status --short
git diff --cached --stat
# ตรวจรายการก่อน commit ต้องไม่มี local-only/ สลิป หรือหนังสือรับรองฉบับลับ
git commit -m "Initialize Resume Tungmey career workspace"
git remote add origin https://github.com/YOUR-USERNAME/Resume_Tungmey.git
git push -u origin main
```

หาก Git ถามชื่อ/อีเมล ให้ตั้งค่า `git config user.name "YOUR NAME"` และ `git config user.email "YOUR VERIFIED OR NOREPLY EMAIL"` แล้ว commit ใหม่; ลงชื่อเข้าผ่าน Git Credential Manager/browser หรือใช้ SSH ที่ตั้งไว้แล้ว; อย่าใส่ password/token ใน README หรือคำสั่งที่บันทึกลงไฟล์. ถ้า repository ไม่ว่างหรือมี remote อยู่แล้ว ให้หยุดตรวจ `git remote -v` และสถานะก่อน ห้าม force push.

5. เปิด repo บน GitHub ตรวจว่า visibility เป็น Private และเห็น README.md, SKILL.md, AGENTS.md, `website/`, `reference/`, `job-applications/`. ห้ามมี `local-only/`.

## วิธีไม่ใช้ terminal

สร้าง Private repo เช่นเดิม แล้วใช้ Add file → Upload files อัปโหลด **เฉพาะไฟล์และโฟลเดอร์นอก `local-only/`** ภายใน Lite folder (ไม่ใช่ ZIP; เว็บ GitHub ไม่ใช้ .gitignore ในการกรองไฟล์ที่เลือกอัปโหลดเอง) โดยคงโครงสร้างโฟลเดอร์และตรวจไฟล์ซ่อน เช่น `.gitignore`, `.agents`. Commit changes. หากเว็บไม่รักษาโฟลเดอร์หรือไฟล์ซ่อน ให้ใช้ Git CLI ตามด้านบน. GitHub จำกัดการอัปโหลดผ่านเบราว์เซอร์ 25 MiB ต่อไฟล์.

## อัปเดตครั้งถัดไป

```bash
git pull --ff-only
git status
git add README.md SKILL.md AGENTS.md GITHUB_SETUP.md reference website job-applications MANIFEST.csv
git diff --cached --stat
git commit -m "Update career portfolio and resume"
git push
```

รัน pull ก่อนแก้ไฟล์ ถ้ามี conflict ให้หยุดและตรวจสอบ ไม่ใช้ force. ถ้าต้องการดาวน์โหลดอีกเครื่อง: `git clone https://github.com/YOUR-USERNAME/Resume_Tungmey.git` (ต้องมีสิทธิ์).

## ข้อห้ามด้าน privacy

ไม่เปิด Pages สำหรับ repo นี้: Pages อาจเปิดเว็บให้คนทั่วไปแม้ repo Private. ใช้ไฟล์ offline ส่งให้ HR ที่ต้องการหรือจัดทำ public-safe copy แยก repo หลังลบลิงก์เอกสารส่วนตัวและข้อมูลติดต่อที่ไม่ต้องการเผยแพร่. หากยังเก็บ Full Backup เดิม ให้เก็บในที่ส่วนตัวที่มีการควบคุมสิทธิ์ ไม่ต้องแตกซ้ำหรืออัปโหลด. Gitignore ไม่ใช่ระบบเข้ารหัสและไม่ป้องกันไฟล์ที่ติดตามอยู่แล้ว. ไม่แชร์ Drive folder รวมให้คนที่ไม่ต้องการให้เห็นสลิป; ตรวจ Restricted/สิทธิ์เฉพาะผู้รับเอง.

## Official docs

- https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github
- https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## สำรองเอกสารต้นฉบับ (V6.1)
`local-only/` มีใบ Certificate และหนังสือรับรองฉบับจริง ซึ่ง Git จะ ignore ใน repository นี้. เก็บ ZIP ในพื้นที่ส่วนตัวและสำรองอีกชุดบนสื่อจัดเก็บหรือพื้นที่ cloud ที่ควบคุมสิทธิ์ (แนะนำเข้ารหัสก่อนอัปโหลด). ไม่อัปโหลด ZIP ทั้งก้อนเข้า GitHub หรือ public Pages; ถ้าจะจัดเก็บหลักฐานบน GitHub โดยเฉพาะ ให้ใช้ Private repository แยกและพิจารณาเข้ารหัสไฟล์ก่อน ไม่ใช้ repository เว็บไซต์.
