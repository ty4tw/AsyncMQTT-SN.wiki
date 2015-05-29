## Client Application Framework    
First block is a declaration part.    
All client applications have same codes.
    
    #ifdef ARDUINO`
    #include <lib/MqttsnClientApp.h>
    #include <lib/MqttsnClient.h>
    #include <SPI.h>
    #include <Ethernet.h>
    #include <EthernetUdp.h>
    #else
    #include "lib/MqttsnClientApp.h"
    #include "lib/MqttsnClient.h"
    #endif
    
    #if defined(ARDUINO) && (defined(DEBUG_NW) || defined(DEBUG_MQTTSN) || defined(DEBUG))
    #include <SoftwareSerial.h>
    SoftwareSerial debug(8, 9);
    #endif
        
    using namespace std;
    using namespace tomyAsyncClient;
    extern MqttsnClient* theClient;      
    
Next block sets configuration parameters for XBee and UDP.    

    /*============================================
     *
     *      MQTT-SN Client Application
     *
     *===========================================*/
     #ifdef NETWORK_XBEE
     XBEE_APP_CONFIG = {
        {
            "client01",     //ClientId
            38400,          //Baudrate
            0,              //Serial PortNo (for Arduino App)
            "/dev/ttyUSB0"  //Device (for linux App)
        },
        {
            300,            //KeepAlive
            true,           //Clean session
            false,          //EndDevice
            "ty4tw@github/willTopic",    //WillTopic   or 0   DO NOT USE NULL STRING "" !
            "willMessage"   //WillMessage or 0   DO NOT USE NULL STRING "" !
        }
     };
    #endif

    #ifdef NETWORK_UDP
    UDP_APP_CONFIG = {
        {
      	    "LinuxClient",      //ClientId
            {225,1,1,1},        // Multicast group IP
            1883,               // Multicast group Port
            {0,0,0,0},          // Local IP     (for Arduino App)
            12001,              // Local PortNo
            {0,0,0,0,0,0}       // MAC address  (for Arduino App)
        },
        {
            300,            //KeepAlive
            true,           //Clean session
            false,          //EndDevice
            "willTopic",    //WillTopic   or 0   DO NOT USE NULL STRING "" !
            "willMessage"   //WillMessage or 0   DO NOT USE NULL STRING "" !
        }
    };
    #endif

Next block declares the topic string constant.    

    /*------------------------------------------------------
     *             Create Topic
     *------------------------------------------------------*/
    const char* topic1 = "ty4tw@github/onoff/arduino";
    const char* topic2 = "ty4tw@github/onoff/linux";    

Next block      

    /*------------------------------------------------------
     *             Tasks invoked by Timer
     *------------------------------------------------------*/

    static bool onoffFlg = true;

    void task1(void){
        printf("TASK1 invoked\n");
        Payload* pl = new Payload(10);
        onoffFlg = !onoffFlg;
        pl->set_bool(onoffFlg);
        PUBLISH(topic2,pl,2);
    }

    void task2(void){
        printf("TASK2 invoked\n");
    }

    /*---------------  List of task invoked by Timer ------------*/

    TASK_LIST = {//TASK( const char* topic, executing duration in second),
                 TASK(task1,15),
                 TASK(task2,20),
                 END_OF_TASK_LIST
                };

Next block defines     

    /*------------------------------------------------------
     *       Tasks invoked by PUBLISH command Packet
     *------------------------------------------------------*/

    int on_publish(Payload* payload){
        printf("ON_PUBLISH invoked.  ");
        INDICATOR_ON(payload->get_bool(0));
        return 0;
    }

    /*------------ Link Callback to Topic -------------*/

    SUBSCRIBE_LIST = {//SUB(topic, callback, QoS=0or1),
                      SUB(topic2, on_publish, 1),
                      END_OF_SUBSCRIBE_LIST
                     };

Next block defines the function for interruption. The block is for Arduino.  
  
    /*------------------------------------------------------
     *            Tasks invoked by INT0 interruption
     *------------------------------------------------------*/
    void interruptCallback(void){

    }


Next block defines initial function of the application.    
    
    /*------------------------------------------------------
     *            setup() function
     *------------------------------------------------------*/
     void setup(void){

     }

