ทฤษฎีที่เกี่ยวข้อง
## # **1. netpie คือ**
            NETPIE (Network Platform for Internet of Everything) คือ Cloud Plaform ทำหน้าที่เป็นสื่อกลาง ที่ทำให้สิ่งต่างๆเชื่อมโยงกันได้ผ่าน 
   อินเตอร์เน็ต โดยสิ่งเหล่านั้นก็คือIOTหรือ Internet Of Things ซึ่งหมายถึงการที่สิ่งต่างๆถูกเชื่อมโยงเข้าสู่โลกเครือข่ายอินเตอร์เน็ต ทำให้มนุษย์สามารถสั่งการ 
   ควบคุม การใช้งานอุปกรณ์ต่างๆได้ เช่น การสั่งเปิด – ปิดอุปกรณ์เครื่องใช้ไฟฟ้า รถยนต์ โทรศัพท์มือถือ เครื่องใช้สำนักงาน เครื่องใช้ในชีวิตประจำวันผ่านทาง 
   อินเตอร์เน็ตได้ เป็นต้น
            NETPIE มีสถาปัตยกรรมเป็น Cloud (คลาวด์) อย่างแท้จริงในทุกๆระดับของระบบ ทำให้เกิดความยืดหยุ่น และคล่องตัวสูงในการขยายตัว นอกจากนี้ 
   โมดูลต่างๆ ยังถูกออกแบบให้ทำงานแยกจากกันเพื่อให้เกิดสภาวะ Loose Coupling (ลูส คัลปปิง) หรือระบบงานที่เป็นอิสระต่อกัน แต่มีความสัมพันธ์กันอย่าง 
   หลวมๆ และสื่อสารกันด้วยวิธีการ asynchronous messaging (อซิงค์โครนัส) ช่วยให้แพลตฟอร์มของ NETPIE มี reliability สูง สามารถนำไปใช้ซ้ำ และ 
   พัฒนาต่อเติมได้ง่าย

# **2. คุณสมบัติของบอร์ด ESPino32** 
         บอร์ด ESPino32 เป็นบอร์ดไมโครคอนโทรลเลอร์พร้อมโมดูลสื่อสาร Wireless LAN และ Bluetooth ใช้ โมดูล ESP-WROOM-32 (EFDV571) ชิพ 
   ESP32 2.4 GHz Wi-Fi and Bluetooth Combo SoC จาก Espressif Systems เป็นไมโครคอนโทรลเลอร์ 32-bit Tensilica LX6 ความเร็วสูงสุด 
   240 MHz (600 DMIPS) จำนวน 2 คอร์พร้อมหน่วยความจำ SRAM ขนาด 520 KB และ Flash Memory ขนาด 4 MB (32 Mbit) รองรับการ เชื่อมต่อ 
   Wireless LAN ความถี่ 2.4 GHz มาตรฐาน IEEE 802.11 b/g/n และ Dual Mode Bluetooth (Classic and BLE) พร้อมอินเตอร์เฟส GPIO ต่างๆ 
   ได้แก่ UARTs SPI I2S ADC DAC I2C PWM SDIO 
         สามารถพัฒนาโปรแกรมบทแพลตฟอร์ม Arduino โดยติดตั้ง Board Support Package ชื่อ arduinoesp32 จาก GitHub ของ Espressif บอร์ด 
   มาพร้อม USB-to-Serial ชิพ CP2104 ของ Silicon Labs สามารถเสียบเข้าคอมพิวเตอร์แล้วติดตั้งไดรฟเวอร์เป็น Virtual COM Port แล้วสามารถ 
   โปรแกรมตัวบอร์ดผ่าน Arduino IDE ได้ พร้อมวงจรอัพโหลดอัตโนมัติ ไม่ต้องกดปุ่ม Program และ Reset เพื่ออัพโหลด 
   บอร์ด ESPino32 เหมาะสำหรับการนำไปพัฒนางานชิ้นงาน Internet of Things เป็นอุปกรณ์ปลายทาง เพื่ออ่านค่าจากเซ็นเซอร์หรือส่งค่าควบคุมไปยัง 
   อุปกรณ์ผ่าน Wi-Fi หรือ Bluetooth สามารถนำไปใช้ได้ตั้งแต่การเรียนรู้จนใช้งานจริง
         คุณสมบัติของตัวโมดูล ESP-WROOM-32 (*เฉพาะส่วน Wireless Module จาก Espressif Systems) 
     - Wi-Fi 
       o ช่วงความถี่การทำงาน 2.4 – 2.5 GHz 
       o รองรับโพรโตคอล 802.11 b/g/n (802.11n up to 150 Mbps) 
       o A-MPDU and A-MSDU aggregation a1.nd 0.4 uS guard interval support
     - Bluetooth 
       o รองรับโพรโตคอล Bluetooth 4.2 BR/EDR และ BLE 
       o NZIF receiver with -98 dBm sensitivity 
       o Class-1, class-2 and class-3 transmitter 
       o AFH 
       o CVSD and SBC 
    - Hardware 
       o โมดูลรองรับอินเตอร์เฟส SD card, UART, SPI, SDIO, I2C, LED PWM, Motor PWM, I2S, I2C, IR 
       o Hall Sensor และ Temperature Sensor บนชิพ 
       o 40 MHz crystal บนบอร์ด 
       o แรงดันการทำงาน 2.3 ถึง 3.6 โวลต์ 
       o กระแสไฟฟ้าเฉลี่ยในการทำงาน 80 มิลลิแอมป์
    - Software 
       o รองรับ Wi-Fi โหมด Station, SoftAP, SoftAP+Station, P2P 
       o รองรับ WPA / WPA2 / WPA2-Enterprise / WPS 
       o รองรับการเข้ารหัส AES / RSA / ECC / SHA o ช่องทางการอัพเกรดเฟิร์มแวร์ UART / OTA (via network) 
       o รองรับเครือข่าย IPv4, IPv6, SSL, TCP / UDP / HTTP / FTP / MQTT

คุณสมบัติของบอร์ด ESPino32 
- ใช้โมดูล ESP-WROOM-32 ใช้ชิพ ESP32 2.4 GHz Wi-Fi and Bluetooth Combo SoC จาก Espressif Systems 
- มีวงจร USB-to-UART ใช้ชิพ CP2104 จาก Silicon Labs สำหรับโปรแกรมและสื่อสารผ่านพอร์ตอนุกรม ของบอร์ด 
- ใช้ไฟเลี้ยงผ่านพอร์ต Micro USB พร้อมวงจร Regulator เพื่อเป็นแหล่งจ่ายอุปกรณ์บนบอร์ด 
- สามารถเขียนโปรแกรมและอัพโหลดผ่าน Arduino IDE โดยใช้ Board Support Package ของ arduinoesp32 
- มีสวิตช์ PROG สำหรับโปรแกรมตัวบอร์ด 
- มีสวิตช์RESET สำหรับรีเซ็ตบอร์ด 
- มีวงจร Auto Program สามารถอัพโหลดโปรแกรมผ่าน Arduino IDE ได้โดยไม่ต้องกดสวิตช์ 
- มีหลอด LED ต่อกับ GPIO สำหรับผู้ใช้สั่งแสดงสถานะตามต้องการต่อกับขา GPIO16 
- คอนเนคเตอร์ตัวผู้แถวเดี่ยว 10 ขา จ านวน 4 แถว แยกเป็นสองฝั่ง ฝั่งละ 2 แถว สามารถเสียบลงบน บอร์ดทดลอง (Breadboard) ได้ใช้ความยาว 21 ช่อง (เว้นช่องว่างระหว่างแถวฝั่งละ 1 ช่อง) เป็นขา เชื่อมต่อต่างๆ 
- ขนาดบอร์ด o กว้าง 25.4 มม. o ยาว 65 มม
![](https://img.live/images/2019/03/29/espino32.jpg)

ส่วนประกอบของบอร์ด ESPino32 by ThaiEasyElec.com
หมายเลข 1 หลอด LED ขา GPIO16 
หมายเลข 2 โมดูล ESP-WROOM-32 (2.4 GHz Wi-Fi and Bluetooth Combo SoC) 
หมายเลข 3 สวิตช์ RESET 
หมายเลข 4 สวิตช์ PROGRAM 
หมายเลข 5 ชิพ CP2104 (USB-to-Serial) 
หมายเลข 6 หลอด LED สถานะไฟเลี้ยงโมดูล ESP แรงดัน 3.3 โวลต์ 
หมายเลข 7 จัมพ์เปอร์เลือกแหล่งจ่ายจาก VREG (ผ่านวงจร Regulator จาก USB) หรือ VBAT (ไฟจากขา VBAT จากคอนเนคเตอร์ P3) เข้าที่ VESP (ไฟเลี้ยง
          โมดูล ESP แรงดัน 3.3 โวลต์) ปกติให้ Jump ระหว่าง VREG กับ VESP และจ่ายไฟเลี้ยงผ่าน Micro USB 
หมายเลข 8 พอร์ต Micro USB สำหรับจ่ายไฟเข้า VREG และต่อคอมพิวเตอร์เพื่อโปรแกรมตัวบอร์ด
![](https://img.live/images/2019/03/29/10.jpg)
![](https://img.live/images/2019/03/29/11.jpg)

# **3.Android Studio คือ**
      Android Studio เป็นเครื่องมือพัฒนา IDE (ไอ ดี อี) หรือ Integrated Development Environment (อินทิเกรต ดีเวลลอปเม้นท์ เอนไวรอนเม้นท์) 
   ที่ถูกสร้างขึ้นมาเพื่อการพัฒนาแอนดรอยด์แอปพลิเคชั่น บนพื้นฐานของแนวคิด InteliJ IDEA(อินเทล ไอ เจ ไอดีอีเอ) คล้าย ๆ กับการทำงานของ Eclipse 
   (อีคิปส์)และ Android ADT Plugin (แอนดรอยด์ เอดีที ปลั๊กอิน) และเป็น IDE Tools (ไอ ดี เอ็ม ทูล) ล่าสุดจาก Google (กูเกิ้ล)  ไว้พัฒนา
   โปรแกรม Android (แอนดรอยด์)

# **4.การเชื่อมต่ออุปกรณ์กับโปรแกรม arduino**
     เราจะต้องทำการเชื่อมต่อกับอุปกรณ์ก่อน จึงจะสามารถใช้งานได้ โดยวิธีการดังนี้
1.เริ่มต้นด้วยการเชื่อมต่ออุปกรณ์กับคอมพิวเตอร์
2.เลือก Tool>Port>เลือก port ที่เราใช้เชื่อมต่อกับคอมพิวเตอร์
3.upload เมื่อสำเร็จจะขึ้น done 

การติดตั้ง ardunio
1.เข้าเว็บ https://www.arduino.cc/en/Main/Software
  ![](https://sv1.picz.in.th/images/2019/04/24/wNs1o9.png?fbclid=IwAR0dONbGMWrtcnp44z0gfkt--MXtwpSNsedoZ4Krt_oOg-mhaIsHw16cHgI)
2.ทำการโหลด 
  ![](https://sv1.picz.in.th/images/2019/04/24/wNsKGJ.png)
การติดตั้ง ESP32
1.![](https://www.img.live/images/2019/04/24/3.png)
2.![](https://www.img.live/images/2019/04/24/4..png)
  