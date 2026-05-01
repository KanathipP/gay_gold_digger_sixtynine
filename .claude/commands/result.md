# /result — บันทึกผล Trade

เจ้านายพิมพ์: `/result [win/loss/draw] [note ถ้ามี]`

| คำสั่ง | ความหมาย |
|--------|----------|
| `win` | TP โดน — ได้กำไรเต็ม |
| `loss` | SL โดน — ขาดทุนเต็ม |
| `draw` | ออกที่ Break Even หรือปิดเองที่กำไร/ขาดทุนเล็กน้อย |

ตัวอย่าง:
- `/result win`
- `/result loss SL โดนก่อนกราฟกลับทาง`
- `/result draw ย้าย SL ทัน ออกที่ทุน`
- `/result draw ปิดเองที่ +3 ไม่รอ TP`

## ขั้นตอน

1. **อ่าน context**
   ดู pattern ที่เพิ่งใช้จาก trade ล่าสุดในบทสนทนา

2. **อัปเดต `memory/log.md`**
   เพิ่มแถวใหม่:
   `| วันที่ | Pattern code | BUY/SELL | Entry | SL | TP | WIN/LOSS/DRAW | note |`

3. **อัปเดต win rate ใน `memory/patterns.md`**
   นับ W/L ของ pattern นั้นจาก log.md ทั้งหมด แล้วอัปเดตบรรทัด:
   `**Win Rate: XW / YL (Z%)**`

4. **รายงานผล**
   สรุปสั้นๆ: win rate ปัจจุบันของ pattern นั้น และ observation ถ้ามี

## กฎพิเศษ

- ถ้า loss: วิเคราะห์ว่าเกิดอะไรขึ้น — pattern ผิด, จังหวะผิด, หรือ random noise
- ถ้า win rate ของ pattern ใดต่ำกว่า 40% หลังจาก 5+ trades: แนะนำ refinement หรือ suspend pattern นั้น
