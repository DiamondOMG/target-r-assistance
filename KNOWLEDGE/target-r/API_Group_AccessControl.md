---
type: reference
status: active
platform: target-r
created: 2026-11-27
updated: 2026-11-27
verified: 2026-11-27
source: official-docs-and-read-only-api-observation
tags:
  - target-r
  - api
  - group
  - access-control
  - screen-swap
related:
  - "[[00_TARGET_R_INDEX]]"
  - "[[TargetR_Group_AccessControl_Model]]"
  - "[[API_RESTful]]"
---

# TargetR Group & Access Control API

เอกสารสรุปการใช้งาน API สำหรับจัดการ **Group** และความสัมพันธ์ **Access Control** ระหว่าง Group กับ Screen ในระบบ Target-R (รองรับทั้งการอ่านสมาชิกของกลุ่มและการย้ายกลุ่มเมื่อเปลี่ยนเครื่อง)

---

## 1. ภาพรวมการทำงานของ Group ใน Target-R

- ใน Target-R **ไม่ได้เก็บ Group ID ไว้ใน `screen.data`** และ Object ของ Group เองก็ไม่ได้เก็บ Array รายชื่อสมาชิก
- ความสัมพันธ์ **Group $\leftrightarrow$ Screen** ถูกจัดเก็บไว้ที่เอนทิตีกลางชื่อ **`accesscontrol`** โดยชี้จาก `actorType: "group"` ไปยัง `objectType: "screen"` (ดูโครงสร้างความสัมพันธ์เพิ่มเติมใน [`TargetR_Group_AccessControl_Model.md`](TargetR_Group_AccessControl_Model.md))

---

## 2. Endpoints สำหรับอ่านข้อมูล (Verified Read-Only — 2026-11-27)

ทุก Endpoint ต้องยืนยันตัวตนผ่าน HTTP Basic Auth (`STACKS_USERNAME` / `STACKS_PASSWORD`) เช่นเดียวกับ [`API_RESTful.md`](API_RESTful.md)

| จุดประสงค์ | Method & Endpoint | โครงสร้างข้อมูลที่ตอบกลับ |
| :--- | :--- | :--- |
| ดึงรายชื่อ Group ทั้งหมด | `GET /rest-api/v1/group` | Array ของ Object ที่มี `id`, `type: "group"`, และ `data.label` |
| ดึงความสัมพันธ์ Access Control ทั้งหมด | `GET /rest-api/v1/accesscontrol` | Array ของความสัมพันธ์ `id`, `type`, `actorType`, `actorId`, `objectType`, `objectId`, `modifiedMillis`, และ optional `readOnly` |
| ดึงรายการจอที่อยู่ใน Group | `GET /rest-api/v1/screen?groupId=<GROUP_ID>` | Array ของ Screen Object ที่อยู่ภายใต้ `<GROUP_ID>` |
| ดึงรายการจอตามชื่อ Group | `GET /rest-api/v1/screen?groupName=<GROUP_NAME>` | Array ของ Screen Object ตามชื่อ Group |

### รูปแบบของ Object `accesscontrol` ที่ตรวจพบจริง
```json
{
  "id": "<GROUP_ID>-screen<MAC_ADDRESS>",
  "type": "accesscontrol",
  "actorType": "group",
  "actorId": "<GROUP_ID>",
  "objectType": "screen",
  "objectId": "<MAC_ADDRESS>",
  "modifiedMillis": 1700000000000
}
```

---

## 3. Endpoints สำหรับเพิ่ม / ลบ / ย้ายจอใน Group

> [!NOTE]
> - `POST /rest-api/v1/accesscontrol` ยืนยันการทดสอบจริงบนจอเทสต์แล้ว (2026-11-27): ตอบกลับ **HTTP 201** พร้อมสร้าง `id` รูปแบบ `<GROUP_ID>-screen<MAC_ADDRESS>` ให้อัตโนมัติ
> - `DELETE /rest-api/v1/accesscontrol/<ACTOR_ID>/<OBJECT_TYPE>/<OBJECT_ID>` ยืนยันการทดสอบจริงบนจอเทสต์แล้ว (2026-11-27): ตอบกลับ **HTTP 204** *(ห้ามส่งแค่ `<AC_ID>` ตัวเดียว เซิร์ฟเวอร์จะคืน `400 MalformedApiRequestException: Access control requires /actorId/objectType/objectId in path.`)*

### 3.1 เพิ่มจอเข้า Group (`POST` — Verified HTTP 201 on 2026-11-27)
- **Endpoint:** `POST /rest-api/v1/accesscontrol`
- **Headers:** `Content-Type: application/json`, HTTP Basic Auth
- **Request Body:**
  ```json
  {
    "type": "accesscontrol",
    "actorType": "group",
    "actorId": "<GROUP_ID>",
    "objectType": "screen",
    "objectId": "<NEW_MAC_ADDRESS>"
  }
  ```

### 3.2 นำจอออกจาก Group (`DELETE` — Verified HTTP 204 on 2026-11-27)
- **Endpoint:** `DELETE /rest-api/v1/accesscontrol/<GROUP_ID>/screen/<MAC_ADDRESS>`
- **ตัวอย่างรูปทั่วไป:** `DELETE /rest-api/v1/accesscontrol/<ACTOR_ID>/<OBJECT_TYPE>/<OBJECT_ID>` (คืนค่า **HTTP 204 No Content**)

---

## 4. แนวทางย้าย Group ตอนเปลี่ยนเครื่อง (Swap Screen SOP) และข้อควรระวัง

1. **Protected Base Groups — ห้ามลบเด็ดขาด:** ทุกหน้าจอในระบบ Target-R **ต้องมี 2 กรุ๊ปหลักนี้เสมอ**:
   - **`OMG Digital`**
   - **`OMG Digital - Init`**
   ห้ามถอด 2 กรุ๊ปนี้ออกจากเครื่องเดิมเด็ดขาด เพื่อไม่ให้เครื่องหายจากมุมมองผู้ดูแลระบบใน CMS
2. **ย้ายเฉพาะ Group งาน / การแสดงผล / Monitoring** (เช่น Group ฝั่ง `Production` หรือ `Monitor`) ที่ผูกกับจุดติดตั้งนั้น
3. **ลำดับการย้ายที่ปลอดภัย (Add-First, Remove-Later):**
   - ขั้นที่ 1: ดึงรายการ Group ของเครื่องเดิมมาก่อน และให้ผู้ใช้งานยืนยัน/ติ๊กเลือกเฉพาะ Group งานที่ต้องการย้าย
   - ขั้นที่ 2: ยิง `POST /rest-api/v1/accesscontrol` เพิ่ม **เครื่องใหม่** เข้า Group เป้าหมายให้สำเร็จก่อน
   - ขั้นที่ 3: ตรวจสอบผลว่าเครื่องใหม่เชื่อมเข้า Group ครบแล้ว จากนั้นค่อยยิง `DELETE /rest-api/v1/accesscontrol/<GROUP_ID>/screen/<OLD_MAC_ADDRESS>` นำ **เครื่องเดิม** ออกจาก Group งานนั้น

---

## 5. ตัวอย่างโค้ดอ่าน Group ของจอ (Node.js / Axios)

```javascript
export async function get_screen_groups(targetr_client, mac_address) {
  const clean_mac = String(mac_address || "").replace(/[^a-fA-F0-9]/g, "").toUpperCase();

  const [ac_res, group_res] = await Promise.all([
    targetr_client.get("/rest-api/v1/accesscontrol"),
    targetr_client.get("/rest-api/v1/group"),
  ]);

  const group_name_map = new Map(
    (group_res.data || []).map((g) => [g.id, g.data?.label || g.id])
  );

  return (ac_res.data || [])
    .filter(
      (item) =>
        item.actorType === "group" &&
        item.objectType === "screen" &&
        String(item.objectId || "").toUpperCase() === clean_mac
    )
    .map((item) => ({
      ac_id: item.id,
      group_id: item.actorId,
      group_name: group_name_map.get(item.actorId) || item.actorId,
      read_only: Boolean(item.readOnly),
    }));
}
```
