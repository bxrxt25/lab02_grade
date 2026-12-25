# Lab L2 · answers.md (TH)

ชื่อ-สกุล: บุรัสกร แซ่ลิ้ม (Buratsakorn Saelim)
รหัสนักศึกษา: 67117655
ลิงก์ repo: https://github.com/bxrxt25/lab02_grade

## Q1 · ลำดับเงื่อนไข
- **ทำไม `if` ใน `gradeFor()` ต้องเรียงจาก A ลงมา:** เพราะทุกเงื่อนไขใช้การเปรียบเทียบ `>=` และคำสั่ง `return` ทันทีที่พบเงื่อนไขแรกที่เป็นจริง หากไม่เรียงจากช่วงคะแนนสูงสุด (`80` ลงมาถึง `50`) เงื่อนไขช่วงล่างจะจับคะแนนสูงไปก่อน
- **ถ้าย้าย `if (score >= 50) return 'D';` ขึ้นเป็นบรรทัดแรก `gradeFor(85)` จะได้อะไร:** จะคืนค่า `'D'` ทันที เพราะ `85 >= 50` เป็นจริงตั้งแต่เงื่อนไขแรก จึงออกจากฟังก์ชันก่อนถึงเงื่อนไข `score >= 80`
- **ทำไมคะแนน 101 ต้อง `throw` แทนการคืน F:** เพราะคะแนน `101` อยู่นอกขอบเขตคะแนนจริง (`0`–`100`) การใช้ `throw RangeError.range(score, 0, 100, 'score')` ช่วยแจ้งข้อผิดพลาดของข้อมูลทันที แทนการตีความผิดว่านักศึกษาได้เกรด `'F'`

## Q2 · null safety
- **ทำไม `nickname` เป็น `String?` แต่ `name` เป็น `String`:** เพราะนักศึกษาทุกคนต้องมีชื่อจริงเสมอ (`name` จึงเป็น non-nullable `String` ห้ามเป็น `null`) ส่วนชื่อเล่น (`nickname`) เป็นข้อมูลทางเลือกที่อาจไม่มีได้ จึงประกาศเป็น nullable `String?`
- **`nickname ?? name` ให้ค่าอะไรกับนักศึกษาแต่ละคนในแอปของคุณ:** ตัวดำเนินการ `??` ใน getter `displayName` จะคืนค่า `nickname` ถ้าไม่เป็น `null` และคืนค่า `name` แทนเมื่อ `nickname` เป็น `null` ผลลัพธ์ในรายการ `students` คือ:
  1. `Nok Srisuk` (`nickname` เป็น `null`) → ได้ `'Nok Srisuk'`
  2. `Somchai Jaidee` (`nickname` คือ `'Chai'`) → ได้ `'Chai'`
  3. `Supitcha Wongsawat-Rattanaporn Na Ayutthaya` (`nickname` เป็น `null`) → ได้ `'Supitcha Wongsawat-Rattanaporn Na Ayutthaya'`

## Q3 · Layout
- **ตอนลบ `Expanded` รอบชื่อเห็นอะไร และเพราะอะไร:** เกิดแถบสีเหลืองดำทางด้านขวาของการ์ดคนที่ 3 (`Supitcha Wongsawat-Rattanaporn Na Ayutthaya`) พร้อมข้อความ error `A RenderFlex overflowed by XX pixels on the right.` เพราะ `Row` ไม่จำกัดความกว้างสูงสุดของลูก (`unbounded width`) ทำให้ข้อความยาวพยายามเรียงต่อในบรรทัดเดียวจนล้นขอบขวาของ `Card` การใส่ `Expanded` ช่วยจำกัดความกว้างที่เหลือให้ `Text` ขึ้นบรรทัดใหม่ได้
- **`LayoutBuilder` ใช้ค่าอะไรเลือก `Row` หรือ `Column` และทำไมดีกว่ากำหนดความกว้างตายตัว:** ใช้ค่า `box.maxWidth > breakpoint` (`breakpoint = 600`) จาก `BoxConstraints` ที่ได้รับจากพื้นที่แสดงผลจริง วิธีนี้ดีกว่าการกำหนดความกว้างตายตัวเพราะปรับเลย์เอาต์ตามพื้นที่จริงของทุกอุปกรณ์และการหมุนหน้าจอได้อัตโนมัติ

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | score ของ Nok = 85 (ค่าเดิม) | วงกลมแสดง A | วงกลมแสดง A |
| Boundary | แก้เป็น 80 แล้วกด r | A | A |
| Boundary | แก้เป็น 79.9 แล้วกด r | B+ | B+ |
| Boundary | แก้เป็น 49.9 แล้วกด r | F | F |
| Failure | แก้เป็น 101 แล้วกด r | จอแดง RangeError (แล้วแก้กลับเป็น 85) | จอแดง RangeError (แก้กลับเป็น 85 แล้วปกติ) |
| Layout | หมุนจอเป็นแนวนอน | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ | การ์ด 3 ใบในแถวเดียว ชื่อยาวขึ้นบรรทัดใหม่ ไม่มีแถบเหลืองดำ |
| Automated | `flutter test` | “All tests passed!” | All tests passed! |

## การใช้ AI
ใช้ Gemini ช่วยตรวจสอบโครงสร้างโค้ด Dart/Flutter (`gradeFor`, `Student`, `average`, `LayoutBuilder`) และช่วยเรียบเรียงคำอธิบายใน `answers.md` โดยได้ทดสอบรันแอปและตรวจสอบผล `flutter test` ด้วยตนเองเรียบร้อยแล้ว