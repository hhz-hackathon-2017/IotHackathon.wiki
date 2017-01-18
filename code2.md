`// This #include statement was automatically added by the Particle IDE.
#include "MQTT/MQTT.h"

// This #include statement was automatically added by the Particle IDE.
#include "InternetButton/InternetButton.h"

#define LEDGR0_1 11 //LED #11
#define LEDGR0_2 1 //LED #1
#define LEDGR1_1 2 //LED #2
#define LEDGR1_2 4 //LED #4
#define LEDGR2_1 5 //LED #5
#define LEDGR2_2 7 //LED #7

void callback(char* topic, byte* payload, unsigned int length);

//char *IOT_CLIENT = "d:6s67fk:photon:hhz-photon"; //Device1
char *IOT_CLIENT = "d:6s67fk:photon:hhz-photon2"; //Device2
char *IOT_HOST = "6s67fk.messaging.internetofthings.ibmcloud.com";  
//char *IOT_PASSWORD = "Fl*7sxTFDIy@va_FpI"; //Device1
char *IOT_PASSWORD = "48_eV@Mh8@WjVeB7dr"; //Device2
char *IOT_PUBLISH = "iot-2/evt/input/fmt/json";  
char *IOT_USERNAME = "use-token-auth";
InternetButton b = InternetButton();
InternetButton c = InternetButton();
int state=0;
bool rainbow_mode = false;
String msgBuffer = NULL;

MQTT client(IOT_HOST, 1883, callback);

void iotConnection(){
    //Connect Photon to Bluemix
    client.connect(IOT_CLIENT, IOT_USERNAME, IOT_PASSWORD);
    if (client.isConnected()) {
        //client.publish(IOT_PUBLISH, "{\"device\”: \"pauseState\"}"); //Device1
        client.publish(IOT_PUBLISH, "{\"device\”: \"physicalLike\"}"); //Device2
        if(msgBuffer != NULL){
            client.publish(IOT_PUBLISH, msgBuffer);
        }
        plog("Connection established...");
    }
}

void plog (String msg){
    Particle.publish(msg);
}

// recieve message
void callback(char* topic, byte* payload, unsigned int length) {
    char p[length + 1];
    memcpy(p, payload, length);
    p[length] = NULL;
    String message(p);
}

void initLED(int duration){
    RGB.control(true);
    for(int i=1; i<=12;i++){
        b.ledOn(i, i+i, i*2-i, i*2-2+i*3);
        delay(i*10);
    }
    delay(1000);
    for(int i=1; i<=255;i++){
        delay(2);
        b.setBrightness(i);
    }
    delay(1000);
    stateLEDOff();
}
void setup() {
    b.begin();
    //Set Pins
    pinMode(D0, OUTPUT);
    //LEDs
    initLED(500);
    // connect to the server
    iotConnection();
    plog("Init passed!");
    b.setBrightness(10);
}
void publish(String msg, int ledgroup, int wait){
    if (client.isConnected()){
        if(state==0){
            digitalWrite(D0, HIGH);
            
            msgBuffer = "{\"button\": \""+msg+"\"}";
            client.publish(IOT_PUBLISH, msgBuffer);
            switch(ledgroup){
                case 0:
                    b.ledOn(LEDGR0_1, 255, 0, 0);
                    b.ledOn(LEDGR0_2, 255, 0, 0);
                    RGB.color(255, 0, 0);
                    plog(msg+"-Button pressed!");
                    break;
                case 1:
                    b.ledOn(LEDGR1_1, 0, 0, 255);
                    b.ledOn(LEDGR1_2, 0, 0, 255);
                    RGB.color(0, 255, 0);
                    plog(msg+"-Button pressed!");
                    break;    
                case 2:
                    b.setBrightness(200);
                    b.ledOn(LEDGR2_1, 0, 255, 0);
                    b.ledOn(LEDGR2_2, 0, 255, 0);
                    RGB.color(0, 0, 255);
                    plog(msg+"-Button pressed!");
                    break;
                default:
                    plog(msg+"-Button pressed!");
                    plog("undefined buttonAction!");
                    RGB.color(255, 255, 255);
                    delay(100);
                    RGB.color(0, 0, 0);
                    delay(100);
                    RGB.color(255, 255, 255);
                    delay(100);
                    RGB.color(0, 0, 0);
                    delay(100);
                    RGB.color(255, 255, 255);
                    delay(100);
                    break;
            }
            state = 1;
        }
        client.loop();
    }
    delay(wait);
}
void stateLED(){
    b.ledOn(6, 255,255,255);
    delay(200);
    b.ledOff(6);
    delay(200);
}
void stateLEDOff(){
    b.ledOff(LEDGR0_1);
    b.ledOff(LEDGR0_2);
    b.ledOff(LEDGR1_1);
    b.ledOff(LEDGR1_2);
    b.ledOff(LEDGR2_1);
    b.ledOff(LEDGR2_2);
    RGB.color(0, 0, 0);
    digitalWrite(D0, LOW);
}
void stateDelayer(int wait){
    delay(wait);
    state = 0;
    delay(wait);
}
void loop() {
    if (client.isConnected()==false){
        iotConnection();
        msgBuffer=NULL;
    }
    stateDelayer(200);
    if (c.buttonOn(1)){
        //publish("wc", 0, 200);//Device1
        publish("dislike", 0, 200);//Device2
       
    /*Unused in Device2
    }else if(c.buttonOn(2)){
        publish("coffee", 1, 200);//Device1
    */
    }else if(c.buttonOn(3)){
        //publish("smoke", 2, 200);//Device1
        publish("like", 2, 200);//Device2
        
    /*}else if(c.buttonOn(4)){
        publish("Tada", 2, 200);*/
    }
    
    else{
        stateLEDOff();
    }
    stateLED();
    
}`