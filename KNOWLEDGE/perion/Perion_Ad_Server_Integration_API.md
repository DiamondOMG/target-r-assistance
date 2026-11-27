---
type: reference
status: active
platform:
  - perion
  - hivestack
tags:
  - perion
  - hivestack
  - ad-server
  - vast
  - api
  - play-confirmation
created: 2026-11-27
updated: 2026-11-27
parent: "[[00_PERION_INDEX]]"
related:
  - "[[00_PERION_INDEX]]"
  - "[[Perion_Integration_Testing_Protocol]]"
  - "[[SKILLS/hivestack_api]]"
---

# Perion Ad Server Integration API

> **Pyramid Navigation:** [`00_INDEX.md`](../../00_INDEX.md) > [`KNOWLEDGE/index.md`](../index.md) > [`00_PERION_INDEX.md`](00_PERION_INDEX.md) > **Perion Ad Server Integration API**
>
> **เอกสารต้นฉบับ:** [`Perion_Ad_Server_Integration_API_Doc.pdf`](../Perion_Ad_Server_Integration_API_Doc.pdf)

คู่มือสำหรับการเชื่อมต่อ Screen Player กับ **Perion Ad Server** ครอบคลุมการยิงขอโฆษณา (Ad Request), การเล่น Creative, การยืนยันการเล่น (Play Confirmation) และการจัดการ Response / Error ต่าง ๆ

---

## 1. ภาพรวมบริการ (Overview)

Perion Ad Server เปิดให้บริการ 2 ส่วนหลักสำหรับ Player:

| Service | หน้าที่ |
|---|---|
| **Ad Serving** | ยิงขอโฆษณา 1 ชิ้นจาก Ad Server สำหรับจอที่ระบุ เป็น Core Call หลักที่ Player เรียกใช้ทุกครั้งที่ต้องการโฆษณา |
| **Creatives** | ดึงรายการ Creative ที่อาจถูกนำมาเล่นบนจอนั้นภายใน **24 ชั่วโมงข้างหน้า** เพื่อให้ Player ดาวน์โหลดและ Cache ล่วงหน้าได้ |

> **ข้อควรระวังเกี่ยวกับ `Creatives` service:**
> ห้ามใช้รายการจาก `Creatives` service เป็นแหล่ง Creative เพียงอย่างเดียว เนื่องจาก **ไม่รวม Creative จาก SSP อื่น** และ **Creative จาก eDSP จะปรากฏก็ต่อเมื่อการประมูล (Bidding) เริ่มต้นแล้วเท่านั้น** — ให้ใช้เพื่อ Pre-cache เท่าที่ทำได้ ไม่ใช่ Complete Inventory

---

## 2. วงจรการทำงานของ Ad Serving (6 ขั้นตอน)

```mermaid
flowchart LR
    A[1. Player ยิง Ad Request Endpoint] --> B[2. Ad Server จับคู่ Line Item / Test Creative]
    B --> C[3. ตอบกลับเป็น VAST 2.0 XML]
    C --> D[4. Player ดาวน์โหลดไฟล์จาก MediaFiles URL]
    D --> E[5. Player เล่น Creative บนจอ]
    E --> F[6. เรียก Impression URL ภายในไม่เกิน 30 นาที]
```

1. **Player ยิง Ad Request Endpoint** สำหรับจอที่ต้องการ (ดู Endpoint URLs ในหัวข้อที่ 4)
2. **ช่วงทดสอบ (Testing):** จะมี Test Line Item ที่ Target มายังจอทดสอบและผูกกับ Fixed Test Creative (ภาพนิ่งหรือวิดีโอ) เพื่อให้ได้ Response กลับมาทดสอบได้แน่นอน
3. **Ad Server ตอบกลับเป็นรูปแบบ VAST 2.0** — ใช้โครงสร้าง XML แบบเดียวกันทั้งภาพนิ่งและวิดีโอ:
   - `<Impression>`: **Single-use Play Confirmation URL** (ไม่ซ้ำกันในแต่ละ VAST Ad Request)
   - `<Error>`: URL สำหรับแจ้ง Error ของ VAST
   - `<Creatives>` -> `<Creative>` -> `<Linear>` -> `<Duration>` และ `<MediaFiles>` -> `<MediaFile>`: URL สำหรับดาวน์โหลดไฟล์สื่อ
   - `<AdSystem>Hivestack</AdSystem>` และ `<Extensions>` (`hivestack-attributes`)

   ตัวอย่างโครงสร้าง VAST Response จากเอกสาร (เช่น endpoint `/schedulevast` หรือ `/vast`):
   ```xml
   <VAST version="2.0">
     <Ad id="1" sequence="1">
       <InLine>
         <Impression>
           <![CDATA[ https://uat.hivestack.com/nirvana/api/v1/orguuid/{org_uuid}/reportvast/{play_uuid} ]]>
         </Impression>
         <Error>
           <![CDATA[ https://uat.hivestack.com/nirvana/api/v1/orguuid/{org_uuid}/expirevast/{play_uuid} ]]>
         </Error>
         <Creatives>
           <Creative id="...">
             <Linear>
               <TrackingEvents></TrackingEvents>
               <Duration>00:00:16</Duration>
               <MediaFiles>
                 <MediaFile width="0" height="0" type="audio/mpeg" delivery="progressive">
                   <![CDATA[ https://cdn-uat.hivestack.com/.../creative.mp3 ]]>
                 </MediaFile>
               </MediaFiles>
             </Linear>
           </Creative>
         </Creatives>
         <AdSystem>Hivestack</AdSystem>
         <Extensions>
           <Extension type="hivestack-attributes">
             <purchase_type>0</purchase_type>
           </Extension>
         </Extensions>
       </InLine>
     </Ad>
   </VAST>
   ```
4. **ดาวน์โหลด Creative:** Player ดาวน์โหลดสื่อจาก URL ในแท็ก `<MediaFiles>`
5. **เล่น Creative:** Player แสดงผลสื่อบนหน้าจอ
6. **ยืนยันการเล่น (Play Confirmation):** Player ต้องเรียก `<Impression>` URL จาก VAST Response เดียวกัน **ให้เร็วที่สุดและภายในไม่เกิน 30 นาที** หลังจากได้รับ VAST Response (**เกิน 30 นาที URL จะหมดอายุ**)

---

## 3. การทดสอบ Skip Function (Empty VAST)

เมื่อไม่มีโฆษณาพร้อมให้บริการสำหรับจอนั้น Ad Server จะส่ง **Empty VAST** กลับมาแทน:

```xml
<VAST version="2.0">
  <!-- Nothing scheduled -->
</VAST>
```

ใช้กรณีนี้ทดสอบว่า Player สามารถ **ข้าม Spot โฆษณา (Skip)** และเดินหน้าไปเล่นคอนเทนต์ถัดไปได้อย่างถูกต้องโดยไม่ค้างหรือ Error

---

## 4. Endpoint URLs (UAT vs Production)

ระบบมี 2 Environment คือ **UAT** (ใช้ช่วงทดสอบ) และ **Production** (ใช้เมื่อขึ้นระบบจริง) — ความแตกต่างมีเพียง Domain โดย Production จะตัด `-uat` และ `uat.` ออกจาก URL ของ UAT:

| Environment | Service | Endpoint URL |
|---|---|---|
| **UAT** | Ad requests | `https://edge-uat.hsdlv.com/ad/v1/orgs/{org_uuid}/units/external_id/{external_id}/vast/?apikey={api_key}` |
| **UAT** | Creatives | `https://edge-uat.hsdlv.com/ad/v1/orgs/{org_uuid}/units/external_id/{external_id}/creatives/?apikey={api_key}` |
| **Production** | Ad requests | `https://edge.hsdlv.com/ad/v1/orgs/{org_uuid}/units/external_id/{external_id}/vast/?apikey={api_key}` |
| **Production** | Creatives | `https://edge.hsdlv.com/ad/v1/orgs/{org_uuid}/units/external_id/{external_id}/creatives/?apikey={api_key}` |

> **Placeholders:** `{org_uuid}`, `{external_id}` (รหัสจอใน CMS/Target-R) และ `{api_key}` ให้แทนที่ด้วยค่าที่ Perion ออกให้สำหรับองค์กรและหน้าจอนั้น (ห้ามบันทึก `{api_key}` จริงลงในคลังความรู้)

---

## 5. Security Best Practice: Header Authentication

แม้ Endpoint จะรองรับการส่ง API Key ผ่าน Query String (`?apikey={api_key}`) แต่ Perion แนะนำอย่างยิ่งให้ส่งผ่าน HTTP Header **`hs-auth`** แทน เพื่อป้องกัน API Key รั่วไหลใน Server Logs หรือ Browser History:

```bash
curl --location --request GET \
  'https://edge-uat.hsdlv.com/ad/v1/orgs/{org_uuid}/units/external_id/{external_id}/vast' \
  --header 'hs-auth: apikey {api_key}'
```

---

## 6. Play Confirmation Responses

ผลตอบกลับเมื่อ Player เรียก `<Impression>` URL เพื่อยืนยันการเล่น:

### ยืนยันสำเร็จ (Successful confirmation)
```text
Play confirmed
```

### URL หมดอายุ (Expired confirmation URL — เกิน 30 นาทีหลังได้รับ VAST)
```json
{
  "error_code": "9c88b391-0708-44de-b9ec-a4b8a1cdc270",
  "error": "Unable to confirm playlog. Either it doesn't exist, or it has already been confirmed"
}
```

### เรียกซ้ำครั้งที่ 2 (Already-confirmed URL — Single-use URL)
URL ยืนยันการเล่นแต่ละตัวใช้ได้เพียงครั้งเดียว หากเรียกซ้ำจะได้:
```json
{
  "error_code": "3947be88-f881-41a3-b6ea-c504add21029",
  "error": "The play with uuid <play_uuid> has already been confirmed"
}
```

---

## 7. Other Responses & Error Scenarios

| Scenario | สาเหตุที่เกิด | Response |
|---|---|---|
| **Missing unit audience** | จอไม่ได้ส่ง Ad Request มายังระบบใน **14 วันล่าสุด** (จะหายเองหลังยิง Ad Request เข้าไป 1–2 ครั้ง) | `"error_code": "fb80ba0d-8081-475a-b7ae-d334dd0e390a"`<br>`"error": "missing unit audience"` |
| **No ad scheduled** | Ad Server ยังไม่ต้องการ Impression จากจอนี้ในขณะนั้น | `<VAST version="2.0"><!-- Nothing scheduled --></VAST>` |
| **Outside operating hours** | มี Ad Request เข้ามานอกเวลาทำการ (`operating_hours`) ที่ตั้งค่าไว้ใน Perion | `"error_code": "35d16943-7c0f-426b-8f58-369ca51fb055"`<br>`"error": "Unit is outside of operating hours"` |
| **Inactive screen** | จอยังไม่ได้ถูกตั้งสถานะเป็น Active ในระบบ Perion | `"error_code": "35d16943-7c0f-426b-8f58-369ca51fb055"`<br>`"error": "Unit is not active"` |

---

## 8. Domain Whitelisting

Player ต้องสามารถเข้าถึงเครือข่ายของโดเมนต่อไปนี้:

- **`*.hsdlv.com`**

> **หมายเหตุ:** หากหน้าจอมีการรันแคมเปญแบบ **DCO (Dynamic Creative Optimization)** หรือใช้งาน **Perion Header Bidder** อาจจำเป็นต้อง Whitelist โดเมนเพิ่มเติม — ให้ตรวจสอบกับผู้ติดต่อฝั่ง Perion
