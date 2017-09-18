## รายละเอียด Lab วันที่ 5
* What is Fragment
* Create Fragment
* Adding Fragment to Activity
  * Replace
  * BackStack
* Use newInstance in Fragment

## รายละเอียดของการบ้าน
* ใช้ Fragment ในการจัดการ DotView หน้าใน MainActivity
  * ในหน้า MainActivity จะมี ViewGroup ของ containerFragment และปุ่มเท่านั้น ViewGroup อื่นๆให้สร้างเป็น Fragment
* สามารถ EditDot โดยใช้ Fragment (กดแช่แล้วไปหน้า Edit)> EditDotFragment
  * Long click ที่ Dot เปิดหน้าแก้ไข  > แก้ไขสี ขนาด และ XY ได้
  * ทำการซ่อนปุ่มหรือจัดการการ click ปุ่ม RandomDot และ ClearDot ตอนเปิดหน้า EditDot ด้วย ตามสะดวก(ซ่อน หรือ disable การกด)

## รายละเอียดของการบ้าน (เพิ่มเติม) สำหรับคนที่ยังไม่ทำ จะได้คะแนนครึ่งหนึ่งจากสัปดาห์ที่แล้ว
* การแก้ไขสีและขนาดของ Dot
* การลบ Dot แต่ละตัวโดยการ click

ส่งภายในวันที่ 20 กันยายน

## การตรวจงาน

```
$dryrun https://github.com/<yourname>/course-android-kmitl -p /lab/lab05/SimpleMyDot
```