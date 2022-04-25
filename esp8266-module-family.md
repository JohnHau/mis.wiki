https://www.electroschematics.com/wp-content/uploads/2015/02/esp8266-datasheet.pdf

https://www.esp8266.com/wiki/doku.php?id=esp8266-module-family


How to Program ESP32 with Arduino IDE?
https://www.electronicshub.org/esp32-arduino-ide/

Description
The ESP8266 WiFi Module is a self contained SOC with integrated TCP/IP protocol stack that can give any microcontroller access to your WiFi network. The ESP8266 is capable of either hosting an application or offloading all Wi-Fi networking functions from another application processor. Each ESP8266 module comes pre-programmed with an AT command set firmware, meaning, you can simply hook this up to your Arduino device and get about as much WiFi-ability as a WiFi Shield offers (and that’s just out of the box)! The ESP8266 module is an extremely cost effective board with a huge, and ever growing, community.

![image](https://user-images.githubusercontent.com/43105907/165029081-7ee926f9-25e5-4344-ba32-972192cb1759.png)









Modules

Most common modules ESP-NN seem to come from AI-Thinkers vendor. Espressif Systems themselves have produced the ESP-WROOM-02 Wi-Fi Module.

All Modules by AI-Thinker : see http://wiki.ai-thinker.com/_media/esp8266/esp8266_module_list.png

推荐型号 (Green) : Recommended Model
停产型号 (Gray) : Discontinued Model
Product Specification : http://wiki.ai-thinker.com/esp8266/docs

User Manual : http://wiki.ai-thinker.com/_media/esp8266/a000um01a3.pdf

There are also modules from other vendors, such as :

Olimex, see https://www.olimex.com/Products/IoT/,
Wireless-tag, see http://www.wireless-tag.com/index.php/Product/dis/33.html
Qilianer, see http://en.qilianer.com/product/28032.html
Smarttime.cn, see http://www.smartline.com.cn/


and other unknown vendors are starting to become available.

Apparently new versions of older modules are appearing with larger flash sizes. To check the flash size of your module:

# esptool.py –port /dev/ttyUSB0 –baud 115200 flash_id
Connecting…
Manufacturer: c8
Device: 4013
Then check out the combo at https://code.coreboot.org/p/flashrom/source/tree/HEAD/trunk/flashchips.h:

manufacturer c8 is GigaDevice and device 4013 is GD25Q40, which is a 4Mbit=512KByte device
manufacturer ef is Winbond (ex Nexcom) and device 4016 is W25Q32, which is a 32Mbit=4MByte device

![image](https://user-images.githubusercontent.com/43105907/165027966-53cb735b-add7-4577-b9b7-84810aac13e6.png)

![image](https://user-images.githubusercontent.com/43105907/165028021-a469c987-68e4-427e-b9c1-7b6c01616e2a.png)

![image](https://user-images.githubusercontent.com/43105907/165028057-5a76fa41-b796-405a-ae85-7412b7b2661f.png)

![image](https://user-images.githubusercontent.com/43105907/165028087-e9988967-5df2-424e-bf46-885f1de2c306.png)

![image](https://user-images.githubusercontent.com/43105907/165028117-3fcff5be-b3da-4eab-a7c9-ed965be37d3f.png)

![image](https://user-images.githubusercontent.com/43105907/165028145-8daffc58-089d-4089-b6b3-bf3d976130a7.png)

![image](https://user-images.githubusercontent.com/43105907/165028178-dc5388c1-d4fe-427a-ac77-86b9a38f28d2.png)

![image](https://user-images.githubusercontent.com/43105907/165028214-6fec012f-8a8c-42aa-9bbc-2af627157199.png)

![image](https://user-images.githubusercontent.com/43105907/165028252-dde05ef1-0ee8-463d-8773-e910b064834e.png)

![image](https://user-images.githubusercontent.com/43105907/165028298-540ed64a-9064-4623-a1f8-874031115b12.png)

![image](https://user-images.githubusercontent.com/43105907/165028348-1a099e20-879d-4346-8f19-7829b03257f8.png)

![image](https://user-images.githubusercontent.com/43105907/165028374-4e950419-419a-4cf6-8e23-11617f6924f2.png)

![image](https://user-images.githubusercontent.com/43105907/165028396-dd7759a0-4e72-43e9-8e4b-0314bc7979b7.png)

![image](https://user-images.githubusercontent.com/43105907/165028425-93429b93-8f24-408d-8794-898508d8cb28.png)

![image](https://user-images.githubusercontent.com/43105907/165028453-807c69fc-aa5b-4c5f-9f58-36302e1579c4.png)

![image](https://user-images.githubusercontent.com/43105907/165028480-712979ca-a78f-4823-b75e-5876fd5829db.png)

Note:This is not an EU CE declaration of conformity, This is a test pass certificate from a third party test company that has no official standing. An official EU DoC must be made by the manufacturer not a third party. Also note safety standard EN60950 does not exist, and has not for many many years. The R&TTE directive quoted ceased to be valid in 2016. These comments and similar apply to a lot of the certificates on this page.

![image](https://user-images.githubusercontent.com/43105907/165028544-710e6f6b-2248-4ee2-a199-5328a4964aa0.png)

![image](https://user-images.githubusercontent.com/43105907/165028569-7ec6bb56-76ee-4b62-9ff7-2f300e246156.png)

![image](https://user-images.githubusercontent.com/43105907/165028617-c6d8471c-b52f-4889-88f9-1285fe0f99b5.png)

![image](https://user-images.githubusercontent.com/43105907/165028644-bc2bfc20-305f-4f6a-9f8c-6aa8d91ed641.png)

![image](https://user-images.githubusercontent.com/43105907/165028676-08795ce3-d777-4e98-a34b-2efa2059ec58.png)

![image](https://user-images.githubusercontent.com/43105907/165028711-79d60c1c-0e6c-4609-8923-3547e78a6588.png)

![image](https://user-images.githubusercontent.com/43105907/165028753-e5a84598-0778-4c60-9321-f594682f0a43.png)

![image](https://user-images.githubusercontent.com/43105907/165028764-813aa2e3-b8cc-4bb6-8c23-873b4537afe7.png)

![image](https://user-images.githubusercontent.com/43105907/165028798-0e882ac8-31de-48de-9eba-5b29d39e6ae5.png)

![image](https://user-images.githubusercontent.com/43105907/165028839-8f63105b-7500-43c6-ab19-f21b7add73de.png)

![image](https://user-images.githubusercontent.com/43105907/165028869-b3621b3b-b7c8-4173-b1bd-6fcfd758c746.png)

Summary Table

![image](https://user-images.githubusercontent.com/43105907/165028925-d251244e-546c-4dde-a81e-8480eae2b8ba.png)

![image](https://user-images.githubusercontent.com/43105907/165028953-a7258730-008c-40ed-b5e8-a7cf40375e58.png)
