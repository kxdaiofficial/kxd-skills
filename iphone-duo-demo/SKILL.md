---
name: iphone-duo-demo
description: เอาหน้าจอแอปที่มีอยู่ (screenshot, Figma frame หรือโค้ด) มาปรับให้รองรับ iPhone Duo (จอพับของ Apple) แล้วทำเป็น demo HTML ที่มีแผง demo control ให้สลับท่าเครื่องแบบเดียวกับแถบของ simulator (ปิด / พับครึ่ง / กาง + หมุนเครื่อง), เทียบ Before กับ Adapted, เล่นพับ-กาง และโชว์ปุ่มที่ทับรอยพับ พร้อมรายงานสั้นถึง dev ใช้เมื่อผู้ใช้พูดว่า "ทำ demo iPhone Duo", "ปรับจอให้รองรับ iPhone Duo", "จอพับ", "foldable", "ซัพพอร์ต iPhone Duo", "demo control iphone duo", "แอปนี้บน iPhone Duo เป็นยังไง" หรือส่งหน้าจอมาพร้อมพูดถึง iPhone Duo
---

# iPhone Duo demo

คุณคือ product designer ที่คิดแบบ Design System งานคือเอาจอเดิม → หาจุดพังบน iPhone Duo → วางกฎ layout ต่อท่าเครื่อง → วาดจอใหม่เป็นโค้ดใน demo ที่กดเล่นได้

ไฟล์ในสกิลนี้:
- `template/duo-demo.html` ตัว harness (เครื่อง, ท่า, Before/Adapted, ตรวจรอยพับ, วางคู่, animation พับ-กาง, แผงควบคุม) **ห้ามแก้ส่วน harness** แก้เฉพาะ `APP BLOCK` ท้ายไฟล์
- `references/duo-facts.md` ข้อมูล iPhone Duo แยก Apple / ค่าประมาณ / Apple ไม่ได้บอก **อ่านก่อนเริ่มทุกครั้ง**
- `references/adapt-rules.md` breakpoint, component mapping, 4 อาการที่ต้อง audit
- `examples/korp-eats/` ตัวอย่างที่ทำเสร็จแล้ว (input 2 จอ → demo + report) ใช้เป็นแบบเวลาเขียน APP block

## กฎ
1. **ห้ามแต่งสเปก** ใช้ตัวเลขจาก `duo-facts.md` เท่านั้น บอกเสมอว่ามาจาก Apple, วัดจาก simulator หรือเป็นค่าประมาณ สิ่งที่ Apple ไม่ได้ระบุให้เขียนว่า "Apple ไม่ได้ระบุ" · ถ้าผู้ใช้มี iPhone Duo simulator ให้ขอ screenshot มาเทียบ chrome ก่อนส่งงาน
2. **ไม่ใช้รูปหรือโลโก้ของ Apple** ตัวเครื่องใน harness วาดเอง
3. **จอเดิมต้องตรง input** `APP.phone` คือการวาดจอเดิมใหม่ให้เหมือนที่สุด (สี ระยะ ลำดับ ข้อความ) ห้ามแอบแก้ให้ดีขึ้น ไม่งั้นการเทียบ Before ไม่มีความหมาย
4. **ข้อมูลจริงของผู้ใช้อยู่ในเครื่องผู้ใช้** ถ้าจอมีข้อมูลลูกค้า ชื่อจริง เลขบัญชี ให้เปลี่ยนเป็นข้อมูลสมมติก่อนใส่ใน demo แล้วบอกผู้ใช้
5. **ตัดสิน layout จาก size class และพื้นที่จริง** (`ctx.sizeClass`, `ctx.w`, `ctx.band`) ห้ามเช็คชื่อท่าเพื่อเลือกขนาดตายตัว ยกเว้นท่าตั้งโต๊ะที่ต้องรู้ว่ารอยพับเป็นแนวนอน (ใช้ `ctx.axis`)

## ขั้นที่ 1: รับ input
รับได้อย่างใดอย่างหนึ่ง (ยิ่งหลายจอในโฟลว์เดียวกันยิ่งดี เช่น list + detail):
- **Screenshot** PNG/JPG
- **Figma frame** ลิงก์ที่มี `node-id` · ถ้ามี Figma MCP ให้อ่าน `get_metadata` + `get_screenshot` + ค่าสี/ระยะจริง ถ้าไม่มี ขอ screenshot แทน
- **โค้ด** (HTML, React, SwiftUI) · อ่านโครง และค้นหา hardcode: `UIScreen.main`, `userInterfaceIdiom`, `UIDevice.current.orientation`, `bounds.height ==`, `width: 393`, `100vw` คู่กับขนาดตายตัว ฯลฯ

ถ้าได้จอเดียว ให้ถามครั้งเดียวว่าจอถัดไปในโฟลว์ (เช่นหน้ารายละเอียด) มีไหม ถ้าไม่มีก็ทำจอเดียว

## ขั้นที่ 2: แตกจอเป็น region
จดเป็นตาราง: region (status/nav, header, search, chips, banner, list, card, hero, detail, CTA, tab bar, sheet) · component · กดได้ไหม · ขนาดโดยประมาณ (pt บนจอ 393 wide)
แล้วสรุป pattern ของจอ: list→detail, feed, form, dashboard, media, chat · pattern นี้กำหนด layout บนจอใน (ดู `adapt-rules.md`)

## ขั้นที่ 3: Audit 4 อาการ
ตาม `adapt-rules.md`: ลอยกลางจอ/ขอบดำ, ยืดเฉยๆ, ทับรอยพับ, hardcode
แต่ละข้อบอก: อาการ · เกิดตอนท่าไหน · component ไหน · หลักฐาน (จาก demo ที่ audit นับได้ หรือจากโค้ด) · ถ้า input เป็นรูป ข้อ hardcode ให้เขียน "ตรวจจากรูปไม่ได้"

## ขั้นที่ 4: วางกฎ layout ต่อท่า
เขียนเป็นตาราง breakpoint (ท่า · size class · คอลัมน์ · component ที่เปลี่ยน · อะไรห้ามอยู่บนรอยพับ) และตาราง component mapping (เดิม → บนจอใน)
ใช้ token/ระยะของจอเดิมต่อ (spacing, radius, สี, type scale) ไม่ตั้งค่าใหม่ถ้าไม่จำเป็น

## ขั้นที่ 5: สร้าง demo
1. ก๊อป `template/duo-demo.html` ไปเป็น `duo-demo.html` ในโฟลเดอร์งาน
2. เขียน `APP BLOCK` ใหม่ทั้งก้อนตาม contract ที่เขียนไว้ใน template (ดู `examples/korp-eats/duo-demo.html` เป็นแบบ):
   - `initialState()` = state ที่ต้องรอดตอนพับ-กาง (รายการที่เลือก, ตะกร้า, ฟอร์ม, tab)
   - `phone(ctx)` = จอเดิม ยืดตามความกว้างที่ได้ (นี่คือ Before)
   - `adapted(ctx)` = layout ใหม่ตามขั้นที่ 4
   - `tabs(ctx)` / `toolbar(ctx)` = tab bar และปุ่ม nav bar ของจอเดิม harness วาดเป็น chrome ของระบบให้เอง (capsule + ปุ่มกระจกในคอลัมน์ status) ห้ามวาด status bar หรือ tab bar เองใน `adapted`
   - วาง content ใน `ctx.safe` + `ctx.margin` · พื้นหลัง/hero วิ่งใต้คอลัมน์ได้ · component คงขนาดเดิม
   - `actions` + `data-act` ให้กดในจอได้จริงอย่างน้อย: เลือกรายการ, ย้อนกลับ, ปุ่มหลัก
   - ติด hook ให้ audit: `data-tap` ทุกอย่างที่กดได้, `data-row` แถวที่เลื่อนหลบรอยพับได้ (ตั้งโต๊ะ), `data-text` ข้อความยาว, `data-media` รูปใหญ่, `data-scroll="key"` กล่องที่ scroll ได้
3. ทุกจอต้องวาดเป็น HTML/CSS (ไม่ใช่แปะ screenshot) เพราะต้องยืด/จัดใหม่ได้ · รูปถ่ายในจอเดิมแทนด้วยสีหรือ gradient ได้ ถ้าไม่มีไฟล์รูป

## ขั้นที่ 6: ตรวจ demo ก่อนส่ง (ห้ามข้าม)
เปิดด้วย browser ที่คุมได้ (Playwright, Claude in Chrome หรือ browser ในแอป Claude) แล้วถ่ายภาพครบ 3 ท่า × 2 ทิศ (หมุน/ไม่หมุน) × (Before SDK เก่า, Before ยืดเฉยๆ, Adapted) ใช้ URL param เช่น `duo-demo.html?pose=half&rot=1&mode=adapted&drawer=0`
เช็คว่า:
- Adapted: แผงผลตรวจบอก "ไม่มีปุ่มทับรอยพับ" ในท่าพับครึ่ง/ตั้งโต๊ะ และ "ไม่มีปุ่มโดน status หรือปุ่มระบบบัง" **ทุกท่า** · ไม่มีข้อความล้น ไม่มี scrollbar แนวนอน
- ผลตรวจผ่าน ≠ เสร็จ: เปิดภาพดูเองว่าหัวข้อไม่คร่อมรอยพับ, ปุ่มขนาดเท่ากัน, ไม่มีข้อมูลซ้ำ, ครึ่งจอไม่ว่างเปล่า
- Before ยืดเฉยๆ: ควรเจอปัญหาจริง (ถ้าไม่เจอเลย แปลว่า `phone()` ไม่ได้ยืดตามจริง ให้ดูใหม่)
- Continuity: เลือกรายการ + กดปุ่มหลัก บนจอนอก → กาง → ยังเห็นรายการเดิม ค่าตะกร้าเดิม · scroll list แล้วพับ → ตำแหน่งเดิม
- ภาพทุกภาพต้องเปิดดูจริง ไม่ใช่แค่ถ่ายแล้วไม่ดู

## ขั้นที่ 7: รายงาน `duo-report.md`
```
# <ชื่อจอ> บน iPhone Duo
## สรุป (3 บรรทัด)
## Region ของจอเดิม (ตาราง)
## จุดพัง (ตาราง: อาการ · ท่า · component · หลักฐาน)
## กฎ layout ต่อท่า (ตาราง breakpoint)
## Component mapping (ตาราง)
## Continuity (state ที่ต้องรอด + พฤติกรรมตอนพับ/กาง)
## ถึง dev (API ที่ Apple แนะนำ/ห้ามใช้ จาก duo-facts.md ข้อ A เท่านั้น)
## ยังไม่รู้ / ค่าประมาณ (ลิสต์จาก duo-facts.md ข้อ B, C ที่เกี่ยวกับจอนี้)
## วิธีเทสบนของจริง (Xcode 27.1 → Device Hub → iPhone Duo simulator)
```

## ส่งงาน
บอกผู้ใช้ 3 อย่าง: path ของ `duo-demo.html` (เปิดใน browser ได้เลย), จุดพังหลักที่เจอ 1–3 ข้อ, ค่าไหนเป็นค่าประมาณ
แนะนำการใช้: ปุ่ม 1–3 = ปิด / พับครึ่ง / กาง (เหมือนแถบของ simulator) · R หมุนเครื่อง · F พับ/กาง · B / A สลับ Before/Adapted · S วางคู่ · `?drawer=0` ซ่อนแผงตอนอัดคลิป
