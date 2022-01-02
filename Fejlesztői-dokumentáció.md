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
Az első gondolat egy ipari robotkar kicsinyített mása volt. Ennek megépítése és programozása, illetve vezérlése. A projeckt 1db [Arduino Nano](https://store.arduino.cc/products/arduino-nano) chip működtetésével, és RC modellekhez használt akkumulátoros táplálással működik. A chip két különböző működési funkciót tartalmaz. A telefonnal való kapcsolódáshoz szükség volt egy [HC-05 bluetooth modulra](https://www.theengineeringprojects.com/2019/10/hc-05-bluetooth-module-pinout-datasheet-features-applications.html). Azért a HC-05ös modulra esett a választásom, mivel ebben a feladatban nem volt szükség a master-slave kapcsolat felcserélésére.(A HC-06-os modulnál áll fent ez a lehetőség, cserébe viszont kicsit drágább) A [robotkart](https://www.elektrobot.hu/termek.php?filename=5020.html&i=5020) lézer vágva, lapra szerelten szereztem be. 
## A futási környezet:
[Arduino IDE 1.8.16](https://www.arduino.cc/en/software) futtatására alkalmas operációs rendszer (min. Windows7).
Periféria igények: Egér, Billentyűzet.
## A fejlesztői környezet:
Az Arduino Nano-k felprogramozásához az [Arduino IDE 1.8.16](https://www.arduino.cc/en/software) nevű programozási környezetet használtam, mely C++ alapokon nyugszik. A program futtatásához a minimum követelmény a Windows 7-es operációs rendszer, én Windows 10-et használtam a project készítése folyamán. 

## Felhasznált elemek:
* [Robotkar](https://www.elektrobot.hu/termek.php?filename=5020.html&i=5020)
* [Próbapanel](https://www.hestore.hu/prod_10035535.html)
* [Arduino Nano](https://www.hestore.hu/prod_10042272.html)
* [HC-05 Bluetooth Modul](https://www.hestore.hu/prod_10035562.html)
* [Szervo Motorok](https://www.hestore.hu/prod_10031188.html)
* [MM Szalag kábelek](https://www.hestore.hu/prod_10035721.html)
* [MF Szalag kábelek](https://www.hestore.hu/prod_10035720.html)
* [Kapcsoló](https://www.hestore.hu/prod_10028127.html)

## Tápellátás, meghajtás:
A rendszernek a lelkét egy [6V-os, 700mAh-s RC járművekhez ajánlott akkumulátor](https://i.postimg.cc/7Yg6d4g2/269789710-4663501390370465-6339628043570653303-n.jpg) adja, amely kifejezetten erős működést biztosít a robotkar számára. A robot 4 db DS7.0-ás szervo motorral van ellátva, melyek maximális végkitérése 180°.

## A motorok elhelyezkedése:
A motorok csak bizonyos mozgási tartományban képesek mozogni, ez azért van így mivel túlfeszítés esetén az alkatrészek könnyen eltörhetnek.
<details>
  <summary>Motorok elhelyezkedése a robotkaron</summary>

![alt text](https://i.postimg.cc/VvqjBQp1/Motorok-elhelyezked-se.png)

</details>

## Működési vázlatok, jellemzők:

A projekt több részre széjjel bontható, lehet csak automatikus mozgású, lehet csak telefonnal vezérelhető, illetve lehet ezeknek a kombinációja. Ahhoz hogy ezeket a lehetőségeket elérjük különböző kapcsolásokra és különböző programokra van szükség, melyek itt láthatók:
<details>
  <summary>Automatikus vezérlés működési vázlata</summary>

![alt text](https://i.postimg.cc/4Nd0gS64/68747470733a2f2f692e706f7374696d672e63632f68744c34735a5a4d2f616c6170322e6a7067.jpg)

</details>

<details>
  <summary>Telefonos vezérlés működési vázlat</summary>

![alt text](https://i.postimg.cc/gc471W6B/68747470733a2f2f692e706f7374696d672e63632f4b6a4c476b3064362f626c756574686f6f74732e6a7067.jpg)

</details>

<details>
  <summary>Az összetett vezérlés működési vázlata</summary>

![alt text](https://i.postimg.cc/pdpV5CMP/kapcsolhat.png)

</details>

## Az algoritmusok és a kódok:
### Automatikus program
Az első programrész egy automatikus, előre meghatározott mozgási program lefutásáért felelős. A kar alap helyzetéből kiindulva elfordul, felveszi a kijelölt munkadarabot, majd azt a véghelyzetébe egy tárolóba helyezi el. Ez a program ciklikusan ismétlődik az indítástól a leállásig végtelenszer. A kódolás során az Arduino beépített Servo könyvtárát használtam fel a motorok kezelésére. A motorok elhelyezkedésük szerint lettek elnevezve.
<details>
  <summary>Automatikus vezérlés kódja</summary>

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
  //Motor bementijelek definiálása PIN(3-4-5-6)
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
</details>

### Telefonos vezérlésű program

Ennek a résznek a kivitelezése sokkal nehezebb volt mint elsőre gondoltam. Először is a kapcsolást, majd a kódot kellett megalkotni. Ezután egy telefonos applikációt kellett találni, mely képes összhangban működni a rendszerrel. A második kapcsolás, egy HC-05-s chippel lett kiegészítve, így létre tudott jönni a bluetooth kapcsolat. A [telefonos applikáció](https://drive.google.com/file/d/1CMS4IN4Hxd922cu4Q6afkjA03YsoZK6r/view) kizárólag Android környezetben futtatható. Ha a kapcsolat létrejött akkor az applikációban megjelenő 4 csúszkával szabadon tudjuk mozgatni az összes motort 180 fokban. A kódolás során az Arduino beépített Servo könyvtárát használtam fel a motorok kezelésére, illetve a SoftwareSerial könyvtárat a telefonos összeköttetéshez. A motorok itt is elhelyezkedésük szerint lettek elnevezve.

<details>
  <summary>Telefonos vezérlés kódja</summary>

```
#include <SoftwareSerial.h>
#include <Servo.h>

Servo felso, also, jobb, bal; // Motor nevek

int bluetoothTx = 10; // Bluetooth TXD a 10es kimenetre.
int bluetoothRx = 11; // Bluetooth RXD a 11es kimenetre.

SoftwareSerial bluetooth(bluetoothTx, bluetoothRx);

void setup(){
//Motor bementijelek definiálása PIN(3-5-6-9)
  felso.attach(3); 
  also.attach(5);
  jobb.attach(6);
  bal.attach(9);
//USB soros kapcsolata a számítógéppel.
  Serial.begin(9600);
//Bluetooth soros kapcsolata androidon.
  bluetooth.begin(9600);
}

void loop(){

//Átvitel a Bluetooth és az USB között.
  if(bluetooth.available()>=2 ){
    unsigned int servopos = bluetooth.read();
    unsigned int servopos1 = bluetooth.read();
    unsigned int realservo = (servopos1 *256) + servopos;
    Serial.println(realservo);
	//Felső motor mozgatása.
    if (realservo >= 1000 &&realservo <1180) {
      int servo1 = realservo;
      servo1 = map(servo1, 1000, 1180, 0, 180);
      felso.write(servo1);
      Serial.println("Servo 1 ON");
      delay(10);
    }
	//Alsó motor mozgatása.
    if (realservo >= 2000 &&realservo <2180) {
      int servo2 = realservo;
      servo2 = map(servo2, 2000, 2180, 0, 180);
      also.write(servo2);
      Serial.println("Servo 2 ON");
      delay(10);
    }
	//Jobb oldali motor mozgatása.
    if (realservo >= 3000 &&realservo <3180) {
      int servo3 = realservo;
      servo3 = map(servo3, 3000, 3180, 0, 180);
      jobb.write(servo3);
      Serial.println("Servo 3 ON");
      delay(10);
    }
	//Bal oldali motor mozgatása.
    if (realservo >= 4000&&realservo <4180) {
      int servo4 = realservo;
      servo4 = realservo;
      servo4 = map(servo4, 4000, 4180, 0, 180);
      bal.write(servo4);
      Serial.println("Servo 4 ON");
      delay(10);
    }
  }
}

```

</details>


### Az összetett, kapcsolható program
A végleges program amely bemutatásra is kerül, az előző két programnak az összekötése. Egy két állású kapcsolóval képesek vagyunk kapcsolni a robotkart a két programrész között. A kódolás során az Arduino beépített Servo könyvtárát használtam fel a motorok kezelésére, illetve a SoftwareSerial könyvtárat a telefonos összeköttetéshez. A motorok itt is elhelyezkedésük szerint lettek elnevezve.

<details>
  <summary>Az összetett vezérlés kódja</summary>

```
#include <SoftwareSerial.h>
#include <Servo.h>

Servo myservo1, myservo2, myservo3, myservo4; // szervo nevek

int bluetoothTx = 10; // bluetooth tx lába a 10-es pinre.
int bluetoothRx = 11; // bluetooth rx lába a 11-es pinre.

SoftwareSerial bluetooth(bluetoothTx, bluetoothRx);

//A gomb létrehozása bemenetként a 2-es pinen.
const int buttonPin = 2;
int buttonState = 0;

void setup() {
  pinMode(buttonPin, INPUT);
  myservo1.attach(3); //Alsó motor
  myservo2.attach(5); //Bal motor
  myservo3.attach(6); //Jobb motor
  myservo4.attach(8); //Felső motor
  //USB kapcsolódás
  Serial.begin(9600);
//Telefonos android kapcsolódás
  bluetooth.begin(9600);
}

void loop() {
  //A gomb állásának olvasása
  buttonState = digitalRead(buttonPin);
  // Ha a gomb feszültséget enged a 2-es pinre
  if (buttonState == HIGH) {
    //Akkor indul a telefonos vezérlés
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
 }else {
   //Különben loopolva automatikus módon megy végig a rendszer
  //Alaphelyzet
    myservo1.write(0);
    myservo2.write(150);
    myservo3.write(160);
    myservo4.write(100);
    delay(2500);
  //1. Irányba fordul.
    delay(2500);
    myservo1.write(90);
    myservo2.write(150);
    myservo3.write(160);
    myservo4.write(30);
//2. Lenyúl a blokkért.
    delay(2500);
    myservo1.write(90);
    myservo2.write(150);
    myservo3.write(70);
    myservo4.write(30);
//3.Megfogja a blokkot.
    delay(1000);
    myservo4.write(100);
    delay(1000);
//4. Felemeli a blokkot.
    myservo1.write(90);
    myservo2.write(150);
    myservo3.write(70);
    myservo4.write(100);
    delay(2500);
//5. Elfordul
    myservo1.write(90);
    myservo2.write(150);
    myservo3.write(160);
    myservo4.write(100);
    delay(2500);
//6. Tartja a blokkot.
    myservo1.write(180);
    myservo2.write(150);
    myservo3.write(160);
    myservo4.write(100);
    delay(2500);
//7. Helyére emeli a blokkot.
    myservo1.write(180);
    myservo2.write(150);
    myservo3.write(100);
    myservo4.write(100);
    delay(2500);
//8. Ledobja a blokkot.
    myservo1.write(180);
    myservo2.write(150);
    myservo3.write(100);
    myservo4.write(20);
    delay(1000);
//9.Alaphelyzet.
    myservo1.write(0);
    myservo2.write(150);
    myservo3.write(160);
    myservo4.write(30);
 }
}


```

</details>

### Az applikáció

Az applikáció nem saját kezűleg tervezett, csupán összehangolható a rendszerrel. A legtöbb telefonos robotvezérlő applikáció sajnálatos módon nem működik, az esetek 95%-ban kifagynak a csatlakozást követően. Az általam talált program a Creative Elektrrnics névre hallgat. Letisztult képpel tényleg csak a lényeget tartalmazza, a 4 motor 4 vezérlő csúszkáját, illetve azt, hogy az adott csúszka hány foknál tart. Az applikáció felépítése:

<details>
  <summary>Az applikáció</summary>

![alt text](https://i.postimg.cc/j2yVhhpG/telefon.png)

</details>


## Fellépő hibák a tesztelés során:
Először is a legszembetűnőbb hiba, a szerkezet stabilitása volt. Amennyiben túl nagy sebességgel mozgattam a kart, kilendült egyensúlyából és elrepült. Ezért rögzítenem kellett egy nehezebb laphoz, hogy ez ne forduljon elő. A következő hiba amivel szembe találtam magam, ha a kar túlságosan távolra nyúlik ki ( a jobb oldali szervo túlságosan kitér) akkor a robot nem tud elfordulni az alapjához képest, mivel leér a szerkezet forgó része az álló részhez. A harmadik hiba hogy a szerkezet nagyon zavarérzékeny a breadboard-os dugaszolós érintkezők miatt. Szerelhetőség szempontja miatt választottam ezt a megoldást, így ezen nem tudok sajnos segíteni. A legfőbb hiba ami a legtöbb időt igényelte a robotkar értékelhetetlen összeszerelési útmutatója, illetve az alkatrészek hiánya a kész csomagból, melyeket utólag kellett beszereznem. Továbbá a legfontosabb említésre méltó dolog, hogy az áramkör teljesen máshogy működik egy külső akkumulátorral, illetve ha USB-n keresztül tápláljuk meg. USB-s megtáplálás esetén a HC-05ös modul nem képes stabil kapcsolatba lépni a telefonnal, ez egy gyári hibája a chipnek.

## Működési vázlat, szimuláció online
A működési vázlatok nagy részét online raktam össze a [TinkerCad](https://www.tinkercad.com/dashboard?type=circuits&collection=designs) nevű weboldalon. Nagyon sok alkatrészt, eszközt és alapkapcsolást tartalmaz az oldal, kódokkal együtt. Remek szimulációs lehetőséget biztosít a legelső tesztelésekhez.

## Fejlesztési lehetőségek:
* A manuális vezérlése potméterekkel.
* Más, bonyolultabb automatikus kapcsolás készítése.

## Képek és videók a kész robotkarról:

<details>
  <summary>A képek</summary>

![alt text](https://i.postimg.cc/L88ByJj5/267543776-471105141241998-3589177639042823782-n.jpg)
![alt text](https://i.postimg.cc/sgHPb3Jc/269750151-896412657910294-8165492518318157261-n.jpg)
![alt text](https://i.postimg.cc/8CqRPw9f/269769874-988307572028935-619736628842994136-n.jpg)
![alt text](https://i.postimg.cc/3wyjTzSH/269974178-981393192465035-9029257157516981150-n.jpg)

</details>

<details>
  <summary>A videók</summary>
A videók minőségéért előre is elnézést kérek.

[Távirányított műküdés](https://youtu.be/wx9LytMrH1w)

[Automatikus működés](https://youtu.be/yOhbuZDjphs)

</details>

## Források

* [Szervo vezérlés](https://youtu.be/TkA2LJctU1c?list=LL)
* [Bluetooth-os irányítás](https://youtu.be/dZmM_bcPicc?list=LL)
* [Bluetooth modul alapok](https://youtu.be/dZmM_bcPicc?list=LL)


## Szerző:
* Név: Rádli Dorián
* Neptun kód: CLQQ5R
* E-mail: dorian.radli@gmail.com
* Tantárgy neve: Mikroelektromechanikai rendszerek
* Tantárgy kódja: GKNB_INTM020
* Oktató neve: Kajdocsi László

