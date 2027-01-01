# ใบไม้สอวน. — Playful POSN Biology Planner

เว็บแอปวางแผนเตรียมสอบ **สอวน.ชีววิทยา** สำหรับนักเรียนหอใน ออกแบบด้วยระบบดีไซน์แบบ Tactile Playful Learning App (รองรับทั้ง Light Mode และ Dark Mode อ่านในหอ, เก็บข้อมูลใน `localStorage` พร้อม Export/Import `.json`)

- **ใช้งานออนไลน์ (GitHub Pages):** https://zenku10893-arch.github.io/POSN.aa/

## ฟีเจอร์หลัก
- **แผนวันนี้ & ตารางสัปดาห์ (`แผนวันนี้`):** Checklist งานอ่านหนังสือประจำวันพร้อมระดับความสำคัญ, ปุ่มติ๊กเสร็จพร้อม **Undo (ย้อนกลับ)**, ระบบ **เลื่อนวันแบบไม่รู้สึกผิด (Shame-free Reschedule)**, ตารางสัปดาห์ จ–อา, นับถอยหลังวันสอบ, Anti-Zero Streak และ 3-Tier Energy Mode (`Peak Flow` / `Standard` / `Survival`)
- **จับเวลาโฟกัส (`จับเวลาโฟกัส`):** กฎ 2 นาที (Two-Minute Ignition), ตัวจับเวลา 15–90 นาทีเชื่อมตรงจากงานที่เลือก, เสียงฝนกันเสียงหอใน และตัวนับจังหวะวอกแวก
- **เช็กอินรายวัน & วิเคราะห์อุปสรรค (`เช็กอิน & สถิติ`):** กราฟชั่วโมงอ่าน 7 วัน, วิเคราะห์สิ่งรบกวน 7/30 วัน, Dorm Blocker Coach และสร้างโน้ตเชื่อมโยง `[[Wikilinks]]` ส่งเข้า **Obsidian** พร้อมวางแผนวันพรุ่งนี้
- **เส้นทาง สอวน. (`เส้นทาง สอวน.`):** Goal Journey 6 หมวดหลัก + ครบ 65 หัวข้อ สอวน.ชีววิทยา, ดาวความมั่นใจ 1–5, จดโน้ต, ส่งเข้าแผนวันนี้ และส่งออก `POSN-Biology-MOC.md`
- **ทวนความจำ (`ทวนความจำ`):** Active Recall Flashcards & Error Log พร้อม Daily Quiz 1–3 ข้อ และ Spaced Repetition อัตโนมัติ
- **AI Automation (Multi-Provider):** รองรับ Google Gemini API และ OpenAI-compatible (OpenAI / OpenRouter / Groq) พร้อมค้นหาโมเดลฟรีอัตโนมัติ

## Custom Companion Assets (`assets/`)
- `assets/companion-welcome.png` — มาสคอตต้นกล้าทักทาย (Hero Banner & Header)
- `assets/companion-focus.png` — มาสคอตใส่หูฟังอ่านหนังสือ (Focus Timer & Empty State)
- `assets/companion-success.png` — มาสคอตฉลองความสำเร็จ (Check-in / Quiz / Daily Progress)
- `assets/companion-rest.png` — มาสคอตพักชาร์จพลัง (Survival Mode & Reschedule Recovery)
- `assets/source/` — Contact sheet ต้นฉบับและ `asset-manifest.json`