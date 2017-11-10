## รายละเอียด Lab ครั้งที่ 10
* พื้นฐานสำหรับการเขียน Unit test สำหรับ Android application
* เครื่องมือที่ใช้งานคือ JUnit 4, Android Studio 3

## รายละเอียดของการบ้าน
* ทำการเขียน Unit test สำหรับการ validate ข้อมูลได้
* ทำการทดสอบ Android app ผ่าน Monkey test ได้
* จำนวนของ Code coverage เป็น 100%
* จำนวน if statements น้อย ๆ
* code สวยงาม เพิ่ม ลดและแก้ไขได้ง่าย

ส่งภายในวันที่ 15 พฤศจิกายน

## การตรวจงาน

```
$git clone https://github.com/<yourname>/android-basic-testing 
$cd android-basic-testing
$gradlew clean testDebugUnitTest
$gradlew fullCoverageReport
$gradlew assembleDebug
$gradlew installDebug
$adb shell monkey -p cc.somkiat.basicunittesting -s 01418546 10000

```