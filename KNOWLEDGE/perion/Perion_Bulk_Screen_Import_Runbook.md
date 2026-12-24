---
type: runbook
status: active
platform: perion
updated: 2026-12-11
source: Bulk creation validation and sync results (2026-12-10)
tags: [perion, target-r, bulk-import, xlsx, site-id, uuid]
related:
  - "[[00_PERION_INDEX]]"
  - "[[Perion_Data_Sync_Mapping]]"
---

# Perion Bulk Screen Import — สิ่งที่ต้องเช็กก่อน Sync

1. **เลือกจอ:** Perion-Ready ไม่ใช่รายการ Target-R ทั้งหมด: Tops จับ STC กับ Tops Monitor และใช้ตัวกรองจอโปรเจกต์ ส่วน Big C ยึด Group ที่กำหนด หากจอ Tops หายทั้งสาขา ให้ตรวจหัว `device`, `formation`/`image`, `STC` และแคช Google Sheets ฝั่งเซิร์ฟเวอร์ การ hard refresh เบราว์เซอร์ไม่ล้างแคชนี้ ใช้ MAC/Screen ID เป็นข้อความเพื่อรักษาเลข 0 นำหน้า
2. **ใช้ XLSX จากเทมเพลตเต็ม:** เติมใน `Screen List` แต่คงแท็บประกอบ หัว 3 แถว เซลล์ผสาน และชนิดข้อมูลไว้ เคยพบว่า CSV ที่หัวตรงและ XLSX ที่ตัดเหลือแท็บเดียวถูกปฏิเสธตั้งแต่ Upload ไม่ควรแปลงผ่าน Google Sheets เพราะ MAC บางแบบถูกตีความเป็นเลขยกกำลัง
3. **Site ID และค่าเดิม:** `Media Owner Site ID` ต้องมีใน Perion ใช้ Sites Export ล่าสุดยืนยัน ไม่เดาจาก STC หรือเติม prefix `BC` เอง ตรวจสถานะ Site แยกต่างหาก เทมเพลตนี้ไม่ใช้ `Unit ID`; `Enabled` ใน Perion CSV คือ `Active` ในเทมเพลต ให้ยึดค่า Perion เดิมเมื่อ MAC ตรงกัน ค่าเริ่มต้นฝั่ง Export คือ `FALSE` ไม่ใช่สถานะออนไลน์
4. **เวลาและ UUID:** Operating Hours ต้องมีครบ Open/Close 7 วันสำหรับจอในชุดส่ง และอยู่ในรูปเวลาที่ Validate รับ ไม่ใช้สูตร รอบนี้ใช้ Min/Max/Default 15 วินาที; เวลาไม่ทราบใช้ 08:00–22:00 ตามกติกางาน ค่า `24:00`/ปิดข้ามวันเคยทำให้ขึ้น `No selection` หรือ invalid hours; รอบแก้ใช้ `23:59:59` แล้วตรวจ Validate ใหม่ (เป็นการตัดช่วงหลังเที่ยงคืน ไม่ใช่เวลาเทียบเท่าเดิม) UUID ผิดรูปแบบหรือมี `-` นำหน้าให้เว้นว่าง ไม่สร้างค่าเอง; ถ้า UUID ถูกต้องแต่ผูกกับ MAC อื่น ให้ตรวจว่าเป็นเครื่องทดแทนหรือจอใหม่ก่อนเปลี่ยนค่า
5. **Sync ไม่ผ่านบางส่วน:** Export Screens CSV ใหม่แล้วเทียบกับไฟล์ที่เพิ่งส่งด้วย MAC ห้ามส่งชุดเดิมซ้ำทั้งก้อน หาก `uuid violates a unique constraint` แสดง UUID เดียวกันหลายแถว อย่าเหมาว่าทุก MAC ชน: เคสนี้เทียบ CSV ยืนยันว่าชนจริง 1 จอ อีก 9 จอส่งซ้ำโดยคง UUID เดิมแล้วสำเร็จ จอที่ชนมี record ใน Target-R แต่ metadata สาขาว่างและ Perion CSV เก่าระบุ `Not Use` จึงพักไว้ ไม่สร้างใหม่เพียงเพราะมี MAC หรือมีประวัติ Player ติดต่อ
