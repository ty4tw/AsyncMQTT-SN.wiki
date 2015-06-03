MQTT, a lightweight, easy to implement protocol for M2M, has been getting a lot of attention lately.   
Because of the TCP/IP that MQTT uses, keeping session  is mandatory.    
In order to minimize battery consumption of a client device,  we need to **CONNECT** whenever send PUBLISH message.  
On the other hand, MQTT-SN works over sessionless protocol such as UDP,  CPU can be put to sleep to save power when there is no communication.    
MQTT-SN can be tried out easily, let me introduce you to a library.    
One of the most famous MQTT libraries is the **Paho** Library. However the one we will see here has a different design concept than Paho’s.     
Paho provides primitive and general functions, whereas this library provides **application framework** and **MQTT-SN gateway** for a specific purpose of the MQTT-SN client. Not for high performance application. It takes more than 2secs to publish message  with QoS2.    
**PUBLISH** along is enough to create an client application, no need to code SUBSCRIBE, SERCHGW, GWINFO, CONNECT and REGISTER.   
Non Blocking I/O enables asynchronous communication. While **PUBLISH** to transmit data, at the same time the subscribed  topic got executed when PUBLISH takes place. This also works on Arduino Ethernet (Flash 30KB, RAM 2KB) and Arduino with XBee as well.    
## Things you need: 
* Linux machine and the C ++ development environment
* Arduino Ethernet Rev3 and the Arduino IDE (1.6.4)    

## Things to create:    
* Clients over UDP, one for Linux and the other is for Aruduino.
* MQTT-SN Gateway over UDP    
    
## Test content:    
* Arduino client SUBSCRIBE to topic xxxx/onoff/arduino for turning on/off the LED light. When PUBLISH takes place with the boolean value, the LED light turns on/off. And topic xxxx/onoff/linux with False/True PUBLISH alternately.
* Linux client SUBSCRIBE to topic xxxx/onoff/linux for turning on/off LED light. Whenever PUBLISH with the boolean value, result in standard output “ON” or “OFF”.  With topic xxxx/onoff/arduino, PUBLISH alternately with True/False.
* Gateway takes these topics, converts between MQTT and MQTT-SN , realy between client and broker.     
  
>1. From the set-up, LED light on Arduino will flash, and Linux client will be ON/OFF and print out accordingly.    
2. Gateway will output a communication log into RAM simultaneously, display the log and you should be able to understand MQTT-SN protocol more easily.    

## Create Linux Client    
### step1. in Home Directory, download library from Github   
 
    $ git clone https://github.com/ty4tw/AsyncMQTT-SN.git  
    
in AsyncMQTT-SN/AsyncClient/src, you can find the source code Application.cpp and the library you need for AsyncMQTT-SN/AsyncClient/src/lib    
     
### step2. compile Application.cpp   
 
    $ cd AsyncMQTT-SN/AsyncClient 
    
if there is no error, copy the Client program.   
   
    $ make install   
    
execution module TomyAsyncClient is then copied to Home Directory.    
    
### step3. execute on Client   
  
    $ cd
    $ ./TomyAsyncClient        

At this point, Gateway is not ready so nothing actually happened. However if use wireshark to monitor, you can see that SEARCHGW messages have been sent over UDP.    
You can also uncomment line 66 and 67 of MqttsnClientApp.h and compile again. This will get you standard output of the message which was sent over UDP.   
     
![](https://qiita-image-store.s3.amazonaws.com/0/41752/c4b262bb-36f4-aa96-0b2e-59bcd62272e5.png)