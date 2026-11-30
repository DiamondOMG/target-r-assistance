---
type: knowledge
status: active
platform:
  - perion
  - hivestack
  - target-r
tags:
  - perion
  - target-r
  - data-mapping
  - floor-cpm
  - screen-spec
  - csv-sync
created: 2026-11-30
updated: 2026-11-30
parent: "[[KNOWLEDGE/perion/00_PERION_INDEX]]"
related:
  - "[[KNOWLEDGE/perion/00_PERION_INDEX]]"
  - "[[SKILLS/hivestack_api]]"
  - "[[SKILLS/programmatic_cms_guide]]"
  - "[[SHEETS_INDEX]]"
---

# Perion Data Sync Mapping (Target-R + Google Sheets -> Perion / Hivestack)

> **Pyramid Navigation:** [`00_INDEX.md`](../../00_INDEX.md) (ยอดปิรามิด) > [`KNOWLEDGE/index.md`](../index.md) (ชั้นที่ 1) > [`00_PERION_INDEX.md`](00_PERION_INDEX.md) (ชั้นที่ 2) > **Perion Data Sync Mapping (ชั้นที่ 3)**

โครงสร้างการผสานข้อมูลระหว่าง **Target-R**, **Google Sheets (`Tops Monitor`)** และ **Act-X Programmatic CMS** เพื่อเตรียมข้อมูลจอให้ครบเทียบเท่า Perion CSV (สำหรับการตรวจสอบและซิงก์เข้า Hivestack / Perion ในอนาคต)

---

## 1. สถาปัตยกรรมแหล่งข้อมูล (Single Source of Truth)

| แหล่งข้อมูล | ขอบเขตที่รับผิดชอบ | ฟิลด์หลักที่ใช้งานสำหรับ Perion |
|---|---|---|
| **Target-R (`screen`)** | ข้อมูลระดับเครื่อง/จอ และสเปกฮาร์ดแวร์ | `screenId`, `STC`, `perionUnitId`, `hivestackUuid`, `openrtbUuid`, `label`, `customStatus`, `storeSection`, `widthOverride`/`screenWidth`, `heightOverride`/`screenHeight`, `physicalScreenWidth`, `physicalScreenHeight`, `screenSizeSpec`, `displaysConnected`, `blackCondition`, `createdMillis`, `modifiedMillis` |
| **Google Sheet: แท็บสาขา (`A:S`)** | ข้อมูลระดับสาขา + Router/Infra | `STC` (Col N), `retailer` (Col O), `site_name` (Col P), `zip_code` (Col Q), `region` (Col R), `city` (Col S), `gpsLatitude`/`gpsLongitude` (Col J–K), `progress` (Col L), `formation`, `image` |
| **Google Sheet: `Perion-FloorCPM`** | ตารางกฎราคาประมูลขั้นต่ำกลาง | แมป `Retailer` + `Signage Format` -> `Floor CPM` & `Network` |
| **Google Sheet: `Perion-ScreenSpec`** | ตารางขนาดจอกายภาพมาตรฐาน (cm) | แมป `AssetTypeId` / Keyword + ทิศทางจอ (`screenHeight > screenWidth`) -> `Physical screen width / height` |

---

## 2. การแมปฟิลด์สำคัญระหว่าง Target-R กับ Perion

- **Primary Keys ฝั่ง Perion (เก็บลง Target-R):**
  - `perionUnitId` ↔ Perion `Unit ID` (`unit_id`)
  - `hivestackUuid` ↔ Perion `Ad request API UUID` (`uuid`) *(หมายเหตุ: ถ้าขึ้นต้นด้วย `-` ถือว่ายังไม่พร้อม/ถูกปิดชั่วคราว)*
  - `openrtbUuid` ↔ Perion `OpenRTB UUID` (`openrtb_uuid`)
- **Pixel Resolution:** ใช้ `widthOverride || screenWidth` และ `heightOverride || screenHeight` (สำคัญสำหรับจอ **CateSign** ที่ `heightOverride = 540` -> `1920x540`)
- **Override Screen Count:** ใช้ `displaysConnected` โดยตรง — ถ้า `Number(displaysConnected) > 1` ให้ส่งค่าจำนวนจอ ถ้า `<= 1` ให้เว้นว่าง (ค่าเริ่มต้น = 1 จอ)
- **Operating Hours:** ใช้ `blackCondition` ของ Target-R สำหรับใช้อ้างอิง/แปลงเป็น `operating_hours` (168 ชม.)
- **Physical Size (cm):** อ่านจาก `physicalScreenWidth` / `physicalScreenHeight` บน TargetR ก่อน ถ้าว่างจึงค่อย Fallback ไปคำนวณจาก `Perion-ScreenSpec` (สลับ กว้าง↔สูง อัตโนมัติเมื่อเป็นแนวตั้ง `screenHeight > screenWidth`)

---

## 3. กฎในแท็บ `Perion-FloorCPM` (แคช KV 2 ชม.)

| `rule_id` | `retailer` | `network` | `perion_screen_type` | `match_signage_formats` | `floor_cpm` (THB) |
|---|---|---|---|---|---:|
| `TOPS_ARCH` | `Tops` | `ActMedia - Tops` | `TopsDigitalArch` | `Arch` | **271** |
| `TOPS_DIGITAL_TV` | `Tops` | `ActMedia - Tops` | `Digital TV` | `Walkway,Pillar,Wall 2x1,...,*` (Default) | **217** |
| `BIGC_KIOSK` | `BigC` | `ActMedia - Big C` | `Kiosk` | `Kiosk` | **195** |
| `BIGC_CATESIGN` | `BigC` | `ActMedia - Big C` | `CateSign` | `CateSign,Categorysignage` | **314** |
| `BIGC_DIGITAL_TV` | `BigC` | `ActMedia - Big C` | `Digital TV` | `Walkway,Digital TV,*` (Default) | **347** |

---

## 4. กฎในแท็บ `Perion-ScreenSpec` (แคช KV 2 ชม.)

| `spec_id` | `screen_size_label` | `match_asset_type_ids` | แนวนอน (`W x H cm`) | แนวตั้ง (`W x H cm`) | หมายเหตุ |
|---|---|---|---:|---:|---|
| `TV_55` | `55"` | `AS0120` | `123 x 70` | `70 x 123` | จอ SDK 55" และ `Arch` |
| `TV_43` | `43"` | `AS0119` | `96 x 55` | `55 x 96` | จอ SDK 43" |
| `TV_40` | `40"` | - | `96 x 55` | `55 x 96` | Big C Digital TV 40" |
| `CATESIGN` | `CateSign` | - | `92 x 27` | `27 x 92` | Big C CateSign (`1920x540`) |
| `KIOSK` | `Kiosk` | - | `93 x 55` | `55 x 93` | Big C Kiosk |

> **ข้อควรทราบสำหรับ Play Box (`AS0066`, `AS0124`):** กล่อง Android TV Box รุ่นเดียวกันสามารถเสียบได้ทั้งทีวี `43"` และ `55"` จึงต้องระบุ `physicalScreenWidth` / `physicalScreenHeight` (หรือ `screenSizeSpec`) รายจอสำหรับกล่องใหม่ที่ยังไม่อยู่ในระบบ Perion

---

## 5. สถานะ Perion Readiness ในหน้า `/map` (`Perion-Ready Mode`)

การดึงข้อมูล Perion-Ready ทำงานแบบ **Lazy Loading** (`GET /api/map-toolbox?mode=perion`) เพื่อไม่ให้ชะลอการเปิดหน้า `/map` ปกติ:
- **`Synced`** (เขียว): มี `perionUnitId` แล้ว และฟิลด์บังคับครบทุกช่อง (`site_name`, `zip_code`, `region`, `city`, `lat/long`, `Floor CPM`, `px`, `cm`, `hivestackUuid` ที่ไม่ขึ้นต้นด้วย `-`)
- **`Incomplete`** (เหลือง): มี `perionUnitId` แล้ว แต่ยังขาดฟิลด์บางรายการ (ดูรายการที่ขาดได้ในคอลัมน์ `Missing Fields`)
- **`Needs Create`** (น้ำเงิน): ยังไม่มี `perionUnitId` ใน TargetR (เป็นจอใหม่ที่ยังไม่ได้สร้างบนฝั่ง Perion)
