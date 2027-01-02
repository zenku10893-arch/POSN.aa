# ใบไม้สอวน. — POSN Biology Planner (PWA)

เว็บแอปวางแผนเตรียมสอบ **สอวน.ชีววิทยา** สำหรับนักเรียนหอใน ออกแบบแบบ Mobile-first สไตล์แอปเนทีฟ รองรับ Light/Dark Mode ใช้ฟอนต์ **LINE Seed Sans TH** แบบ Self-hosted ใช้งานแบบออฟไลน์ได้เต็มรูปแบบ (ยกเว้นฟีเจอร์ AI) เก็บข้อมูลใน `localStorage` พร้อม Export/Import `.json`

- **ใช้งานออนไลน์ (GitHub Pages):** https://zenku10893-arch.github.io/POSN.aa/

## ฟีเจอร์หลัก
- **วันนี้:** งานวันนี้ด้านบนสุดพร้อมปุ่ม FAB `+ เพิ่ม`, Checklist 44px พร้อม **ย้อนกลับ (Undo)**, **เลื่อนวัน**, ตารางสัปดาห์ จ–อา, นับถอยหลังวันสอบ, Streak และเลือกพลัง `เต็มที่` / `ปกติ` / `เหนื่อย` พร้อมแผนแนะนำแบบพับเก็บได้
- **โฟกัส:** ตัวจับเวลาอยู่ด้านบนสุด (กฎ `2 นาที` และ 15–90 นาที) คำนวณจาก Timestamp จริงเพื่อให้แม่นยำเมื่อพับแอป รองรับ Screen Wake Lock เสียงฝน ตัวนับวอกแวก และทริคอ่านในหอแบบพับเก็บได้
- **เช็กอิน:** กราฟชั่วโมงอ่าน 7 วัน (SVG), วิเคราะห์สิ่งรบกวน 7/30 วัน, Dorm Blocker Coach และสร้างโน้ตเชื่อมโยง `[[Wikilinks]]` ส่งเข้า **Obsidian**
- **แผนเรียน:** สรุป 6 หมวดแบบกระชับ ครบ 65 หัวข้อ สอวน.ชีววิทยา, ช่องค้นหาติดขอบบน (Sticky Search), พับหมวดที่ยังไม่ได้เรียนอัตโนมัติ, ดาวความมั่นใจ 1–5, จดโน้ต และส่งออก `POSN-Biology-MOC.md`
- **ทวนจำ:** Active Recall Flashcards & Error Log (คำถามอยู่ด้านบน ปุ่มแก้ไข/ลบอยู่มุมการ์ด) พร้อม Daily Quiz และ Spaced Repetition อัตโนมัติ
- **ตั้งค่า:** ย้ายไปปุ่มมุมขวาบน เพื่อให้แท็บล่างเหลือ 5 เมนู — รวม Heatmap, เป้าหมาย, สลับโหมดสี, AI Automation (Gemini / OpenAI / OpenRouter / Groq) และ Export/Import/Reset JSON
- **เพื่อนเดินเล่น (Desktop Mate):** ตัวจิ๋ว 2D เดินเล่นทุกหน้า (น้องใบไม้พร้อมใช้ + เพิ่มเพื่อนด้วยรูปหน้าใส่ตัวจิ๋วหรือสติกเกอร์ PNG/GIF ไม่เกิน 320 KB), จิ้มคุย/ลากวางได้, นั่งอ่านหนังสือเงียบตอนจับเวลาโฟกัส และเปิด/ปิดได้เร็วจากปุ่มมุมขวาบน

## PWA & ฟอนต์ออฟไลน์
- `manifest.webmanifest` — `display: "standalone"`, ชื่อไทย `ใบไม้สอวน.`, path แบบ relative สำหรับ `/POSN.aa/`, ไอคอน `192x192`, `512x512`, `maskable 512x512` และ `apple-touch-icon.png` (`180x180`)
- `sw.js` — Service Worker แคชหน้าแอป ไอคอน มาสคอต และฟอนต์ `LINE Seed Sans TH` เพื่อเปิดใช้ออฟไลน์ได้ พร้อมปุ่ม **อัปเดต** เมื่อมีเวอร์ชันใหม่ (ไม่รีโหลดอัตโนมัติ)
- `assets/fonts/` — `LINESeedSansTH-Regular.woff2`, `LINESeedSansTH-Bold.woff2`, `LINESeedSansTH-ExtraBold.woff2`
- `assets/icons/` — ไอคอนแอปสำหรับ Android / Desktop / iOS Home Screen

## Custom Companion Assets (`assets/`)
- `assets/companion-welcome.png` — มาสคอตต้นกล้าทักทาย
- `assets/companion-focus.png` — มาสคอตใส่หูฟังอ่านหนังสือ
- `assets/companion-success.png` — มาสคอตฉลองความสำเร็จ
- `assets/companion-rest.png` — มาสคอตพักชาร์จพลัง
- `assets/source/` — Contact sheet ต้นฉบับและ `asset-manifest.json`