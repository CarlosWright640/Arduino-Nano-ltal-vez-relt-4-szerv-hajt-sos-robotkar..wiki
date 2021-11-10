# Arduino Nano vezérlésű, szervohajtásos robotkar fejlesztői dokumentáció.

## Specifikációk, követelmények:
Arduino vagy Raspberry Pi alapú mikroelektromechanikai rendszer létrehozása.
### Értékelési szempontok:
* Elégtelen: nem felel meg a minimális kritériumoknak, akár tartalmilag vagy minőségben
* Elégséges: viszonylag egyszerűbb a feladat, és készül hozzá fejlesztői dokumentáció és használati útmutató
* Közepes: bonyolultabb a feladat, amely kiegészül még valamilyen mérő/adatgyűjtő rendszerrel (adatbázis) és egyaránt készül hozzá fejlesztői dokumentáció és használati útmutató
* Jó: a közepes szint elvárásait még ki kell egészíteni valamilyen adatvizualizálási rendszerrel
* Jeles: a jó osztályzat elvárásait még ki kell egészíteni valamilyen plusz kommunikációs csatornával. Ez lehet pl.: tweet, facebook post, email notification, push üzenet a telefonon, stb. (csak a képzelet szabhat határokat)

## Tervezési fázis:
Az első gondolat egy ipari robotkar kicsinyített mása volt. Ennek megépítése és programozása, illetve vezérlése. A projeckt 2db [Arduino Nano](https://store.arduino.cc/products/arduino-nano) chip működtetésével, USB táplálással működik. A két chip két különböző programot tartalmaz. A telefonnal való kapcsolódáshoz szükség volt egy [HC-05 bluetooth modulra](https://www.theengineeringprojects.com/2019/10/hc-05-bluetooth-module-pinout-datasheet-features-applications.html). A [robotkart](https://www.elektrobot.hu/termek.php?filename=5020.html&i=5020) lézer vágva, lapra szerelten szereztem be. 

## A fejlesztői környezet:
Az Arduino Nano-k felprogramozásához az [Arduino IDE 1.8.16](https://www.arduino.cc/en/software) nevű programozási környezetet használtam, mely C++ alapokon nyugszik. A program futtatásához a minimum követelmény a Windows 7-es operációs rendszer, én Windows 10-et használtam a project készítése folyamán. 

## Az algoritmusok és a kódok:
### Automatikus program
Az első Arduino Nano egy automatikus, előre meghatározott mozgási program lefutásáért felelős. A kar alap helyzetéből kiindulva elfordul, felveszi a kijelölt munkadarabot, majd azt a véghelyzetébe egy tárolóba helyezi el. Ez a program ciklikusan ismétlődik az indítástól a leállásig végtelenszer. A kódolás során az Arduino beépített Servo könyvtárát használtam fel a motorok kezelésére. A motorok elhelyezkedésük szerint lettek elnevezve.
<details>
  <summary>Automatikus mozgás kódja</summary>

```
#include <Servo.h>

//Motorok definiálása
Servo jobb;
Servo also;
Servo felso;
Servo bal;

//Motor pozíciók
int motorPoz=0;
void setup(){
  //Motor bementijelek definiálása PIN(3-5-6-9)
  jobb.attach(6);
  also.attach(4);
  felso.attach(5);
  bal.attach(3);
//Alaphelyzet
  also.write(0);
  bal.write(150);
  jobb.write(160);
  felso.write(70);
  
}
//Alaphelyzet
void loop(){
//1. Irányba fordul.
    delay(2500);
    also.write(90);
    bal.write(150);
    jobb.write(160);
    felso.write(30);
//2. Lenyúl a blokkért.
    delay(2500);
    also.write(90);
    bal.write(150);
    jobb.write(70);
    felso.write(30);
//3.Megfogja a blokkot.
    delay(1000);
    felso.write(100);
    delay(1000);
//4. Felemeli a blokkot.
    also.write(90);
    bal.write(150);
    jobb.write(70);
    felso.write(100);
    delay(2500);
//5. Elfordul
    also.write(90);
    bal.write(150);
    jobb.write(160);
    felso.write(100);
    delay(2500);
//6. Tartja a blokkot.
    also.write(180);
    bal.write(150);
    jobb.write(160);
    felso.write(100);
    delay(2500);
//7. Helyére emeli a blokkot.
    also.write(180);
    bal.write(150);
    jobb.write(100);
    felso.write(100);
    delay(2500);
//8. Ledobja a blokkot.
    also.write(180);
    bal.write(150);
    jobb.write(100);
    felso.write(20);
    delay(1000);
//9.Alaphelyzet.
    also.write(0);
    bal.write(150);
    jobb.write(160);
    felso.write(30);
}
```

<details>

### Telefonos vezérlésű program

Ennek a résznek a kivitelezése sokkal nehezebb volt mint elsőre gondoltam. Először is a kapcsolást, majd a kódot kellett megalkotni. Ezután egy telefonos applikációt kellett találni, mely képes összhangban működni a rendszerrel. A második Nano, egy HC-05-s chippel lett kiegészítve, így létre tudott jönni a Bluethoot kapcsolat. A [telefonos applikáció](https://drive.google.com/file/d/1CMS4IN4Hxd922cu4Q6afkjA03YsoZK6r/view) kizárólag Android környezetben futtatható. Ha a kapcsolat létrejött akkor az applikációban megjelenő 4 csúszkával szabadon tudjuk mozgatni az összes motort 180 fokban.

<details>
  <summary>Automatikus mozgás kódja</summary>

```
#include <SoftwareSerial.h>
#include <Servo.h>

Servo myservo1, myservo2, myservo3, myservo4; // servo name

int bluetoothTx = 10; // bluetooth tx to 10 pin
int bluetoothRx = 11; // bluetooth rx to 11 pin

SoftwareSerial bluetooth(bluetoothTx, bluetoothRx);

void setup(){
  myservo1.attach(3); // attach servo signal wire to pin 9
  myservo2.attach(5);
  myservo3.attach(6);
  myservo4.attach(9);
//Setup usb serial connection to computer
  Serial.begin(9600);
//Setup Bluetooth serial connection to android
  bluetooth.begin(9600);
}

void loop(){

//Read from bluetooth and write to usb serial
  if(bluetooth.available()>=2 ){
    unsigned int servopos = bluetooth.read();
    unsigned int servopos1 = bluetooth.read();
    unsigned int realservo = (servopos1 *256) + servopos;
    Serial.println(realservo);
    if (realservo >= 1000 &&realservo <1180) {
      int servo1 = realservo;
      servo1 = map(servo1, 1000, 1180, 0, 180);
      myservo1.write(servo1);
      Serial.println("Servo 1 ON");
      delay(10);
    }
    if (realservo >= 2000 &&realservo <2180) {
      int servo2 = realservo;
      servo2 = map(servo2, 2000, 2180, 0, 180);
      myservo2.write(servo2);
      Serial.println("Servo 2 ON");
      delay(10);
    }
    if (realservo >= 3000 &&realservo <3180) {
      int servo3 = realservo;
      servo3 = map(servo3, 3000, 3180, 0, 180);
      myservo3.write(servo3);
      Serial.println("Servo 3 ON");
      delay(10);
    }
    if (realservo >= 4000&&realservo <4180) {
      int servo4 = realservo;
      servo4 = realservo;
      servo4 = map(servo4, 4000, 4180, 0, 180);
      myservo4.write(servo4);
      Serial.println("Servo 4 ON");
      delay(10);
    }
  }
}

```

<details>