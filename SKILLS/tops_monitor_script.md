# Skill: การตรวจสอบและแก้ไข Apps Script ของชีต Tops Monitor

## เป้าหมาย

ใช้แนะนำและจัดการโค้ด **Google Apps Script** ที่ผูกอยู่กับชีต **`Tops Monitor`** (Container-bound Script) เพื่อให้ AI Agent สามารถดึงโค้ดล่าสุดมาตรวจสอบ วิเคราะห์ปัญหา ปรับแต่งฟังก์ชัน หรือ push โค้ดกลับขึ้นชีตเมื่อผู้ใช้สั่ง

---

## ข้อมูลประจำโปรเจกต์ (Project Identifiers)

- **ชีตที่เกี่ยวข้อง:** `Tops Monitor` (ดูรายละเอียด Schema ที่ [`SHEETS_INDEX.md`](../SHEETS_INDEX.md))
- **Google Sheet ID:** `1FqkrWem-t83KALPVJ94jODKKrBwfuLhbsSJFzCQSy5w`
- **Apps Script ID:** `1OP4SHkfb9MNycyagi1zHewDr6z_YMH4AYDkFVHCvdprFJrIt88aKfk_1`
- **โฟลเดอร์เก็บโค้ด Local:** [`SANDBOX/apps-script/`](../SANDBOX/apps-script/)
- **เครื่องมือจัดการ:** Google Clasp CLI (`@google/clasp`)

---

## โครงสร้างและหน้าที่ของไฟล์สคริปต์ในโปรเจกต์

| ไฟล์ | ขนาด | หน้าที่สำคัญ |
|---|---|---|
| **`Code.js`** | 419 บรรทัด | **Web App API / Entry Point:**<br/>- `doGet(e)` ให้บริการ Web App API รับพารามิเตอร์ `action`<br/>- `action=summary`: สรุปข้อมูลจากแท็บ `TargetR-TopsDigital-Summary`<br/>- `action=googlesheet-topsdigital-summary`: สรุปข้อมูลจากแท็บ `GoogleSheet-TopsDigital-Summary`<br/>- มีการเชื่อมต่อ Target-R REST API (`https://stacks.targetr.net/rest-api/v1/screens/`) |
| **`GoogleSheet-TopsDigital-Summary.js`** | 270 บรรทัด | **รวบรวมตำแหน่งจอรายสาขา:**<br/>- `createScreenGoogleSheetSummary()` วนลูปอ่านข้อมูลทุกแท็บที่ขึ้นต้นด้วย `TopsDigital-`<br/>- สกัดฟิลด์จอ (`device`, `macaddress`, `position_x/y`, `branch_thai`, `lat/long`, `formation`)<br/>- เขียนลงแท็บ `GoogleSheet-TopsDigital-Summary` |
| **`Store_Sumary.js`** | 180 บรรทัด | **สรุปข้อมูลระดับสาขา:**<br/>- `createStoreSummary()` วนลูปอ่านข้อมูลแถวที่ 2 ของทุกแท็บ `TopsDigital-`<br/>- สรุปภาพรวมรายสาขา (`storeLocation`, `storeCode`, `progress`, `retailer_type`, `gps`) ลงแท็บ `Store-Summary` |
| **`Index.js`** | 160 บรรทัด | **สารบัญแท็บชีต:**<br/>- `createSheetIndex()` จัดทำแท็บ `INDEX` พร้อม Hyperlink วิ่งไปแต่ละแท็บ<br/>- ใช้ `naturalCompare()` เรียงลำดับชื่อสาขาแบบธรรมชาติ (2 มาก่อน 10) |
| **`appsscript.json`** | 10 บรรทัด | **Manifest Configuration:** กำหนด V8 Engine, Timezone (`Asia/Bangkok`) และ Web App Permissions |

---

## คำสั่งสำหรับ Agent ในการจัดการโค้ด

### 1. ดึงโค้ดล่าสุด (Pull)
เมื่อต้องการตรวจดูโค้ดเวอร์ชันล่าสุดจากหน้าชีต:
```bash
cmd.exe /c "npx @google/clasp pull --rootDir SANDBOX/apps-script"
```
*(ใน Git Bash ใช้: `npx @google/clasp pull --rootDir SANDBOX/apps-script`)*

### 2. อัปโหลดโค้ดกลับขึ้นชีต (Push)
เมื่อแก้ไขโค้ดใน `SANDBOX/apps-script/` เสร็จสิ้นและต้องการอัปเดตไปยังชีต:
```bash
cmd.exe /c "npx @google/clasp push --rootDir SANDBOX/apps-script"
```
> [!CAUTION]
> **สำคัญมาก:** คำสั่ง `push` มีผลกระทบต่อ Production ของชีต Tops Monitor ทันที **ต้องถามยืนยันผู้ใช้ (User) ก่อนรันเสมอ** ตามกฎระเบียบของระบบ
