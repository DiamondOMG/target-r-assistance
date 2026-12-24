---
type: index
status: active
platform:
  - perion
  - hivestack
tags:
  - perion
  - hivestack
  - dooh
  - ad-server
  - vast
  - integration
  - testing
created: 2026-11-27
updated: 2026-11-30
parent: "[[KNOWLEDGE/index]]"
related:
  - "[[00_INDEX]]"
  - "[[KNOWLEDGE/index]]"
  - "[[SKILLS/hivestack_api]]"
  - "[[Perion_Ad_Server_Integration_API]]"
  - "[[Perion_Integration_Testing_Protocol]]"
  - "[[Perion_Data_Sync_Mapping]]"
  - "[[Perion_Bulk_Screen_Import_Runbook]]"
---

# 00_PERION_INDEX (ดัชนีย่อยชั้นที่ 2 — Perion / Hivestack Ad Server)

> **Pyramid Navigation:** [`00_INDEX.md`](../../00_INDEX.md) (ยอดปิรามิด) > [`KNOWLEDGE/index.md`](../index.md) (ชั้นที่ 1) > **Perion / Hivestack (ชั้นที่ 2)** > เอกสาร API / Testing Protocol (ชั้นที่ 3)

คลังความรู้สำหรับการเชื่อมต่อ Screen Player / CMS เข้ากับ **Perion (Hivestack) Ad Server** รวมถึงขั้นตอนการทดสอบ UAT Sandbox และ Production Test

## Main Notes

- [`Perion_Ad_Server_Integration_API.md`](Perion_Ad_Server_Integration_API.md) — คู่มือเชื่อมต่อ Perion Ad Server API (Ad Serving VAST 2.0, Creatives pre-cache 24 ชม., Play Confirmation ภายใน 30 นาที, Endpoint UAT/Prod, Header Auth `hs-auth`, Error Codes และ Domain Whitelisting)
- [`Perion_Integration_Testing_Protocol.md`](Perion_Integration_Testing_Protocol.md) — ขั้นตอนและเกณฑ์ทดสอบการเชื่อมต่อ 2 ระยะ (Phase 1 UAT Sandbox 3 วัน + Phase 2 Production Test 3 วันบน 3 จอจริง, รูปแบบ Proof-of-Play Report, เกณฑ์ Discrepancy ≤ 1% และเงื่อนไขการรับสิทธิ์ Login)
- [`Perion_Data_Sync_Mapping.md`](Perion_Data_Sync_Mapping.md) — โครงสร้างการแมปข้อมูลระหว่าง Target-R + Google Sheets (`Perion-FloorCPM`, `Perion-ScreenSpec`, ฟิลด์ `site_name/zip_code/region/city`, `perionUnitId`, `displaysConnected`) เพื่อเตรียมข้อมูลและ Export CSV พร้อมซิงก์เข้า Perion

- [`Perion_Bulk_Screen_Import_Runbook.md`](Perion_Bulk_Screen_Import_Runbook.md) — เทมเพลต XLSX, Site ID, Operating Hours, UUID ซ้ำ และการส่งซ้ำเฉพาะจอที่ยังไม่เข้า

## เอกสารอ้างอิงและ Skill ที่เกี่ยวข้อง

- **เอกสาร PDF ต้นฉบับ:**
  - [`Perion_Ad_Server_Integration_API_Doc.pdf`](../Perion_Ad_Server_Integration_API_Doc.pdf)
  - [`Perion_Integration_Testing_Protocol.pdf`](../Perion_Integration_Testing_Protocol.pdf)
- **Inventory / Unit Management API (`apps.hivestack.com`):** ดูเพิ่มเติมที่ [`SKILLS/hivestack_api.md`](../../SKILLS/hivestack_api.md) (สำหรับการจัดการจอ, รหัส `external_id` / `unit_id`, `api/v2/units`, และ Session JWT vs `hs-auth`)
