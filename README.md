# Production Assistant MVP 0.1.0

ต้นแบบ Frontend ด้วย React + TypeScript + Vite สำหรับตรวจสอบหน้าจอ PMS

## มีในรุ่นนี้
- Navy UI รองรับ Desktop และ Mobile
- Dashboard ภาพรวม
- รายการคำสั่งผลิตและหน้า WO Detail แบบ Combined
- WO หนึ่งใบมีหลายสินค้า และแสดงผลผลิต/งานดี/งานเสีย/ยอดโอน/Routing แยกตามสินค้า
- เมนูตั้งต้นสำหรับเครื่องจักร แม่พิมพ์ สินค้า และรายงาน
- Mock data เท่านั้น

## ยังไม่มี
- Backend / Database / Login / Permissions
- การบันทึกข้อมูลจริงและ Audit Log
- Workflow รับ-ส่งงาน, คลัง, สูตรวัตถุดิบ, Maintenance
- Offline/PWA และการสำรองข้อมูล

## วิธีเปิด
ติดตั้ง Node.js LTS แล้วรัน:

```bash
npm install
npm run dev
```

ตรวจสอบ build:

```bash
npm run build
```

**คำเตือน:** ยังไม่ใช่ระบบพร้อมใช้งานจริง ข้อมูลทั้งหมดเป็นตัวอย่างเพื่อ review หน้าจอเท่านั้น
