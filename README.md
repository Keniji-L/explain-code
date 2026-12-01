# CODE COOL × LangMind (LangMind Use Case Challenge 2026)

**โค้ดคูล × แลงก์ไมด์: ระบบพี่เลี้ยงปัญญาประดิษฐ์รู้เท่าทันโค้ดแบบเกมสวมบทบาท (RPG) พร้อมระบบวิเคราะห์จุดอ่อนรายมิติสำหรับผู้เรียนและครูผู้สอน**

- **Live Web Application:** https://youroom.cc (`https://www.youroom.cc`)
- **Live LangMind Public Agent:** https://langmind.in.th/public/agents/f2bad4ec-9dcb-44f7-946b-00b88dd4c73c/chat
- **OpenAPI 3.0.3 Tool Spec:** `https://www.youroom.cc/api/langmind/openapi`

---

## ปัญหาและแนวคิดหลัก (Bidirectional Closed-Loop)

- **ปัญหาที่พบ:** ผู้เรียนสั่งให้ Generative AI สร้างโค้ดได้อย่างรวดเร็ว แต่ไม่สามารถอ่านไล่การทำงานรายบรรทัดและตรวจจับจุดผิดพลาด (Logic Bug / AI Hallucination) ได้ ส่วนแชทบอตทั่วไปมักเฉลยคำตอบตรงๆ ทำให้ไม่เกิดการเรียนรู้จริง
- **ทางออกของระบบ:** เชื่อมแพลตฟอร์มเกมอ่านโค้ด **CODE COOL** (วัดผล 12 มิติตาม Block Model `T1–F4` และ PRIMM 7 ภาษา) เข้ากับ **NECTEC LangMind AI Agent Platform** แบบสองทิศทาง:
  1. **Socratic Mentor ข้างหน้าจอ:** รับรู้บริบทหน้าจอปัจจุบัน (ตัดค่าเฉลย `correctIndex` ทิ้ง) เพื่อตั้งคำถามชวนคิดทีละขั้น พร้อมแนบรูปภาพ/ไฟล์โค้ดอ่านผ่าน Vision OCR และคัดกรอง Prompt Injection
  2. **12-Cell Diagnosis -> RPG Remedial Dungeon:** เรียก OpenAPI Tool (`student-profile`, `create-dungeon`) ดึงคะแนนจริงและค้นตารางเกณฑ์ซ่อมเสริม `.xlsx` บน LangMind เพื่อสร้างด่านเกม RPG 3 เฟส (`CD1`) ส่งให้กดเล่นได้ทันที
  3. **Teacher Copilot & Zero-Code KB:** สรุปจุดอ่อนรายห้อง (`classroom-radar`) พร้อมแผนสอน 15 นาที และให้ครูอัปเดตคลังความรู้ `.md`/`.xlsx` บน LangMind ได้เองโดยไม่ต้องแก้ซอร์สโค้ด

---

## โครงสร้างหลักใน Repository (`explain-code/`)

- `app/api/langmind/` — OpenAPI 3.0.3 spec (`/openapi`), Tool Runtime (`/tools/[tool]`), และ Hybrid SSE Chat Bridge + Multimodal OCR (`/chat`)
- `app/components/` — `GlobalLangMindDock`, `LangMindAgentPanel`, `LangMindContext`, `JudgeTestPanel`, `JudgeQuickTestDock`, `BlockModelGrid`, `TeacherDashboard`, `dungeon/*`
- `app/lib/` — `langmind.ts`, `curriculum.ts`, `custom-dungeon.ts`, `explain-code.ts`, `judge-demo.ts`, `language-tracks.ts`
- `langmind-pack/` — เอกสาร Knowledge Base (`01_block_model_12_cells_th.md`, `02_primm_socratic_pedagogy_th.md`, `03_ai_code_pitfalls_7_languages_th.md`, `04_remedial_rubric_table.csv/.xlsx`) และคู่มือตั้งค่าเอเจนต์

---

## วิธีรันโปรเจกต์ในเครื่อง

```bash
cd explain-code
npm install
npm run dev
```

เปิดเบราว์เซอร์ไปที่ `http://localhost:3000` (หน้าแรกมีแผง **ทางลัดสำหรับกรรมการ 1-Click Judge Demo** สำหรับทดสอบบัญชีนักเรียน ครู และด่านทดลองได้ทันที)
