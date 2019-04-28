# ทฤษฎีที่เกี่ยวข้อง

### 1.netpie คือ

   NETPIE (Network Platform for Internet of Everything) คือ Cloud Plaform ทำหน้าที่เป็นสื่อกลาง ที่ 
 ทำให้ 
 สิ่งต่างๆเชื่อมโยงกันได้ผ่านอินเตอร์เน็ต โดยสิ่งเหล่านั้นก็คือIOTหรือ Internet Of Things ซึ่งหมายถึงการที่สิ่งต่างๆถูก 
 เชื่อมโยงเข้าสู่โลกเครือข่ายอินเตอร์เน็ต ทำให้มนุษย์สามารถสั่งการควบคุม การใช้งานอุปกรณ์ต่างๆได้ เช่น การสั่งเปิด – 
 ปิดอุปกรณ์ 
 เครื่องใช้ไฟฟ้า รถยนต์ โทรศัพท์มือถือ เครื่องใช้สำนักงาน เครื่องใช้ในชีวิตประจำวันผ่านทางอินเตอร์เน็ตได้ เป็นต้น

   NETPIE มีสถาปัตยกรรมเป็น Cloud (คลาวด์) อย่างแท้จริงในทุกๆระดับของระบบ ทำให้เกิดความยืดหยุ่น และคล่องตัว 
 สูงในการขยายตัว นอกจากนี้โมดูลต่างๆ ยังถูกออกแบบให้ทำงานแยกจากกันเพื่อให้เกิดสภาวะ Loose Coupling (ลูส คัล 
 ปปิง)หรือระบบงานที่เป็นอิสระต่อกัน แต่มีความสัมพันธ์กันอย่างหลวมๆ และสื่อสารกันด้วยวิธีการ asynchronous 
 messaging (อซิงค์โครนัส) ช่วยให้แพลตฟอร์มของ NETPIE มี reliability สูง สามารถนำไปใช้ซ้ำ และพัฒนาต่อ 
 เติมได้ง่าย

### 2.คุณสมบัติของบอร์ด ESPino32

   บอร์ด ESPino32 เป็นบอร์ดไมโครคอนโทรลเลอร์พร้อมโมดูลสื่อสาร Wireless LAN และ Bluetooth ใช้ โมดูล ESP-WROOM-32 (EFDV571) ชิพESP32 2.4 GHz Wi-Fi and Bluetooth Combo SoC จาก Espressif Systems เป็นไมโครคอนโทรลเลอร์ 32-bit Tensilica LX6 ความเร็วสูงสุด 240 MHz (600 DMIPS) จำนวน 2 คอร์พร้อมหน่วยความจำ SRAM ขนาด 520 KB และ Flash Memory ขนาด 4 MB (32 Mbit) รองรับการ เชื่อมต่อ Wireless LAN ความถี่ 2.4 GHz มาตรฐาน IEEE 802.11 b/g/n และ Dual Mode Bluetooth (Classic and BLE) พร้อมอินเตอร์เฟส GPIO ต่างๆได้แก่ UARTs SPI I2S ADC DAC I2C PWM SDIO 
   สามารถพัฒนาโปรแกรมบทแพลตฟอร์ม Arduino โดยติดตั้ง Board Support Package ชื่อ arduinoesp32 จาก GitHub ของ Espressif บอร์ดมาพร้อม USB-to-Serial ชิพ CP2104 ของ Silicon Labs สามารถเสียบเข้าคอมพิวเตอร์แล้วติดตั้งไดรฟเวอร์เป็น Virtual COM Port แล้วสามารถ 
   โปรแกรมตัวบอร์ดผ่าน Arduino IDE ได้ พร้อมวงจรอัพโหลดอัตโนมัติ ไม่ต้องกดปุ่ม Program และ Reset เพื่ออัพโหลด 
   บอร์ด ESPino32 เหมาะสำหรับการนำไปพัฒนางานชิ้นงาน Internet of Things เป็นอุปกรณ์ปลายทาง เพื่ออ่านค่าจากเซ็นเซอร์หรือส่งค่าควบคุมไปยังอุปกรณ์ผ่าน Wi-Fi หรือ Bluetooth สามารถนำไปใช้ได้ตั้งแต่การเรียนรู้จนใช้งานจริง

คุณสมบัติของตัวโมดูล ESP-WROOM-32 (*เฉพาะส่วน Wireless Module จาก Espressif Systems) 
     
     -Wi-Fi 
       o ช่วงความถี่การทำงาน 2.4 – 2.5 GHz 
       o รองรับโพรโตคอล 802.11 b/g/n (802.11n up to 150 Mbps) 
       o A-MPDU and A-MSDU aggregation a1.nd 0.4 uS guard interval support
     -Bluetooth 
       o รองรับโพรโตคอล Bluetooth 4.2 BR/EDR และ BLE 
       o NZIF receiver with -98 dBm sensitivity 
       o Class-1, class-2 and class-3 transmitter 
       o AFH 
       o CVSD and SBC 
    -Hardware 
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
- หมายเลข 1 หลอด LED ขา GPIO16 
- หมายเลข 2 โมดูล ESP-WROOM-32 (2.4 GHz Wi-Fi and Bluetooth Combo SoC) 
- หมายเลข 3 สวิตช์ RESET 
- หมายเลข 4 สวิตช์ PROGRAM 
- หมายเลข 5 ชิพ CP2104 (USB-to-Serial) 
- หมายเลข 6 หลอด LED สถานะไฟเลี้ยงโมดูล ESP แรงดัน 3.3 โวลต์ 
- หมายเลข 7 จัมพ์เปอร์เลือกแหล่งจ่ายจาก VREG (ผ่านวงจร Regulator จาก USB) หรือ VBAT (ไฟจากขา VBAT จาก 
คอนเนคเตอร์ P3) เข้าที่ VESP (ไฟเลี้ยงโมดูล ESP แรงดัน 3.3 โวลต์) ปกติให้ Jump ระหว่าง VREG กับ VESP และจ่ายไฟเลี้ยงผ่าน Micro USB 
- หมายเลข 8 พอร์ต Micro USB สำหรับจ่ายไฟเข้า VREG และต่อคอมพิวเตอร์เพื่อโปรแกรมตัวบอร์ด
![](https://img.live/images/2019/03/29/10.jpg)
![](https://img.live/images/2019/03/29/11.jpg)

### 3.Android Studio คือ

   Android Studio เป็นเครื่องมือพัฒนา IDE (ไอ ดี อี) หรือ Integrated Development Environment (อินทิ 
 เกรต ดีเวลลอปเม้นท์ เอนไวรอนเม้นท์) ที่ถูกสร้างขึ้นมาเพื่อการพัฒนาแอนดรอยด์แอปพลิเคชั่น บนพื้นฐานของแนวคิด 
 InteliJ IDEA(อินเทล ไอ เจ ไอดีอีเอ) คล้าย ๆ กับการทำงานของ Eclipse(อีคิปส์)และ Android ADT Plugin 
 (แอนดรอยด์ เอดีที ปลั๊กอิน) และเป็น IDE Tools (ไอ ดี เอ็ม ทูล) ล่าสุดจาก Google (กูเกิ้ล)  ไว้
 พัฒนาโปรแกรม Android (แอนดรอยด์)


### 4.การเชื่อมต่ออุปกรณ์กับโปรแกรม ardunio

    เราจะต้องทำการเชื่อมต่อกับอุปกรณ์ก่อน จึงจะสามารถใช้งานได้โดยวิธีดังนี้
  1. เริ่มต้นด้วยการเชื่อมต่ออุปกรณ์กับคอมพิวเตอร์
  2. เลือก Tool>Port>เลือก port ที่เราใช้เชื่อมต่อกับคอมพิวเตอร์
  3. upload เมื่อสำเร็จจะขึ้น done 

    การติดตั้ง ardunio
  1. เข้าเว็บ https://www.arduino.cc/en/Main/Software
  2. โหลด ardunio เวอร์ชั่นล่าสุด

    การติดตั้ง ESP32
  1. เปิดโปรแกรม
![](https://www.img.live/images/2019/04/24/3.png)
  2. เลือก file>Preference
![](https://www.img.live/images/2019/04/24/4..png)
  3. จากนั้นจะได้หน้าต่างแบบนี้ขึ้นมาในช่อง Additional Borads Manager URLs: ให้ใส่ https://dl.espressif.com/dl/package_esp32_index.json ลงในช่อง แล้วกด OK
![](https://www.img.live/images/2019/04/24/5.png)
  4. จากนั้นเลือก Tool>Board:>Boards Manager
![](https://www.img.live/images/2019/04/24/6.png)
  5. จากนั้นค้นหา esp32 แล้วกดปุ่ม Install
![](https://www.img.live/images/2019/04/24/7.png)
  6. วิธีการตรวจสอบว่า ESP32 ติดตั้งเรียบร้อยแล้วให้ไปที่ Tools > Borads: เลือก ThaiEasyElec’s ESPino32
![](https://www.img.live/images/2019/04/24/8.png)  
  7. เลือก Port ทำการ upload เมื่อขึ้น done แสดงว่า upload เสร็จสิ้นแล้ว

    การติดตั้ง Microgear
  1. Download Microgear จาก Github https://www.mx7.com/view2/BkuYvGcuEENn4kg8
![](https://img.live/images/2019/04/24/1.png)
  2. เมื่อ download เสร็จแล้ว ทำการแตกไฟล์
![](https://img.live/images/2019/04/24/2920b7.png)
  3. คัดลอกไปไว้ใน libraries ของ Arduino C:\Program Files (x86)\Arduino\libraries
![](https://img.live/images/2019/04/24/318be8.png)
  4. เข้าโปรแกรม Arduino เลือก File > Examples > เลือก Microgear ที่เราทำการติดตั้งไว้ (ESP32 Microgear) > Basic
![](https://www.mx7.com/view2/BkuYCpNs2HdtB2VP)
  5. จะแสดงหน้าจอนี้ขึ้นมา
![](https://www.mx7.com/view2/BkuYNp8APHGlmtT3)

    การเชื่อมต่ออุปกรณ์ ESP32 กับ netpie
  1. เข้า netpie 
![](https://img.live/images/2019/04/24/4.png)
  2. เลือก resources > freeboards
![](https://www.mx7.com/view2/BkvENwYvTe277w5H)
  3. กด add pane 
  4. ทำการแก้ไขต่างๆ เพื่อเชื่อมต่อกับ ESP32




