# CommentGG — หมายเหตุสำหรับ Claude

## ขีดจำกัดฟังก์ชันของ Vercel (สำคัญ)
- โปรเจกต์นี้ใช้ Vercel แพ็กเกจ Hobby ซึ่งจำกัด Serverless Functions ไว้ 12 ตัวต่อ deployment
  (ทุกไฟล์ในโฟลเดอร์ `api/` = 1 ฟังก์ชัน) — ตอนนี้ใช้ครบ 12 ตัวแล้ว
- **ห้ามเพิ่มไฟล์ใหม่ใน `api/` โดยไม่ถามเจ้าของก่อน** ต้องเตือนและขออนุญาตก่อนทุกครั้ง
- ทางเลือกที่ไม่ต้องเพิ่มฟังก์ชัน: รวม action เข้าไฟล์เดิม (เช่น post-detail รองรับ `pagePostId`)
  หรือวางโค้ดที่ใช้ร่วมกันไว้ใน `lib/` (ไฟล์นอก `api/` ไม่นับ)

## เลขเวอร์ชัน
- `APP_VERSION` ใน index.html โชว์ท้ายเมนูผู้ใช้ ใช้เช็คว่ามือถือโหลดเวอร์ชันล่าสุดหรือยัง — อัปเดตเป็นวันเวลา (เวลาไทย) ทุกครั้งที่ deploy

## Cloudflare Workers (ตั้งแต่ 14/11/2026)
- เว็บจริง: https://commentgg.cs-exe.workers.dev (Webhook ของแอป Facebook ทั้ง 3 แอปชี้มาที่ /api/webhook ของลิงก์นี้)
- Vercel แผนฟรีโดนระงับเพราะใช้โควตาเกิน — ย้ายไป Cloudflare Workers: ไฟล์เว็บ static ฟรีไม่จำกัด, `/api/*` วิ่งผ่าน `worker.js` ที่เรียกโค้ดเดิมใน `api/` (โควตาฟรี 100,000 ครั้ง/วัน)
- แก้ logic ที่ `api/*` ตามเดิม ใช้ได้ทั้ง Vercel และ Cloudflare; ถ้าเพิ่ม endpoint ใหม่ต้องเพิ่มใน `worker.js` ด้วย
- `lib/push.cjs` ส่ง Web Push เองด้วย Web Crypto (ไม่ใช้ไลบรารี web-push แล้ว); `lib/node-adapter.mjs` แปลง Request ให้ฟังก์ชันแบบ (req,res)
- ตั้งค่าใน `wrangler.toml` (nodejs_compat, assets) + `.assetsignore` — ค่าลับตั้งใน Cloudflare dashboard: SUPABASE_SERVICE_ROLE_KEY, META_VERIFY_TOKEN/META_APP_SECRET (ไม่บังคับ)

## ระบบแปล Gemini (ตั้งแต่ 04/12/2026)
- `api/translate.mjs` ใช้ Gemini เป็นตัวหลัก (ค่าลับ `GEMINI_API_KEY` ใน Cloudflare, บังคับรุ่นได้ด้วย `GEMINI_MODEL`) บริการแปลฟรีเดิมเหลือเป็นตัวสำรอง — prompt บังคับแปลตรงตามที่พิมพ์ คงชื่อเฉพาะ/ตัวเลข; ตอบ `missingNumbers` ให้หน้าเว็บเตือนถ้าตัวเลขหาย
- เช็คว่าตั้งคีย์แล้วหรือยังที่ `/api/health` (ช่อง `gemini`)
- หน้าเว็บ: หน้าต่างแชตแปลมุมซ้ายล่าง (`#tlWidget`, ฟังก์ชัน `tl*`) มีแท็บ แปล / ประวัติแปล / คำตอบเก่า — ไม่มีปุ่มไหนส่งข้อความเอง แค่คัดลอกหรือใส่ลงกล่องตอบ
- ปุ่ม "แปลก่อนส่ง" โชว์ทุกเพจที่ `pages.reply_lang` ไม่ใช่ th (แปลเป็นภาษานั้น) + เพจใน `TRANSLATE_ENABLED_PAGE_IDS` (แปลเป็นอังกฤษ)
- ประวัติแปลอยู่ในตาราง Supabase `translation_history` (RLS: เห็นตามสิทธิ์เพจ, แปลแบบไม่ระบุเพจเห็นเฉพาะตัวเอง); ค้นคำตอบเก่าค้นจาก `feed_items.admin_reply` (มี index pg_trgm)
