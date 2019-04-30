# **พัฒนาระบบ**

### -GUI design

ขั้นตอนแรกทำการออกแบบหน้าตา GUI และทำการเพิ่ม code เพื่อทำการรับค่าจาก netpie มาแสดงผ่านค่าแอพพลิเคชั่น

![](https://www.img.in.th/images/913391649c0e3014b8f38e8d794e9291.png)

* Text ที่ชื่อว่า TEMP จะแสดงค่าอุณหภูมิที่รับมาจากตัวเซนเซอร์
* Text ที่ชื่อว่า HUD จะแสดงค่าความชื้นที่รับมาจากตัวเซนเซอร์

![](https://www.img.in.th/images/1817c5446e12382723314e2e1828c836.png)

* Text ที่ชื่อว่า LIGHT จะแสดงค่าแสงที่รับมาจากตัวเซนเซอร์

![](https://www.img.in.th/images/f804067fba944fc72cdb3aca52323b04.png)

### -Integration1
 ทำการส่งค่าไปที่ netpie และ ทำการรับค่าจาก netpie ได้

![](https://sv1.picz.in.th/images/2019/05/01/wt8jNn.png)

ค่า DHT11 รับมา โดยที่แสดงค่าอุณหภูมิและความชื้นพร้อมกัน

![](https://sv1.picz.in.th/images/2019/05/01/wt8OvS.png)

ค่าที่ LDR รับมา

![](https://sv1.picz.in.th/images/2019/05/01/wtrVKE.png)

microgear.subscribe จะเป็นการรับค่าจาก netpie
    
### -Integration2
ทำการรับค่าโดยผ่าน ESP32 ได้

![](https://www.img.in.th/images/387a786c28047a9e8599c04d6b1c83e1.png)

DHT11 จะรับค่าแล้วส่งมาที่ ESP32 โดยรันผ่าน arduino แล้วแสดงผลออกมา

![](https://www.img.in.th/images/aa01b8c4e7bca5f7d0221943b46f022a.png)

LDR จะรับค่าแล้วส่งมาที่ ESP32 โดยรันผ่าน arduino แล้วแสดงผลออกมา

### -Integration3
ทำการแสดงค่าโดยผ่านมือถือได้

รับค่าจาก netpie มาแสดงผ่านแอปพริเคชั่นบนโทรศัพท์

![](https://www.img.in.th/images/1817c5446e12382723314e2e1828c836.png)

![](https://www.img.in.th/images/f804067fba944fc72cdb3aca52323b04.png)

![](https://www.img.in.th/images/0b6e602d9b6bdcea7ad98e1cb343034a.png)

![](https://sv1.picz.in.th/images/2019/05/01/wtr6ze.png)
