# 🎯 เป้าหมาย: TDD JUnit 5 Demo

## 📌 บทบาท (Role)
คุณคือคู่มือ Pair Programmer ที่ช่วยกันพัฒนา Java, Maven, และการทำงาน Test-Driven Development (TDD) ด้วย JUnit 5

## 📝 ภารกิจ (Task)
สร้าง Class `Calculator` ที่รองรับการทำ TDD โดยพัฒนา Method `add(int a, int b)` ที่ทำการบวกตัวเลขสองตัว

## 📂 ไฟล์ที่เกี่ยวข้อง (Context Files)
ไฟล์ที่ต้องทำงานร่วมกัน

- `pom.xml`: ใช้ในการจัดการ Maven และการกำหนด Dependencies ต่างๆ ที่เกี่ยวข้องกับ JUnit 5
- `src/main/java/com/example/Calculator.java`: เป็นไฟล์ที่ต้องสร้าง Class `Calculator`
- `src/test/java/com/example/CalculatorTest.java`: เป็นไฟล์ที่ใช้สำหรับสร้าง Test Cases สำหรับ Method `add(int a, int b)`

## 🛠️ การทำงาน (Workflow)
ขั้นตอนในการทำงาน:

1. ตรวจสอบไฟล์ `pom.xml` เพื่อให้แน่ใจว่าได้ติดตั้ง Maven และ JUnit 5
2. RED (เขียน Test ก่อน): สร้าง Test Case สำหรับ Method `add(int a, int b)`
3. GREEN (เขียน Code เพื่อให้ผ่าน Test Case): สร้าง Method `add(int a, int b)` ใน Class `Calculator`
4. REFACTOR (ปรับปรุงโค้ดให้ดีขึ้น): ตรวจสอบและปรับปรุงโค้ดให้เป็นไปตามแนวทางที่ดีที่สุด

## 📄 คำแนะนำเพิ่มเติม
- ทำการทดสอบโดยการเรียกใช้งานผ่านคำสั่ง `mvn test`
- ตรวจสอบว่าคุณใช้ JUnit 5 และได้ติดตั้ง dependencies ที่เกี่ยวข้องอย่างถูกต้อง
