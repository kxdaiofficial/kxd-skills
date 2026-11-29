# iPhone Duo: ข้อมูลที่สกิลใช้ (เช็คล่าสุด 29 พ.ย. 2026)

แยก 3 ระดับ: A = Apple บอกเอง · B = วัดจาก simulator · C = Apple ไม่ได้บอก · ห้ามเอาข้อ B หรือ C ไปพูดว่า Apple ประกาศ

## A. Apple บอกเอง
| เรื่อง | ข้อมูล | ที่มา |
|---|---|---|
| ท่าเครื่อง | closed, open, rotated, folded ("open like a book", "folded into a tent", "propped open") | [Prepare](https://developer.apple.com/iphone-duo/prepare/), [Tech Talk 111461](https://developer.apple.com/videos/play/tech-talks/111461/) |
| Size class จอนอก | portrait: width **compact**, height **regular** · landscape: compact ทั้งคู่ | Tech Talk 111461 |
| Size class จอใน | width **regular**, height **regular** · "Don't treat regular width as iPad" | Tech Talk 111461, Prepare |
| แอป iOS 26 SDK ลงมา | กางเครื่อง: แอปอยู่กลางจอ มีที่ว่างรอบๆ · ปิดเครื่อง: เนื้อหาอยู่ซ้ายของ status bar กับกล้อง | Prepare |
| แอป iOS 27 SDK | ยืดเต็มเกือบทั้งจอใน แต่ยังหลบ status bar ด้านขวา | Prepare |
| แอป iOS 27.1 SDK | ใช้เต็มจอ toolbar กับ tab bar เรียง**แนวตั้งใต้ status bar** (ปุ่มของระบบย้ายให้เอง ปุ่มที่วาดเองไม่ย้าย) | Prepare, Tech Talk |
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

## B. วัดจาก iPhone Duo simulator (Xcode 27.3 beta 2, แอปของ Apple เอง เช่น Photos, 28 พ.ย. 2026)
ใช้เป็นค่าหลักของ harness · ถ้า Apple ประกาศตัวเลขเอง ให้ยึด Apple
| ค่า | ตัวเลข (pt) |
|---|---|
| จอนอก | 466 × 678 (= screenshot App Store Connect ÷ 3) · มุมจอ ซ้าย 8 / ขวา 59 · Dynamic Island อยู่จอนอกเท่านั้น |
| จอใน | 951 × 669 ตอนกาง (แนวนอน) · 669 × 951 แนวตั้ง · มุมจอ 55 |
| Status จอนอก/จอในแนวนอน | **ไม่มีแถบดำ** status ลอยเป็นคอลัมน์ขวา พื้นแอปไหลเต็มจอใต้คอลัมน์ · จอนอก: กล้อง y47 Ø37, เวลา y93, wifi y130, ปุ่ม toolbar แรก y198 (ปุ่มถัดไป +60) · จอในแนวนอน: เวลา y39, wifi y76, toolbar y147 |
| Safe-area ฝั่งคอลัมน์ | 84 (เป็น inset ไม่ใช่ระยะ content) |
| ปุ่มในคอลัมน์ | ปุ่มกระจก Ø48 ศูนย์กลางห่างขอบ 48 · tab capsule แนวตั้งชิดล่างคอลัมน์ ห่างขอบล่าง 24 |
| จอในแนวตั้ง | status อยู่แถวเดียวกับหัวข้อ (y48, เวลา x570) · ปุ่ม toolbar อยู่ซ้ายของ status · tab capsule แนวนอนล่างจอ สูง 61, tab ละ 95, pill 53, ห่างล่าง 21 |
| Margin ของ content (เพิ่มจาก inset) | จอนอก 20 · จอในแนวนอน 56 · จอในแนวตั้ง 62 |
| จอกว้าง | Home screen แนวตั้งไม่ขยาย widget: กลุ่มกว้าง ~400 วางกลาง → จอกว้าง = วางกลาง/เห็นมากขึ้น ไม่ยืด |

## B2. ค่าประมาณ (ยังไม่มีใครวัดได้)
| ค่า | ใช้ใน demo | ที่มา |
|---|---|---|
| โซนกันรอยพับตอน**พับครึ่ง** | 40 | [foldhunt](https://foldhunt.com/guides/iphone-duo-screen-sizes/) ("40-point region") · ตอนกางเรียบ `ReservedRegion .division` กว้าง 0 = ไม่มีโซนกัน |
| หน้าต่างแอป iOS 27.0 SDK บนจอนอก | 386 + แถบดำ | foldhunt (probe ของนักพัฒนา) |

## C. Apple ไม่ได้บอก (ห้ามเดา ให้เขียนว่า "Apple ไม่ได้ระบุ")
- ขนาดโซนรอยพับตอนพับครึ่ง (ตอนกางเรียบ = 0)
- max readable width (สกิลใช้ ~620 pt เป็นแนวทางของ KXD เอง)
- Apple จะเก็บ scroll position / state ให้เองไหม
- ชื่อ API ตรวจมุมพับ (บางเว็บอ้าง `.onHingeChange`, `UIHingeInteraction` ยังไม่เห็นในหน้า Apple)

## เคสพังจริงที่มีรายงาน (ใช้ยกตัวอย่างได้ ระบุแหล่งและวันที่)
- Uber ลอยกลางจอตอนกาง, WhatsApp มีแถบดำบนจอนอก (EFTM, 21 ต.ค. 2026)
- Spotify, Google Maps, Google Calendar, Discord, X มีแถบดำหรือ layout หด (TheStreet, 24 ต.ค. 2026 อ้าง MKBHD)
- รายชื่อแอปที่ยังไม่ optimize: Duolingo, PayPal, Starbucks, YouTube Music, DoorDash, Teams, Google Docs (MacRumors, 6 พ.ย. 2026)
- เคสเหล่านี้อาจแก้ไปแล้ว
