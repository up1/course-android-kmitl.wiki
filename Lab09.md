# การบ้านครั้งที่ 9

กำหนดส่ง วันพฤหัสบดี ที่ 9 พฤศจิกายน 2560 ภายในเวลา 13:00

## สร้าง Android application สำหรับการบันทึกรายรับรายจ่าย โปรเจคมีชื่อว่า 'moneyflow'
![](https://github.com/up1/course-android-kmitl/raw/master/slide/day09/New%20Wireframe%203.png)

### สีตัวอักษรที่แสดงยอดเงินคงเหลือจะเปลี่ยนไปตาม รายรับรวม กับ รายจ่ายรวม ตามกฏต่อไปนี้

- ยอดคงเหลือ มากกว่า 50% ของรายรับทั้งหมด ให้ตัวอักษรแสดงยอดคงเหลือเป็นสีเขียว
- ยอดคงเหลือ อยู่ในช่วง  25% - 50% ของรายรับทั้งหมด ให้ตัวอักษรแสดงยอดคงเหลือเป็นสีเหลือง
- ยอดคงเหลือ น้อยกว่า 25% ของรายรับทั้งหมด ให้ตัวอักษรแสดงยอดคงเหลือเป็นสีแดง

### Acceptance test
[https://docs.google.com/spreadsheets/d/12zCfpMOdFN9UC5Xgc_kbWttxWKineZjIBoTO2XZ40FE/edit?usp=sharing](https://docs.google.com/spreadsheets/d/12zCfpMOdFN9UC5Xgc_kbWttxWKineZjIBoTO2XZ40FE/edit?usp=sharing)

### สามารถลบรายการได้
### สามารถแก้ไขรายการได้
### การปิดและเปิด Application ไม่มีผลกระทบต่อข้อมูลที่บันทึก

## การตรวจงาน
 ```
  $dryrun https://github.com/<yourname>/course-android-kmitl -p /lab/lab09/moneyflow
 ```