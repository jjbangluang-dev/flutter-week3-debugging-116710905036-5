# Week 3 — Flutter UI Debug Report

**Student ID: 116710905036-5**  
**Repository URL:**  
**AI assistance used?** Yes I asked Gemini to summarize the workflow from a PDF file and also correct any grammatical errors.

> Save this file as `DEBUG_REPORT.md` in your public repository.

## Challenge 1 — Profile
**Visible problem(s):** พื้นหลังสีเหลืองสว่าง ชื่อในAppBarไม่ได้อยู่ตรงกลาง เลย์เอาต์แน่นเกินไปและระยะห่างไม่สม่ำเสมอ รูปโปรไฟล์เล็ก ขนาดตัวอักษรไม่เป็นไปในทิศทางเดียวกัน "About Me"ไม่มีการตกแต่งสไตล์ และปุ่มกดสีกลืนกับพื้นหลังอ่านยาก
**Widget/property changed:** Scaffold.backgroundColor, AppBar.centerTitle, Padding, CircleAvatar.radius, TextStyle , SizedBox, Container BoxDecoration สไตล์ของปุ่ม
**Reason the fix works:** การเปลี่ยนพื้นหลังเป็นสีขาว/เทาอ่อนและจัดหัวข้อไว้ตรงกลางช่วยให้อ่านง่ายขึ้น การเพิ่ม padding รอบนอก ขยายรัศมีรูปโปรไฟล์ และเว้นระยะห่าง ทำให้ภาพรวมสมดุลขึ้น การครอบ "About Me" Container ขอบมน
**Before screenshot:** `screenshots/challenge1_before.png`  
**After screenshot:** `screenshots/challenge1_after.png`

## Challenge 2 — Courses
**Visible problem(s):** ไอคอนและข้อความลอย ไม่ได้อยู่ในการ์ด สีไอคอนไม่เหมือนกัน หัวข้อวางไม่ตรงแนว และระยะห่างชิดกันเกินไป
**Widget/property changed:**  TextStyle (fontSize: 22, bold, left-aligned) Padding 20 px, SizedBox ครอบแต่ละรายวิชาด้วย Container (BoxDecoration with borderRadius: 12) ปรับ Icon.color ให้เหมือนกัน จัดข้อความและไอคอนให้อยู่ตรงกลางในการ์ด และใช้ Expanded เพื่อกันข้อความล้น
**เหตุผลที่แก้แล้วเวิร์ก:** การครอบแต่ละรายการด้วย Container สีไอคอนที่ตรงกัน ส่วน Expanded ช่วยแบ่งความกว้างให้การ์ดเท่าๆ กันโดยไม่เกิด overflow
**Reason the fix works:**  การเพิ่ม Padding ปลี่ยน crossAxisAlignment เป็น start การห่อแต่ละวิชาด้วย Expanded และ Container ขอบมนจัดเนื้อหาอยู่ตรงกลาง เปลี่ยนสีไอคอน Icons.calculate เป็น indigo
**Before screenshot:** `screenshots/challenge2_before.png`  
**After screenshot:** `screenshots/challenge2_after.png`

## Challenge 3 — Schedule
**Visible problem(s):**  สไตล์การ์ดไม่เท่ากัน ไอคอนนาฬิกาขนาดและสีไม่เหมือนกัน ข้อความวันอังคารตกแต่งไม่เรียบร้อย และชื่อวิชายาวๆ ล้นขอบ Row บนหน้าจอแคบปุ่มสไตล์ไม่เหมือนกัน
**Widget/property changed:**  Scaffold.backgroundColor, AppBar.centerTitle, Padding, Column.crossAxisAlignment, SizedBox, Container (width, padding, BoxDecoration, BorderRadius), Icon (color, size), Expanded, Column Row, Text (maxLines, overflow: TextOverflow.ellipsis), TextStyle
**Reason the fix works:**  การเพิ่ม Padding เป็น 20 และจัด crossAxisAlignment เป็น start ทำให้หัวข้อ "Monday" และตารางเรียนเรียงชิดซ้าย เปลี่ยนกล่องตารางเรียนทั้ง 2 แถวเป็น Container ขอบมนสีพื้นอ่อนและปรับไอคอนนาฬิกาให้มีสีและขนาดเท่ากัน ส่วนการห่อเวลาและชื่อวิชาด้วย Expanded และ Column ซ้อนข้างใน Row พร้อมกำหนด maxLines และ TextOverflow.ellipsis 
**Before screenshot:** `screenshots/challenge3_before.png`  
**After screenshot:** `screenshots/challenge3_after.png`  
**Narrow-screen evidence:** `screenshots/challenge3_narrow.png`

## Challenge 4 — Dashboard
**Visible problem(s):**  พื้นหลังสีเขียว ชื่อ AppBar ไม่อยู่ตรงกลาง ไม่มีการ์ดสำหรับเมนูบริการ ไอคอนบริการอันหนึ่งสีเพี้ยน ส่วนประกาศไม่ได้ตกแต่ง และปุ่มกด 2
ปุ่มสไตล์ไม่เหมือนกัน
**Widget/property changed:**  Scaffold.backgroundColor, AppBar.centerTitle, Padding, Column.crossAxisAlignment, SizedBox, TextStyle, เพิ่ม Expanded และ Container (height, padding, BoxDecoration, BorderRadius) ให้เมนูบริการทั้ง 4 อัน, Icon (color, size), Text (maxLines, overflow), Container ของกล่องประกาศ (width, padding, BoxDecoration, Border), และเพิ่ม Expanded พร้อมปรับ ElevatedButton.styleFrom ของปุ่มทั้งสอง
**Reason the fix works:** การเปลี่ยนพื้นหลังสีเขียวเป็นสีขาว จัดชื่อ AppBar ไว้ตรงกลาง เพิ่ม Padding เป็น 20 และจัดแนวคอลัมน์เป็น start การห่อเมนูบริการทั้ง 4 อันด้วย Expanded และ Container ขอบมนที่มีขนาดเท่ากัน แก้สีไอคอน Tasks จากสีแดงเป็น indigo และขยายไอคอนเป็น 30 เปลี่ยนกล่องประกาศสีส้มสดเป็นการ์ดสีฟ้าอ่อนที่มีขอบบางๆ และปรับปุ่ม Explore กับ Profile ให้ใช้สี indigo ตัวอักษรขาว
**Before screenshot:** `screenshots/challenge4_before.png`  
**After screenshot:** `screenshots/challenge4_after.png`

## Reflection
1. Which error was hardest to recognize and why?
ปัญหาข้อความล้นtext overflowใน Challenge 3 เพราะถ้าเปิดบนหน้าจอคอมกว้างๆล้นขอบทันทีเมื่อทดสอบบนหน้าจอมือถือแคบๆ
2. What did you learn about Row, Column, and Container?
Row Column ใช้คุมทิศทางและการจัดวางแต่ต้องใช้ Expanded Container ที่ใช้คู่กับ BoxDecoration padding SizedBox 
3. What would you improve if you had another 30 minutes?
เพิ่มการจัดระยะห่างเพื่อให้หน้าจอปรับขนาดได้พอดีกับอุปกรณ์หลายๆขนาด
