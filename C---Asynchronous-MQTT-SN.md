# Let's try MQTT-SN !

MQTT, a lightweight, easy to implement protocol for M2M, has been getting a lot of attention lately.   
Because of the TCP/IP that MQTT uses, keeping session  is required.    
In order to minimize battery consumption of a client device,  **CONNECT** whenever **PUBLISHI** is required.  
On the other hand, MQTT-SN works over sessionless protocol such as UDP,  CPU can be put to sleep to save power when there is no communication.
