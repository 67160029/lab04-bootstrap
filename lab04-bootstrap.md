# Lab 04: Blog Website with Bootstrap 5

**ชื่อ-นามสกุล:** นายดนุพร กระจ่าง
**รหัสนักศึกษา:** 67160029
**วิชา:** Front-End Development

## บทสรุปแล็ป
ใน Lab นี้ ได้ทำการสร้างเว็บไซต์ "IT Blog" ซึ่งเป็นเว็บสำหรับอ่านและเขียนบทความด้านไอที โดยใช้ **Bootstrap 5** เป็นเครื่องมือหลักในการจัด Layout และตกแต่งหน้าเว็บให้มีความสวยงามและรองรับการแสดงผลบนมือถือ (Responsive Design)

### ฟีเจอร์หลักที่ใช้ 
* **Responsive Layout:** ใช้ Grid System ของ Bootstrap จัดหน้าเว็บให้แสดงผลได้ดีทั้งบน Desktop และ Mobile
* **Navigation & Footer:** มีแถบเมนูและส่วนท้ายเว็บที่คงที่ในทุกหน้า
* **Blog Listing:** หน้าแรกแสดงรายการบทความด้วย Card Component
* **Authentication Forms:** หน้า Login และ Register ที่มีการตรวจสอบข้อมูล (Validation) และตกแต่งด้วย Bootstrap Form
* **Create Post:** หน้าเขียนบทความใหม่ รองรับการใส่ข้อมูลและอัปโหลดรูปภาพ (Simulation)

## โครงสร้างไฟล์
สิ่งที่ได้ทำใน Lab นี้ประกอบด้วยไฟล์ต่างๆ ดังนี้:

* `index.html`: หน้าหลัก แสดงรายการบทความแนะนำ 4-5 เรื่อง
* `blog-post.html`: หน้าอ่านบทความ (Mockup) มีเนื้อหาและ Sidebar ด้านข้าง
* `register.html`: หน้าสมัครสมาชิก พร้อม Form Validation
* `login.html`: หน้าเข้าสู่ระบบ
* `create-blog.html`: (Challenge) หน้าฟอร์มสำหรับเขียนบทความใหม่
* `css/style.css`: ไฟล์ CSS เพิ่มเติมสำหรับการปรับแต่งเฉพาะจุด (เช่น Hover Effect)
* `js/script.js`: ไฟล์ JavaScript สำหรับจัดการ Logic ต่างๆ และ Mockup Data