# Skill: ถามข้อมูล Target-R และ DS Loader

## เป้าหมาย

ช่วยตอบคำถามเกี่ยวกับ Target-R ซึ่งเป็น Digital Signage Platform และข้อมูลที่เกี่ยวข้องกับ DS Loader บนอุปกรณ์ Android โดยใช้เอกสารอ้างอิงและ MCP tools ที่ได้รับอนุญาตเท่านั้น

## ใช้เมื่อ

- ผู้ใช้ถามข้อมูล Screen, สาขา, อุปกรณ์ หรือสถานะการติดต่อที่มีอยู่ในข้อมูล Target-R
- ผู้ใช้ถาม Sequence หรือ Library item ที่มีในฐานข้อมูลที่เชื่อมต่อ
- ผู้ใช้ถามความหมายหรือข้อจำกัดของ Target-R/DS Loader ตามเอกสารที่ลงทะเบียนไว้

## ขั้นตอน

1. แยกก่อนว่าคำถามต้องการ **ความรู้จากเอกสาร**, **ข้อมูลสด/ข้อมูลที่ sync ไว้**, หรือทั้งสองอย่าง
2. คำถามเชิงความหมาย สเปกฮาร์ดแวร์ Data Model หรือวิธีทำงาน ให้เปิดอ่านเอกสารที่ลงทะเบียนไว้ใน `KNOWLEDGE/index.md` (เช่น `KNOWLEDGE/target-r/`, `KNOWLEDGE/android-box/`, `KNOWLEDGE/hikvision/`) หากไม่มีเอกสารหรือ tool สำหรับเรื่องนั้น ให้แจ้งข้อจำกัด ห้ามเดา
3. คำถามทั่วไปเกี่ยวกับข้อมูล Screen, Sequence หรือ Library item ให้ใช้ MCP tool `targetr_query` ตาม contract ใน `MCP_SERVER/TOOLS/targetr_query.md`
3. ใช้ `targetr_function` ตาม `MCP_SERVER/TOOLS/targetr_function.md` เมื่อต้องประมวลผล nested/raw JSON ใน Neon ที่ `targetr_query` ไม่รองรับและต้องการไฟล์ CSV; tool ประมวลผล raw ภายใน MCP แล้วคืน path ของไฟล์ ไม่ส่ง dataset ทั้งก้อนใน tool response. ระบุ filter/fields เท่าที่ต้องการ; ถ้าผู้ใช้ต้องการ raw ครบ ให้ละ fields เพื่อ export ทุก column
5. ใช้ `freshness="cached"` โดยปริยาย; เมื่อผู้ใช้ถามข้อมูลล่าสุด, เวลาที่เปลี่ยนแปลงได้ หรือระบุให้ refresh ให้ใช้ `freshness="refresh"` เพื่อ sync entity นั้นกับ Target-R ก่อนอ่าน (การ refresh ทำให้เกิด sync/upsert ลง Neon)
6. เลือก operation ที่คืนข้อมูลน้อยที่สุด: `count` หรือ `group_count` ก่อน `select`; เลือกเฉพาะ fields ที่จำเป็น และจำกัดจำนวนผลลัพธ์
7. ตอบจากผลลัพธ์ tool พร้อมระบุแหล่งและเวลาที่ดึงข้อมูลเมื่อมีให้ หากไม่มีข้อมูลหรือข้อมูลเก่า ให้บอกตรง ๆ
8. หากผู้ใช้ถามว่า Screen ใด offline ให้ใช้กฎเฉพาะ Jarvis ในหัวข้อ “เกณฑ์ offline” และ refresh ข้อมูลก่อนคำนวณ
9. หากคำถามถามว่าอุปกรณ์เล่นสื่อจริงหรือไม่ ห้ามสรุปจาก Sequence หรือเวลา Player ติดต่อเพียงอย่างเดียว ต้องมี Display report ที่ตรงช่วงเวลา
10. สำหรับชื่อสาขาภาษาไทย/ชื่อเรียกเล่น/คำย่อ ให้ใช้ตาราง Alias Mapping จาก Google Sheet `Jarvis_TargetR_Master` เพื่อหา `storeLocation` หรือ `storeCode` ที่ถูกต้องก่อน query; ห้ามอ้างอิงจำนวนจอหรือสถานะจาก Google Sheet เพราะไม่ใช่ข้อมูลเรียลไทม์ ต้อง query ข้อมูลสดผ่าน `targetr_query` เสมอ

## การตีความที่ยืนยันจากเอกสาร

- Screen, Sequence และ Library item มี ID คนละชนิด ห้ามใช้แทนกัน
- `storeCode` เป็น string; รักษาศูนย์นำหน้า
- `STC`, `storeCode` และ `storeLocation` เป็นคนละ field; ห้ามถือว่า map กันได้ทุกกรณี
- `Screen.data.sequenceId` ระบุ Sequence ที่กำหนดให้ Screen ไม่ใช่หลักฐานการเล่นจริง
- `lastPlayerCommsMillis` คือเวลาที่ Player ติดต่อระบบล่าสุด ไม่ใช่สถานะ online/offline โดยตรง และไม่ยืนยันว่าจอแสดงภาพ
- DS Loader เป็นชั้นที่ดูแลการเปิด Player บนอุปกรณ์ ไม่ใช่ชื่อ REST API ทั้งหมด
- `customStatus` ถ้ามีในแหล่งข้อมูล หมายถึงสถานะการจัดการอุปกรณ์ ไม่ใช่ online/offline
- `id`/Screen ID เป็นตัวระบุอุปกรณ์อ่อนไหว; แสดงเฉพาะเมื่อคำถามจำเป็นต้องระบุรายอุปกรณ์

## เกณฑ์ offline สำหรับ Jarvis

เมื่อผู้ใช้ถามว่า “จอไหน offline/ออฟไลน์” ให้จัดประเภทจาก `lastPlayerCommsMillis` ดังนี้:

- **offline:** เวลาปัจจุบันอ้างอิงจาก `as_of` ของ tool ลบเวลาติดต่อ Player ล่าสุดแล้ว **มากกว่า 1 ชั่วโมง** (`now_ms - lastPlayerCommsMillis > 3,600,000`)
- **ไม่จัดเป็น offline:** เวลาต่างกันไม่เกิน 1 ชั่วโมง
- **unknown:** field เป็น `null`, ว่าง, ศูนย์, ไม่ใช่ epoch milliseconds ที่ถูกต้อง หรืออยู่ในอนาคต
- ผลนี้หมายถึง “ไม่พบการติดต่อ Player เกิน 1 ชั่วโมง” ตามเกณฑ์ของ Jarvis ไม่ได้พิสูจน์ว่า Android box ปิด, DS Loader หยุดทำงาน หรือจอดับ

วิธี query:

1. เรียก `targetr_query(entity="screen", operation="count", freshness="refresh")` เพื่อ refresh และอ่าน `as_of`
2. คำนวณ `cutoff_ms = epoch_milliseconds(as_of) - 3,600,000`
3. เรียก `select` ด้วย filters `lastPlayerCommsMillis gt 0` และ `lastPlayerCommsMillis lt cutoff_ms`, โดยใช้ `freshness="cached"` เพื่อใช้ snapshot เดียวกับขั้นแรก
4. เลือก fields เท่าที่จำเป็น เช่น `label`, `storeCode`, `storeLocation`, `lastPlayerCommsMillis`; ใช้ `screenId` เฉพาะเมื่อจำเป็นต้องแยกอุปกรณ์ และ page ด้วย `limit`/`offset` จนครบ `total`
5. แจ้งจำนวน, threshold 1 ชั่วโมง, `as_of` และห้ามเรียกผลนี้ว่า proof of playback หรือจอดับ

## การตรวจสอบจอติดใบ้ / จอดำแต่ขึ้นออนไลน์ (`Player comms problem`)

* **อาการ:** หน้าเว็บ Target-R แสดงปุ่ม `On` สีเขียว (ออนไลน์) แต่ขึ้นไอคอนแจ้งเตือน **`Player comms problem`** และจอจริงเป็นจอดำ ไม่เล่นสื่อ; เมื่อรีสตาร์ทแอป Target-R หรือรีบูตเครื่องแล้วกลับมาเล่นปกติ
* **สาเหตุเชิงเทคนิค:**
  - แอป Target-R (`net.targetr.stacks.central`) มี 2 ส่วนทำงานแยกกัน: **DS Loader** (รายงาน `lastLoaderCommsMillis` ทุก 30 วินาที → ใช้โชว์ `On` สีเขียว) และ **Player** (`android-player-2023-06-02.apk` รายงาน `lastPlayerCommsMillis` ทุก 60 วินาที)
  - เมื่อเกิด MediaCodec / WebView deadlock หรือ Java Heap เต็ม (`memFree` เหลือต่ำ) ในโปรเซสเดิม ทำให้ตัว Player ค้างและหยุดส่ง heartbeat (`lastPlayerCommsMillis` หยุดนิ่ง) แต่ตัว DS Loader เบื้องหลังยังส่งสัญญาณปกติ
  - แม้ DS Loader จะพยายามสั่ง start Player ซ้ำ (`recentStartCount` สูงขึ้น) แต่เพราะรันในโปรเซส Android เดิมที่ค้างอยู่จึงไม่หลุด จนกว่าจะ Force Stop / รีสตาร์ทแอป หรือรีบูตเครื่อง
* **วิธีแก้ไข:**
  1. รีสตาร์ทแอป `net.targetr.stacks.central` (Force Stop แล้วเปิดใหม่) หรือรีบูตกล่อง Android Box ผ่าน AnyDesk / ADB (`adb shell am force-stop net.targetr.stacks.central` หรือ `adb reboot`)
  2. ตรวจสอบจอที่มี `memFree` ต่ำมากหรือใช้ `android-player-2023-06-02.apk` ที่มีอาการซ้ำบ่อย
* **วิธีลิตจอติดใบ้ทั้งหมดเมื่อผู้ใช้ถาม:**
  - เรียกใช้ MCP tool **`targetr_stuck_screens`** (ค่าเริ่มต้น `min_stuck_minutes=60`, `freshness="refresh"`) เพื่อดึงรายชื่อจอที่ Loader ยังออนไลน์แต่ Player เงียบหาย พร้อมระยะเวลาที่ค้าง, `recentStartCount`, `memFreeMB`, หมายเลข `ACT_AnyDesk` และส่งออก CSV ไว้ที่ `SANDBOX/stuck_screens_report.csv`

## รูปแบบการตอบเมื่อผู้ใช้ขอเฉพาะ MAC Address / Screen ID

- หากผู้ใช้ระบุว่าต้องการแค่ `macaddress`, `เลข mac`, หรือ `screenId` เพื่อนำไปก๊อปปี้วางใน CMS:
  - ให้แสดงผลใน **code block** ที่มี **เฉพาะเลข MAC Address / Screen ID ล้วน ๆ บรรทัดละ 1 ตัว** เท่านั้น
  - **ห้าม** ใส่ตาราง, **ห้าม** ใส่เลขลำดับ (`1.`, `2.`), **ห้าม** ใส่ขีด `-` หรือชื่อสาขาปนใน code block เพื่อให้ผู้ใช้กด Copy ครั้งเดียวไปวางใช้งานได้ทันที

## กฎการจัดการ Group ของหน้าจอ (Protected Base Groups)

- ทุกหน้าจอ (Screen) ในระบบ Target-R **ต้องคง 2 กรุ๊ปหลักนี้ไว้เสมอ ห้ามลบออกเด็ดขาด**:
  1. `OMG Digital`
  2. `OMG Digital - Init`
- เมื่อต้องล้างกรุ๊ปหรือย้ายกรุ๊ปตอนเปลี่ยนเครื่อง (Swap / Decommission) ให้ลบหรือย้ายเฉพาะกรุ๊ปงานอื่นๆ (เช่น `Production` หรือ `Monitor`) และต้องคง 2 กรุ๊ปหลักนี้ไว้ครบทุกครั้ง
- ดูรายละเอียด Endpoint และ SOP การย้ายกรุ๊ปได้ที่ [`KNOWLEDGE/target-r/API_Group_AccessControl.md`](../KNOWLEDGE/target-r/API_Group_AccessControl.md)

## ข้อห้าม

- ห้ามเรียก API โดยตรงจาก Model/Agent และห้ามสร้าง URL หรือ method เอง
- ห้ามส่ง credentials หรือ raw JSON object ทั้งก้อนให้ Model; `targetr_function` ใช้ raw ได้เฉพาะประมวลผลภายใน MCP และคืนผลที่จำกัดแล้วเท่านั้น
- ห้ามเปิดเผย MAC/Screen ID, พิกัด, resource URL หรือข้อมูลลูกค้า หากไม่จำเป็นและไม่ได้รับอนุญาต
- ห้ามอนุมาน proof of play หรือความหมายของ field ที่เอกสารยังไม่ยืนยัน; กฎ offline 1 ชั่วโมงด้านล่างเป็นเกณฑ์ปฏิบัติการที่ Jarvis ใช้ตามที่เจ้าของระบบกำหนด ไม่ใช่สถานะที่ Target-R รับรอง
- ห้ามสั่งแก้ข้อมูล, remote trigger หรือเปลี่ยนค่าบนอุปกรณ์; `freshness="refresh"` อนุญาตเฉพาะ sync/upsert ข้อมูลจาก Target-R เข้า Neon ตาม workflow ที่มีอยู่แล้ว

## แหล่งอ้างอิง

- Target-R API/schema ที่เชื่อมผ่าน MCP tool ตาม `MCP_SERVER/TOOLS/targetr_query.md`
- เอกสารอ้างอิง Target-R ใน `lab-for-ai/DOCUMENTS/TARGET_R/` (เมื่อถูกนำเข้าหรือลงทะเบียนเป็นแหล่งเอกสารของ runtime แล้ว)
- รายละเอียด API Neon ของ Target-R ใน `target-r-neon/API.md`
