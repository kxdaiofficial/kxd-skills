# Skill: ทำ demo จอแอปบน iPhone Duo (iphone-duo-demo)

**ใช้กับ:** Claude Code (ต่อ Figma MCP ด้วยก็ได้ ถ้าจะส่งเป็นลิงก์ Figma)
**ให้อะไร:** ส่งหน้าจอแอปเดิมไป (screenshot, Figma frame หรือโค้ด) ได้กลับมา 2 ไฟล์
- `duo-demo.html` เปิดใน browser ได้เลย มีแผง **demo control** ให้สลับท่าเครื่องแบบเดียวกับแถบของ simulator (ปิด / พับครึ่ง / กาง + หมุนเครื่อง), เทียบ **Before** (SDK เก่าลอยกลางจอ หรือยืดเฉยๆ) กับ **Adapted**, เล่นพับ-กาง, วางคู่ก่อน-หลัง และโชว์ว่าปุ่มไหนทับรอยพับ
- `duo-report.md` จุดพังที่เจอ, กฎ layout ต่อท่า, component mapping, โน้ตถึง dev

**ไม่ได้อะไร:** ไม่แก้ไฟล์ Figma หรือโค้ดแอปจริงให้ · ขนาดจอและตำแหน่ง status วัดจาก iPhone Duo simulator (Apple ยังไม่ประกาศเป็นตัวเลข) โซนรอยพับตอนพับครึ่งยังเป็นค่าประมาณ

ดูตัวอย่างที่ทำเสร็จแล้วใน [`examples/korp-eats/`](examples/korp-eats/) (แอปสมมติ)

## วิธีติดตั้ง
1. ดาวน์โหลดโฟลเดอร์ `iphone-duo-demo` ทั้งโฟลเดอร์ (ต้องมี `SKILL.md`, `template/`, `references/`)
2. วางไว้ที่ `~/.claude/skills/iphone-duo-demo/` (Windows: `%USERPROFILE%\.claude\skills\iphone-duo-demo\`)
3. เปิด Claude Code ใหม่

## วิธีใช้
1. ลากรูปหน้าจอเข้าช่องพิมพ์ (ส่งหลายจอในโฟลว์เดียวกันได้ เช่น หน้ารายการ + หน้ารายละเอียด) หรือวางลิงก์ Figma / ชี้ไฟล์โค้ด
2. พิมพ์ "ทำ demo iPhone Duo ให้จอนี้"
3. เปิด `duo-demo.html` ใน browser
   - ปุ่ม 1–3 = ปิด / พับครึ่ง / กาง (เหมือนแถบของ simulator) · R หมุนเครื่อง · F พับ/กาง · B / A สลับ Before/Adapted · S วางคู่
   - ซ่อนแผงตอนอัดคลิป: ต่อท้ายลิงก์ด้วย `?drawer=0` (เช่น `duo-demo.html?pose=open&rot=1&sbs=1&drawer=0`)

## ข้อมูลที่ใช้
แยกชัดใน [`references/duo-facts.md`](references/duo-facts.md): อะไร Apple บอกเอง, อะไรเป็นค่าประมาณ, อะไร Apple ยังไม่บอก
