วิธีการติดตั้ง Jenkins และการตั้งค่า (Configuration) ทั้งหมด (Step-by-step)

กดปุ่ม Download
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/1.png)

เลือก Windows
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/2.png)

กด Next

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/3.png)

กด Next สามารถเปลี่ยนที่บันทึกได้ 

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/4.png)

เลือกด้านบน แล้วกด Next

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/5.png)

กด TestPost แล้วกด Next

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/6.png)

ให้เปลี่ยนเป็น Java Version 1.8 หรือ Version 11 นักศึกษาได้มาเปลี่ยนภายหลัง ถ้าใช้ Version 15 จะไม่สามารถติดตั้งโปรแกรม jenkins ได้
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/7.png)

กด Next

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/8.png)

กด Install

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/9.png)

รอติดตั้ง

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/10.png)

ติดตั้งเสร็จสิ้น กด Finish

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/11.png)

จะเปิด browser ขึ้นมาเองและแสดงหน้าต่างดังรูป

ให้ copy path เพื่อไปยังไฟล์ที่เก็บ password ไว้ copy password มา แล้วนำมากรอกลงไปในช่อง Input
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/12.png)

เลือกปุ่มทางด้านซ้าย

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/13.png)

รอติดตั้ง

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/14.png)

เมื่อติดตั้งเสร็จ จะมีให้กด continue เมื่อกดจะแสดงหน้าจอดังกล่าว

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/18.png)

## การตั้งค่า (Configuration) ในการที่จะทำให้ Jenkins สามารถ Pull code จาก GitHub ได้
สร้าง Project ชื่อ TestPullGithub
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/42.png)

นำ Url git Repository มาใส่ในช่อง git Repository
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/43.png)

เข้า git ไปเอา Url git Repository
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/28.png)

ผลของ build now
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/44.png)

## การตั้งค่า (Configuration) ในการที่จะทำให้ Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ

สร้าง Project python
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/54.png)

ในส่วนของ scipt ที่เพิ่มเข้าไป
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/51.png)

สร้าง bat เพื่อ Run file python
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/53.png)

สร้าง checkout
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/55.png)

สร้าง code git
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/52.png)

Result การรัน ไฟล์ python
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/50.png)

## การตั้งค่า (Configuration) ในการที่จะทำให้ Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้

สร้าง Project TestRobot
![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/46.png)

![](https://github.com/TerapatSanee/Assignment-1/blob/main/image_jenkins/47.png)

เพิ่ม path ที่เก็บ ไฟล์ Robot ลงไปในช่อง command
![](https://github.com/TerapatSanee/Assignment-1/blob/main/robotframework/%E0%B9%83%E0%B8%AA%E0%B9%88%20path%20%E0%B8%97%E0%B8%B5%E0%B9%88%E0%B8%AD%E0%B8%A2%E0%B8%B9%E0%B9%88%E0%B9%84%E0%B8%9F%E0%B8%A5%E0%B9%8C%20Robot%20%E0%B8%97%E0%B8%B5%E0%B9%88%E0%B8%95%E0%B9%89%E0%B8%AD%E0%B8%87%E0%B8%81%E0%B8%B2%E0%B8%A3%20Run%20%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%AA%E0%B8%B1%E0%B9%88%E0%B8%87%20Run%20%E0%B9%84%E0%B8%9F%E0%B8%A5%E0%B9%8C.png)

Result Robotframework
![](https://github.com/TerapatSanee/Assignment-1/blob/main/robotframework/Result1.png)

Result Robotframework
![](https://github.com/TerapatSanee/Assignment-1/blob/main/robotframework/Result2.png)

## การติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้

เข้าไปที่ Manage Jenkins ---> Manager Plugin ---> available และ search Robotframework และกด Install พร้อม Restart

![](https://github.com/TerapatSanee/Assignment-1/blob/main/robotframework/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%87%20Robot%20framework%20plugin.png)






















