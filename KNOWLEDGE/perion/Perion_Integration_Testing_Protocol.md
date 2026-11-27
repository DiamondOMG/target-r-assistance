---
type: reference
status: active
platform:
  - perion
  - hivestack
tags:
  - perion
  - hivestack
  - integration
  - testing
  - uat
  - proof-of-play
created: 2026-11-27
updated: 2026-11-27
parent: "[[00_PERION_INDEX]]"
related:
  - "[[00_PERION_INDEX]]"
  - "[[Perion_Ad_Server_Integration_API]]"
  - "[[SKILLS/hivestack_api]]"
---

# Perion Integration Testing Protocol

> **Pyramid Navigation:** [`00_INDEX.md`](../../00_INDEX.md) > [`KNOWLEDGE/index.md`](../index.md) > [`00_PERION_INDEX.md`](00_PERION_INDEX.md) > **Perion Integration Testing Protocol**
>
> **เอกสารต้นฉบับ:** [`Perion_Integration_Testing_Protocol.pdf`](../Perion_Integration_Testing_Protocol.pdf)

แนวทางขั้นตอนการทดสอบเพื่อเชื่อมต่อ CMS / Screen Player ของ Publisher เข้ากับ **Perion Ad Server** แบ่งเป็น 2 ระยะ ได้แก่ **Phase 1: UAT Sandbox** และ **Phase 2: Production Test**

---

## 1. ภาพรวมกระบวนการ (Overview & Flow)

```mermaid
flowchart TD
    subgraph P1 [Phase 1 — Sandbox UAT]
        A1["Test campaign setup<br/>(Perion สร้าง test campaign + แชร์ API key)"] --> A2["Ad workflow test<br/>(Publisher รัน loop 3 วัน + เก็บ proof of plays)"]
        A2 --> A3["Compare reports & validate<br/>(Perion + Publisher เทียบรายงาน ≤ 1% discrepancy)"]
    end

    subgraph P2 [Phase 2 — Production]
        B1["Onboarding & campaign setup<br/>(Perion onboard จอจาก template + แชร์ API key)"] --> B2["Ad workflow test<br/>(Publisher รัน loop 3 วันบน 3 จอจริง + เก็บ proof of plays)"]
        B2 --> B3["Compare reports & validate<br/>(Perion + Publisher เทียบรายงาน ≤ 1% discrepancy)"]
    end

    A3 --> B1
    B3 --> C["Integration complete<br/>(Org activated & เปิดสิทธิ์ login)"]
```

> **หมายเหตุ:** บาง Publisher อาจต้องทำครบทั้ง 2 Phase ขณะที่บางรายอาจข้ามไป **Production Test** ได้เลย ขึ้นอยู่กับระบบ CMS ที่ใช้และประวัติการเชื่อมต่อกับ Perion ก่อนหน้า

### กติกาสำคัญเรื่องสิทธิ์ Login และระยะเวลา
- **สิทธิ์ Login เข้า Perion Platform:** จะได้รับ **หลังจาก Production Test ผ่านการ Sign off แล้วเท่านั้น** — ระหว่างช่วง UAT และ Production Test จะยังไม่มีสิทธิ์ Login และไม่จำเป็นต้องใช้ เพราะฝั่ง Perion เป็นผู้ดำเนินการตั้งค่าฝั่ง Ad Server ให้ทั้งหมด
- **ระยะเวลา (Typical Timeline):** ประมาณ **3 สัปดาห์** ตั้งแต่ต้นจนจบ (หากส่งข้อมูล Inventory, Sample Creatives และรายงานตรงเวลา และไม่พบความคลาดเคลื่อนที่ต้องไล่หาสาเหตุ) — *ระยะเวลานี้ไม่รวม System Build Time กรณีผู้ให้บริการพัฒนา Proprietary CMS เอง*

### บทบาทหน้าที่ (Roles at a glance)

| ฝ่าย | หน้าที่รับผิดชอบ |
|---|---|
| **Perion** | สร้าง Test Campaign, ออก API Credentials, Onboard Live Inventory จาก Onboarding Template และตรวจเทียบยอดรายงานในแต่ละ Phase |
| **Publisher** | เชื่อมต่อ CMS ด้วย Credentials ที่ได้รับ, รัน Test Loop บนจอที่กำหนด และส่ง Proof-of-Play Report เพื่อเทียบยอด |

---

## 2. Phase 1 — UAT Sandbox

ตรวจสอบความถูกต้องของการเชื่อมต่อทางเทคนิคและการรายงานข้อมูลในสภาพแวดล้อมทดสอบก่อนนำจอจริงเข้าระบบ

### 2.1 Setup & Configuration
- **Perion:** สร้าง Test Campaign เฉพาะใน **UAT Environment** พร้อมส่งมอบ API Key และ Endpoint URLs ให้ Publisher
- **Publisher:** นำ Credentials ไปเชื่อมต่อ CMS เข้ากับ Perion Ad Server (ดูรายละเอียดการเรียก API ที่ [`Perion_Ad_Server_Integration_API.md`](Perion_Ad_Server_Integration_API.md))

### 2.2 Execution & Monitoring
Publisher รัน Loop ต่อไปนี้ต่อเนื่องเป็นเวลา **3 วัน** บนจอทดสอบที่ตรวจสอบได้ง่าย:
1. **Send ad request:** Player ยิง Ad Request ไปยัง Perion Ad Server
2. **Play or skip:** หากได้ Creative ที่สมบูรณ์ให้เล่นบนจอทดสอบ; หากไม่ได้ (เช่น Empty VAST) ให้ข้าม Spot นั้นไปเล่นคอนเทนต์ถัดไป
3. **Confirm playback:** หลังเล่นสำเร็จ Player ต้องส่ง Play Confirmation กลับไปยัง Perion (ภายในไม่เกิน 30 นาที) และบันทึก Play Event ลงใน CMS ของตัวเอง

> **ทำไมต้อง 3 วัน?** เพื่อให้มีปริมาณข้อมูลมากพอสำหรับตรวจจับปัญหาที่อาจเกิดขึ้นใน Workflow เช่น การเล่นสื่อ, การส่ง Play Confirmation หรือปัญหาเครือข่าย
>
> **ข้อกำหนดของจอทดสอบ (Test Screen Requirement):** จอที่ใช้ทดสอบใน Phase 1 **ต้องไม่เป็นจอที่เปิดเผยต่อสาธารณะ** ควรเป็นจอภายใน (เช่น จอทดสอบในออฟฟิศ) ห้ามใช้จอหน้าร้านที่ลูกค้ามองเห็น เนื่องจากจะแสดง Test Ads และ Test Content ตลอดช่วง UAT

### 2.3 Validation & Success Criteria
เมื่อครบ 3 วัน Publisher ต้องส่ง **Proof-of-Play Report** จากระบบของตนเองเพื่อเทียบกับข้อมูลที่ Perion บันทึกได้:

- **รูปแบบไฟล์:** **CSV** หรือ **Excel**
- **คอลัมน์ที่ต้องมี:** `Date`, `Hour`, `Screen ID`, `Plays`
- **ต้องระบุ Time zone:** ใส่เป็นบรรทัด Header ด้านบนของไฟล์ หรือแจ้งผู้ติดต่อฝั่ง Perion แยกต่างหาก

ตัวอย่างรายงาน (EST report):

| Date | Hour | Screen ID | Plays |
|---|---|---|---|
| `2025-06-04` | `0` | `Perion Test` | `16` |
| `2025-06-04` | `1` | `Perion Test` | `78` |
| `2025-06-04` | `2` | `Perion Test` | `81` |

> **เกณฑ์ผ่าน (Success Metric):** ค่าความคลาดเคลื่อน (**Discrepancy**) ระหว่างรายงานของ Publisher กับข้อมูลในแพลตฟอร์ม Perion ต้อง **≤ 1%** — หากสูงกว่า 1% ทั้งสองฝ่ายต้องร่วมกัน Troubleshoot หาสาเหตุและทดสอบซ้ำจนกว่าจะผ่านเกณฑ์

---

## 3. Phase 2 — Production Test

ทดสอบซ้ำบนสภาพแวดล้อม **Live Production** ด้วย Inventory จริงก่อนปิดงานเชื่อมต่อ

### 3.1 Onboarding & Campaign Setup
- **Perion:** Onboard Screen Inventory ของ Publisher (จาก Official Onboarding Template) ขึ้นบน Live Platform และสร้าง Production Test Campaign ที่ Target มายังจอของ Publisher พร้อมแชร์ Production API Key
- **Publisher:** เตรียม **Live Production Screens (3 จอ)** สำหรับทดสอบ พร้อม **Sample Creatives** ที่จะนำมาเล่นบนจอเหล่านั้น

### 3.2 Execution & Validation
- Publisher รัน Loop และจัดส่ง Proof-of-Play Report เหมือนขั้นตอนใน Phase 1 (ข้อ 2.2 และ 2.3) เป็นเวลา **3 วัน** บน Live Production Environment กับ **3 จอที่ Onboard แล้ว**
- ใช้เกณฑ์ผ่านเดิมคือ **Discrepancy ≤ 1%**

### 3.3 Integration Complete
เมื่อ Production Test ผ่านการ Sign off แล้ว:
- **Org ของ Publisher จะถูก Activate**
- **ได้รับ Login Access เข้าสู่ Perion Platform** เป็นขั้นตอนสุดท้ายของการเชื่อมต่อทางเทคนิค
