# iPhone Duo: ข้อมูลที่สกิลใช้ (เช็คล่าสุด 29 พ.ย. 2026)

แยก 3 ระดับ ห้ามเอาข้อ B หรือ C ไปพูดว่าเป็นของ Apple

## A. Apple บอกเอง
| เรื่อง | ข้อมูล | ที่มา |
|---|---|---|
| ท่าเครื่อง | closed, open, rotated, folded ("open like a book", "folded into a tent", "propped open") | [Prepare](https://developer.apple.com/iphone-duo/prepare/), [Tech Talk 111461](https://developer.apple.com/videos/play/tech-talks/111461/) |
| Size class จอนอก | portrait: width **compact**, height **regular** · landscape: compact ทั้งคู่ | Tech Talk 111461 |
| Size class จอใน | width **regular**, height **regular** · "Don't treat regular width as iPad" | Tech Talk 111461, Prepare |
| แอป iOS 26 SDK ลงมา | กางเครื่อง: แอปอยู่กลางจอ มีที่ว่างรอบๆ · ปิดเครื่อง: เนื้อหาอยู่ซ้ายของ status bar กับกล้อง | Prepare |
| แอป iOS 27 SDK | ยืดเต็มเกือบทั้งจอใน แต่ยังหลบ status bar ด้านขวา | Prepare |
| แอป iOS 27.1 SDK | ใช้เต็มจอ toolbar กับ tab bar เรียง**แนวตั้งใต้ status bar** | Prepare, Tech Talk |
| Navigation | ปิดเครื่อง = column ยุบเป็น stack · กาง = column โชว์ทั้งแบบวางเรียงและแบบซ้อน · sheet บนจอในอยู่กลางจอ | Tech Talk |
| Tab bar → sidebar | opt-in: SwiftUI `.defaultTabBarPlacement(.sidebar)` · UIKit `sidebar.preferredPlacement = .sidebar` | Prepare |
| Multi-column | `NavigationSplitView` / `UISplitViewController` "fully adaptive" | Prepare |
| ห้ามใช้ | `UIScreen.main`, เช็ค `userInterfaceIdiom`, เช็ค orientation, เช็คขนาดจอตายตัว (เช่น `bounds.height == 844`) | Prepare |
| ใช้แทน | `view.bounds`/`window.bounds`, `GeometryReader`/`onGeometryChange`, size class, `safeAreaInsets` แยกทีละด้าน | Prepare |
| Safe area | "often asymmetric, especially on iPhone Duo" | Tech Talk |
| พื้นที่จอง (รอยพับ ฯลฯ) | iOS 27.1: `ReservedRegion` (SwiftUI), `UIViewReservedRegion` (UIKit) | Prepare |
| รูปเต็มจอ | ระวัง `.scaleAspectFill` ตัดเนื้อหาสำคัญ ให้เลือก fill/fit ตาม size class หรือ aspect ratio | Prepare |
| พับ/กางกลางคัน | "a fold can resize your app in the middle of a session" อ่านขนาดใหม่ใน `viewDidLayoutSubviews` / `viewWillTransition` | Prepare |
| เทส | Xcode 27.1 → iPhone Duo simulator ใน Device Hub (ปุ่ม open / close / rotate / fold) | Prepare |
| กฎ SDK | ตั้งแต่ เม.ย. 2027 อัปขึ้น App Store Connect ต้อง build ด้วย iOS 27 SDK | [Apple News 9 ก.ย. 2026](https://developer.apple.com/news/?id=k1mtkt1k) |

## B. ค่าประมาณจาก simulator (แหล่งนอก Apple) ใช้ในเดโมแต่ต้องเขียนกำกับ
| ค่า | ตัวเลข | ที่มา |
|---|---|---|
| จอนอก | 466 × 678 pt @3x | [foldhunt](https://foldhunt.com/guides/iphone-duo-screen-sizes/), [heynavid](https://heynavid.com/duo/developers/) |
| จอใน | 669 × 951 pt portrait (951 × 669 ตอนถือแบบหนังสือ) @3x | foldhunt, heynavid |
| โซนรอยพับ | ~40 pt ("40-point region") | foldhunt |
| Safe area จอนอก (ปิดเครื่อง) | ขวา 84 pt ล่าง 34 pt | foldhunt (อ้าง probe ของนักพัฒนา) |
| หน้าต่างแอป iOS 27.0 SDK บนจอนอก | 386 pt + แถบดำ | foldhunt (probe) |

## C. Apple ไม่ได้บอก (ห้ามเดา ให้เขียนว่า "Apple ไม่ได้ระบุ")
- ขนาดโซนรอยพับอย่างเป็นทางการ
- max readable width (สกิลใช้ ~620 pt เป็นแนวทางของ KXD เอง)
- Apple จะเก็บ scroll position / state ให้เองไหม
- ชื่อ API ตรวจมุมพับ (บางเว็บอ้าง `.onHingeChange`, `UIHingeInteraction` ยังไม่เห็นในหน้า Apple)

## เคสพังจริงที่มีรายงาน (ใช้ยกตัวอย่างได้ ระบุแหล่งและวันที่)
- Uber ลอยกลางจอตอนกาง, WhatsApp มีแถบดำบนจอนอก (EFTM, 21 ต.ค. 2026)
- Spotify, Google Maps, Google Calendar, Discord, X มีแถบดำหรือ layout หด (TheStreet, 24 ต.ค. 2026 อ้าง MKBHD)
- รายชื่อแอปที่ยังไม่ optimize: Duolingo, PayPal, Starbucks, YouTube Music, DoorDash, Teams, Google Docs (MacRumors, 6 พ.ย. 2026)
- เคสเหล่านี้อาจแก้ไปแล้ว
