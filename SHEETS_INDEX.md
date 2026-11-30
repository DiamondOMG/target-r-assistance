---
type: index
status: active
updated: 2026-11-30
parent: "[[00_INDEX]]"
related:
  - "[[00_INDEX]]"
  - "[[SKILLS/targetr_system]]"
  - "[[SKILLS/team_knowledge]]"
---

# Sheets Index (เสาหลักชั้นที่ 1 — Data Catalog Google Sheets)

> **Pyramid Navigation:** [`00_INDEX.md`](00_INDEX.md) (ยอดปิรามิด) > **Sheets Index (ชั้นที่ 1)** > Schema & Keys ของแต่ละ Google Sheet (ชั้นที่ 2)

สารบัญและ Data Dictionary ของ Google Sheets ทั้งหมดที่เชื่อมต่อกับระบบ Jarvis เพื่อให้ AI Agent ทราบโครงสร้างข้อมูล (Schema), ความหมายของฟิลด์ และคีย์เชื่อมโยงก่อนเรียกอ่านข้อมูลจริงผ่าน Google Sheets API (เป็นเสาหลักชั้นที่ 1 ต่อจาก [`00_INDEX.md`](00_INDEX.md))

---

## 1. `Jarvis_TargetR_Master`

* **File ID:** `1K0hWy-Mgl52a7TR6Rzy8XvsGSjl7kwNmsm5sxqRpJoE`
* **สิทธิ์การเข้าถึง:** Editor
* **โฟลเดอร์:** `Jarvis_Workspace`
* **วัตถุประสงค์:** ฐานข้อมูล Master Reference และ Alias Mapping สำหรับค้นหาชื่อสาขาภาษาไทย คำย่อ และประเภทจอ
* **เงื่อนไขสำคัญ:** เป็น Static Reference ไม่ใช่ข้อมูลสด ห้ามใช้ฟิลด์ในชีตนี้อ้างอิงจำนวนจอหรือสถานะออนไลน์

### โครงสร้างแท็บและ Schema

| แท็บ | วัตถุประสงค์ | Schema (คอลัมน์) | คีย์เชื่อมโยง (Key) |
|---|---|---|---|
| **`Location`** | จับคู่ชื่อสาขาภาษาอังกฤษ-ไทย, คำย่อ, รหัส | `store_location`, `thai_name`, `aliases`, `retailer`, `store_code`, `notes` | `store_location` $\leftrightarrow$ `Screen.storeLocation`<br/>`store_code` $\leftrightarrow$ `Screen.storeCode, STC` |
| **`Projects`** | ข้อมูลโครงการและแบรนด์ค้าปลีก | `project_name`, `retailer`, `thai_name`, `aliases`, `notes` | `project_name` $\leftrightarrow$ `Screen.ProjectName` |
| **`Labels`** | ประเภทและโซนการติดตั้งจอ | `label_type`, `zone`, `thai_name`, `aliases`, `notes` | `label_type` $\leftrightarrow$ `Screen.signageType` |
| **`Team_Knowledge`** | คลังความรู้ส่วนกลางของทีม (Real-time Knowledge Base) | `topic_id`, `title`, `category`, `tags`, `content`, `updated_by`, `updated_at` | จัดการผ่าน `team_knowledge_search` / `team_knowledge_save` |

---

## 2. `Tops Monitor`

* **File ID:** `1FqkrWem-t83KALPVJ94jODKKrBwfuLhbsSJFzCQSy5w`
* **สิทธิ์การเข้าถึง:** Read-Only (Viewer)
* **โฟลเดอร์:** `Jarvis_Team_Workspace / Read Only`
* **วัตถุประสงค์:** แผนผังจุดติดตั้งจอและเราเตอร์บน Floor Plan (ภาพแปลนร้าน) ของ Tops Digital ทุกสาขา
* **Google Apps Script:** มีสคริปต์ Container-bound ควบคุมชีตนี้ (Script ID: `1OP4SHkfb9MNycyagi1zHewDr6z_YMH4AYDkFVHCvdprFJrIt88aKfk_1`, ดูคู่มือการแก้ไขโค้ดที่ [`SKILLS/tops_monitor_script.md`](SKILLS/tops_monitor_script.md) และโค้ดใน `SANDBOX/apps-script/`)

### โครงสร้างแท็บหลัก (Core Master Tabs)

| แท็บ | วัตถุประสงค์ | Schema (คอลัมน์) | คีย์เชื่อมโยง (Key) |
|---|---|---|---|
| **`Link2Store`** | ตารางจับคู่สาขาทางการ | `No.`, `Retail`, `Store Fomat`, `Full Code`, `Store Code`, `Store Name`, `Status` | `Full Code` = `STC`<br/>`Store Code` = `storeCode`<br/>`Store Name` = `storeLocation` |
| **`Store-Summary`** | สรุปความคืบหน้าของแต่ละสาขา | `storeLocation`, `storeCode`, `position`, `progress`, `retailer`, `retailer_type`, `branch_thai`, `gpsLatitude` | `storeLocation`, `storeCode`, `branch_thai` (ชื่อไทยทางการ) |
| **`GoogleSheet-TopsDigital-Summary`** | รวมรายการตำแหน่งจอทุกสาขา | `device`, `macaddress`, `number`, `position_x`, `position_y`, `image`, `formation`, `retailer_type` | รวมทุกจุดติดตั้งในชีตเดียว |
| **`Perion-FloorCPM`** | ตารางกฎ Floor CPM กลางสำหรับ Perion | `rule_id`, `retailer`, `network`, `perion_screen_type`, `match_signage_formats`, `floor_cpm`, `currency`, `notes` | จับคู่ `retailer` + `signageFormat` (แคช KV 2 ชม.) |
| **`Perion-ScreenSpec`** | ตารางขนาดจอกายภาพมาตรฐาน (cm) | `spec_id`, `screen_size_label`, `retailer`, `match_asset_type_ids`, `match_keywords`, `landscape_width_cm`, `landscape_height_cm`, `portrait_width_cm`, `portrait_height_cm` | จับคู่ `AssetTypeId` / Keyword + Orientation (แคช KV 2 ชม.) |
| **`README`** | ที่เก็บ Asset แผนผัง | ลิงก์ Cloudinary โฟลเดอร์เก็บภาพ Floor Plan | - |

### แท็บประจำสาขา (`TopsDigital-<StoreName>`, 120+ แท็บ — โครงสร้าง 19 คอลัมน์ `A:S`)

> **หมายเหตุสถาปัตยกรรม:** ตำแหน่งและข้อมูล `screen` ถูกย้ายไปเก็บที่ **Target-R** เป็น Single Source of Truth แล้ว ในแท็บสาขาของ Google Sheet จะเก็บเฉพาะ **อุปกรณ์ Router/Infra (`A:E`)** และ **ข้อมูลระดับสาขา (`F:S` แถว 2)** ส่วนคอลัมน์ตั้งแต่ `V+` เป็นต้นไปเป็นข้อมูล Router S/N, WiFi และ Link2Store

| คอลัมน์ | ชื่อฟิลด์ (`A1:S1`) | ความหมาย | ตัวอย่าง / การนำไปใช้ |
|---|---|---|---|
| `A–E` | `device`, `macaddress`, `number`, `position_x`, `position_y` | ข้อมูลตำแหน่ง Router/Infra บนผังร้าน | `router`, `D0FC`, `1`, `74.9%`, `52.5%` |
| `F–H` | `image`, `formation`, `retailer_type` | ลิงก์ภาพแปลน, สัดส่วนผัง, ประเภทห้าง | `https://res.cloudinary.com/...`, `1`, `Market` |
| `I–L` | `branch_thai`, `gpsLatitude`, `gpsLongitude`, `progress` | ชื่อไทยสาขา, พิกัดแผนที่, สถานะงาน | `เซนต์หลุยส์`, `13.70661`, `100.52697`, `success` |
| `M–O` | `storeLocation`, `STC`, `retailer` | ชื่อสาขา, รหัส `STC` เชื่อม Target-R, แบรนด์ | `TopsDigital-SaintLouis`, `TM090`, `Tops` |
| `P–S` | `site_name`, `zip_code`, `region`, `city` | ที่อยู่/ชื่อสาขาตามมาตรฐาน Perion | `Tops Market - Saint Louis`, `10120`, `Bangkok Metropolis`, `Sathorn` |

> **หมายเหตุ:** แท็บที่ขึ้นต้นด้วยตัวเลข (เช่น `142 TM142...`) ให้มองข้าม เนื่องจากยังไม่มีข้อมูล

