# Skill: การใช้งานและเชื่อมต่อ API ของ Hivestack (Perion DOOH)

## เป้าหมาย

ใช้แนะนำผู้ใช้งานและเตรียมโครงสร้างคำสั่ง cURL / Postman / Scripts สำหรับเชื่อมต่อ ตรวจสอบ ดึงข้อมูล และจัดการ Inventory จอดิจิทัล (Screens / Units) บนแพลตฟอร์ม **Hivestack (Perion DOOH)** ขององค์กร **ActMedia TH**

---

## บริบทขององค์กรในระบบ Hivestack

- **Platform:** Perion / Hivestack Publisher (`https://apps.hivestack.com`)
- **Organization Name:** ActMedia TH
- **Organization UUID (URL param):** `5bf86b91b14cdd49899d4b0966c187bd`
- **Numeric Organization ID (`owner_id` / `ax-organization-id`):** `6430`
- **เครือข่ายจอหลัก:** บิ๊กซี (Big C - วงศ์สว่าง, บางพลี ฯลฯ) เช่น `Big C : CateSign`, `Big C : Digital TV 40"`
- **เอกสารอ้างอิงทางการ:** [docs.hivestack.com](https://docs.hivestack.com)

---

## โครงสร้างข้อมูลจอ (Key Identifiers)

ในหน้า **Inventory > Screens** แต่ละจอจะประกอบด้วยรหัสสำคัญ 4 ตัว:
1. **Screen ID (`external_id`):** รหัสระบุตัวจอจากภายนอก/ฮาร์ดแวร์ เช่น `06BC20251339`
2. **Unit ID (`unit_id`):** ตัวเลขอ้างอิงภายในระบบ Hivestack เช่น `23346217`
3. **ad request API UUID:** UUID ประจำจอสำหรับให้ Player/CMS ยิงขอโฆษณา (VAST Tag หรือ JSON Schedule)
4. **OpenRTB UUID:** UUID สำหรับประมูลโฆษณาแบบ Programmatic OpenRTB

---

## 1. การดึงรายการจอ (Listing / Viewing Units)

### แบบที่ 1: ผ่าน Web Session (เทสใน Postman ได้ทันที)
เนื่องจากตารางจอบนหน้าเว็บมีพารามิเตอร์ OData และฟิลเตอร์จำนวนมาก หน้าเว็บจึงใช้ `POST` เพื่อส่งเงื่อนไขเป็น JSON Body ป้องกันข้อจำกัดความยาวของ URL:

* **Method:** `POST`
* **URL:** `https://apps.hivestack.com/api/ui/org/units/postgetlist`
* **Headers:**
  ```text
  Content-Type: application/json
  Accept: application/json, text/plain, */*
  ax-organization-id: 6430
  Cookie: <Cookie_จาก_DevTools>
  ```
* **Body (Raw JSON):**
  ```json
  {
    "$top": [100],
    "$skip": [0],
    "$count": ["true"]
  }
  ```

### แบบที่ 2: ผ่าน Official API Key (`GET`)
* **Method:** `GET`
* **URL:** `https://apps.hivestack.com/api/v2/units?$top=100&$skip=0`
* **Headers:**
  ```text
  Accept: application/json
  hs-auth: apikey <access_key>:<secret_key>
  ```

---

## 2. การสร้างและเพิ่มจอใหม่ (Create / Insert Unit)

### แบบที่ 1: ผ่าน Web Session (Official UI API)
* **Method:** `POST`
* **URL:** `https://apps.hivestack.com/api/ui/org/units`
* **Headers:**
  ```text
  Content-Type: application/json
  Accept: application/json
  ax-organization-id: 6430
  Cookie: token=<JWT_TOKEN>
  ```

### แบบที่ 2: ผ่าน Official API Key (`hs-auth`)
* **Method:** `POST`
* **URL:** `https://apps.hivestack.com/api/v2/units`
* **Headers:**
  ```text
  Content-Type: application/json
  Accept: application/json
  hs-auth: apikey <access_key>:<secret_key>
  ```

### ตัวอย่าง Payload (JSON Body)
```json
{
  "name": "Tops : Digital TV 55\" สาขาใหม่ (01)",
  "description": "Tops : Digital TV 55\" สาขาใหม่ (01) 5599",
  "external_id": "020069985599",
  "owner_id": 6430,
  "network_id": 612906,
  "site_id": 11487000,
  "mediatype_id": 119,
  "screen_width": 1920,
  "screen_height": 1080,
  "orientation": "landscape",
  "loop_length": 1200,
  "spot_length": 15,
  "floor_cpm": 217.0,
  "latitude": 13.647509,
  "longitude": 100.678538,
  "timezone": "Asia/Bangkok",
  "active": true
}
```

---

## 3. พจนานุกรมฟิลด์ข้อมูลจอ (Data Fields Dictionary)

โครงสร้างฟิลด์ของ Object จอ (Unit) ที่ได้จากระบบ Hivestack:

| หมวดหมู่ | ชื่อฟิลด์ | ชนิดข้อมูล | คำอธิบายและความหมาย |
|---|---|---|---|
| **รหัสอ้างอิง** | `unit_id` | Integer | ID ภายในของ Hivestack (Primary Key) |
| | `external_id` | String | รหัสจอระบบภายนอก เช่น Target-R Screen ID (`0200...`, `06BC...`) |
| | `uuid` | UUID | UUID ประจำจอสำหรับ Ad Request / VAST Tag API |
| | `openrtb_uuid` | UUID | UUID สำหรับประมูลโฆษณาผ่าน OpenRTB Exchange |
| | `owner_id` | Integer | รหัสองค์กรเจ้าของจอ (`6430` = ActMedia TH) |
| | `site_id` | Integer | รหัสสาขา/ห้างที่จอสังกัดอยู่ |
| | `network_id` | Integer | รหัส Network เครือข่ายจอ (`612906` = Tops, `27` = Big C) |
| **สเปกฮาร์ดแวร์** | `name` | String | ชื่อจอที่แสดงในระบบ (เช่น `Tops : Digital TV 55" Mega Bangna2`) |
| | `description` | String | รายละเอียดย่อย จุดติดตั้ง และรหัสระบุตำแหน่ง |
| | `screen_width` | Integer | ความกว้างหน้าจอ (พิกเซล เช่น `1920`) |
| | `screen_height` | Integer | ความสูงหน้าจอ (พิกเซล เช่น `1080`) |
| | `orientation` | String | ทิศทางจอ (`landscape` แนวนอน หรือ `portrait` แนวตั้ง) |
| **พิกัดและพื้นที่** | `latitude` / `longitude` | Float | พิกัดละติจูดและลองจิจูดของสาขา/จอ |
| | `point` | Object | พิกัด GeoJSON (`type: "Point"`, `coordinates: [lon, lat]`) |
| | `geohash` / `hex9` | String | พิกัด Geohash และรหัส Uber H3 Hexagon Grid (Level 9) |
| | `geofence_id` | Integer | ID ขอบเขตพื้นที่จำลองเสมือน (Geofence) สำหรับตรวจจับ Audience |
| | `location` | Object | ข้อมูลพื้นที่การปกครอง (`hierarchy`, `name`, `code: THA-xxx`) |
| **การเล่นและธุรกิจ** | `loop_length` | Integer | ความยาวรอบ Loop ทั้งหมด (วินาที เช่น `1200` = 20 นาที) |
| | `spot_length` | Integer | ความยาวโฆษณาต่อ Slot (วินาที เช่น `15`) |
| | `min_spot_length` / `max_spot_length` | Integer | ความยาว Spot ต่ำสุด-สูงสุดที่รับได้ |
| | `floor_cpm` | Float | ราคาประมูลขั้นต่ำต่อ 1,000 Impressions (เช่น `217.0`, `314.0`) |
| | `weekly_impressions` | Integer | ยอดประเมินจำนวนการมองเห็นต่อสัปดาห์ |
| | `operating_hours` | String | สตริงบิตแมป 168 ตัวอักษร (24 ชม. x 7 วัน) กำหนดเวลาเปิด/ปิดจอ |
| | `timezone` | String | เขตเวลา (`Asia/Bangkok`) |
| **ประเภทสื่อ** | `mediatype_id` | Integer | ID ประเภทสื่อ (`119` = Grocery, `127` = Supermarket) |
| | `media_type` | Object | โครงสร้างแจกแจงประเภทย่อย (`retail.grocery`) |
| | `allow_video` / `allow_image` / `allow_html` | Boolean | รองรับสื่อประเภท Video, Image หรือ HTML Creative |
| | `allow_audio` | Boolean | รองรับการเปิดเสียงหรือไม่ (`true` / `false`) |
| **สถานะการขาย** | `active` | Boolean | สถานะจอเปิดใช้งาน (`true`) หรือปิด (`false`) |
| | `available_for_open_exchange` | Boolean | เปิดรับโฆษณาจาก Open RTB Exchange หรือไม่ |
| | `available_for_deals` | Boolean | รองรับ Private Marketplace (PMP) Deals หรือไม่ |
| | `available_for_adserver` | Boolean | รองรับการยิงโฆษณาผ่าน Hivestack Ad Server หรือไม่ |
| | `archived` | Boolean | จอนี้ถูกเก็บเข้ากรุ/ยกเลิกถาวรแล้วหรือไม่ |

---

## 4. สรุปกลไก Authentication และข้อจำกัดทางเทคนิค

### 1. Web Session JWT (`token` & `refresh_token`)
- **อายุ Token:** 30 นาที (1,800 วินาที) โดยคำนวณจาก `exp - iat` ใน JWT Payload
- **การต่ออายุ:** เบราว์เซอร์จะส่ง `refresh_token` ไปที่ `POST https://apps.hivestack.com/api/ui/org/refreshtoken/` อัตโนมัติเบื้องหลัง
- **การ Sign เอง:** **ทำไม่ได้** เนื่องจากใช้การเข้ารหัสแบบ **`RS256` (Asymmetric)** ฝั่ง Auth0 เก็บ Private Key ไว้สร้างลายเซ็น หากเราแก้ไข Payload แล้วเซ็นเอง เซิร์ฟเวอร์จะเช็ก Public Key ไม่ตรงและปฏิเสธทันที (`401 Unauthorized`)

### 2. ข้อเปรียบเทียบการใช้งานระบบ
| วิธีเชื่อมต่อ | เหมาะสำหรับ | ข้อดี | ข้อควรระวัง |
|---|---|---|---|
| **API Key (`hs-auth`)** | ระบบจริง (Production / Automation) | ถาวร ไม่หลุด รัน 24/7 ได้ | ต้องขอ Key จาก Support / Admin |
| **Session Cookie** | ทดสอบ / POC ชั่วคราวบน Postman | ก๊อปปี้มาเทสได้ทันที | หลุดทุก 30 นาที, Internal API อาจเปลี่ยนโครงสร้าง, เสี่ยงติด CAPTCHA |

---

## 5. เอกสารเชื่อมต่อ Ad Server และการทดสอบ (Perion Knowledge Base)

หากต้องการรายละเอียดฝั่ง **Screen Player / Ad Serving Integration** และขั้นตอนการทดสอบก่อนเปิดใช้งานจริง ให้เปิดอ่านเอกสารเพิ่มเติมในคลังความรู้:
- ดัชนีหมวด Perion: [`KNOWLEDGE/perion/00_PERION_INDEX.md`](../KNOWLEDGE/perion/00_PERION_INDEX.md)
- คู่มือ Perion Ad Server Integration API (VAST 2.0, Creatives, Play Confirmation, `hs-auth`, Error Codes, Domain Whitelisting): [`KNOWLEDGE/perion/Perion_Ad_Server_Integration_API.md`](../KNOWLEDGE/perion/Perion_Ad_Server_Integration_API.md)
- ขั้นตอนทดสอบ UAT Sandbox และ Production Test (3 วัน, Proof-of-Play ≤ 1%): [`KNOWLEDGE/perion/Perion_Integration_Testing_Protocol.md`](../KNOWLEDGE/perion/Perion_Integration_Testing_Protocol.md)
