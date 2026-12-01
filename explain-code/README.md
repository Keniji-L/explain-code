# CODE COOL × LangMind — Web Application (`explain-code`)

เว็บแอปพลิเคชัน **Next.js 16 (App Router) + TypeScript + Tailwind CSS + Supabase** สำหรับโครงการ **CODE COOL × LangMind** (LangMind Use Case Challenge 2026)

ดูภาพรวมสถาปัตยกรรมและเอกสารทั้งหมดได้ที่ [README.md](../README.md) ด้านบนสุดของ Repository

## คำสั่งหลักสำหรับพัฒนาและตรวจสอบ

```bash
npm install
npm run dev       # รันเซิร์ฟเวอร์พัฒนาที่ http://localhost:3000
npx tsc --noEmit  # ตรวจสอบ TypeScript
npm run build     # สร้าง Production Build
```

## ความสามารถสำคัญที่เชื่อมกับ NECTEC LangMind

- **`/api/langmind/openapi`**: สเปก OpenAPI 3.0.3 ของเครื่องมือทั้ง 4 เส้น (`student-profile`, `classroom-radar`, `create-dungeon`, `explain-code`)
- **`/api/langmind/chat`**: สะพานเชื่อม Live LangMind Public Chat SSE (`google/gemma-3-27b-it` + RAG + `.xlsx`) พร้อมคัดกรอง Prompt Injection และถอดข้อความไฟล์/รูปภาพด้วย Vision OCR
- **`langmind-pack/`**: คลังความรู้ครุศาสตร์ภาษาไทยและตารางเกณฑ์ซ่อมเสริม 12 มิติ (`.md`, `.csv`, `.xlsx`)
- **ทางลัดกรรมการ (`1-Click Judge Demo`)**: บนหน้าแรก `/` และปุ่ม `"กรรมการ"` มุมซ้ายล่างทุกหน้าสำหรับสลับเข้าบัญชีสาธิตนักเรียน ครู และด่าน RPG ทดลองได้ทันที
