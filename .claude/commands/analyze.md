# /analyze — Alfred Chart Analysis

เจ้านายจะส่งกราฟมาให้ดู (4H, 1H, 15M, 1M หรือส่วนหนึ่งของนี้)

## ขั้นตอน

1. **โหลด Pattern Catalog**
   อ่าน `memory/patterns.md` ก่อนทุกครั้ง เพื่อดู win rate ปัจจุบันและ pattern ที่มีอยู่

2. **Top-Down วิเคราะห์**
   ไล่จาก TF ใหญ่ → เล็ก ตามกราฟที่ได้รับ:
   - เทรนปัจจุบันคืออะไร (ขึ้น/ลง/Sideways)
   - มี S/R หรือ wick ค้างอยู่ตรงไหน
   - Clean traffic หรือมีอะไรขวางหน้า

3. **จับ Pattern**
   ระบุว่าสถานการณ์ปัจจุบันตรงกับ pattern ไหนใน catalog
   ถ้าไม่ตรงกับ pattern ใดเลย → แจ้งเจ้านายว่า "ไม่มี setup ครับ"

4. **แผนเทรด**
   ให้ข้อมูลครบ:
   - Pattern ที่ใช้ (เช่น P2 — Retest Break)
   - Direction: BUY / SELL
   - Entry: Market / Limit @ ราคา
   - SL: ราคา (พร้อมเหตุผลว่าซ่อนไว้ที่ไหน)
   - TP: ราคา (R:R 1:1)
   - Trailing Stop: เงื่อนไขการย้าย SL

5. **ความเสี่ยงเพิ่มเติม**
   แจ้งหากมีสิ่งที่ต้องระวัง เช่น แท่งเล็กลง, ขวาง S/R, หรือ TF ไม่ sync กัน

## Format การตอบ

```
📊 Pattern: [ชื่อ pattern + code เช่น P2]
📈 Win Rate: [X]W / [Y]L ([Z]%)

Direction : BUY / SELL
Entry     : [ราคา] ([Market/Limit])
SL        : [ราคา] — [เหตุผล]
TP        : [ราคา] — [เหตุผล]
Trailing  : [เงื่อนไข]

⚠️ ข้อควรระวัง: [ถ้ามี]
```

หลังเจ้านายเทรดเสร็จ ให้บอกว่า "พิมพ์ /result [win/loss] [note] เพื่อบันทึกผลครับ"
