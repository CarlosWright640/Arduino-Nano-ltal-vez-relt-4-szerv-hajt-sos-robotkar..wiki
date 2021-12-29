# Arduino Nano vezérlésű, szervohajtásos robotkar felhasználói dokumentáció.
## Feladat
Egy 4 szervohajtásos robotkar automatikus mozgásának programozása vagy a robotkar telefonnal való irányítása.
## A futási környezet:
* [Arduino IDE 1.8.16](https://www.arduino.cc/en/software) futtatására alkalmas operációs rendszer (min. Windows7).
* Periféria igények: Egér, Billentyűzet.
* Telefon operációs rendszere: Android
* Szükséges applikáció: [Applikáció](https://drive.google.com/file/d/1CMS4IN4Hxd922cu4Q6afkjA03YsoZK6r/view).

## Működési vázlatok és programok:

* Automatikus működés:
<details>
  <summary>Automatikus mozgás működési vázlata</summary>

![alt text](https://i.postimg.cc/4Nd0gS64/68747470733a2f2f692e706f7374696d672e63632f68744c34735a5a4d2f616c6170322e6a7067.jpg)

</details>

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

* Telefonos vezérlés
<details>
  <summary>Telefonos vezérlés működési vázlat</summary>

![alt text](https://i.postimg.cc/gc471W6B/68747470733a2f2f692e706f7374696d672e63632f4b6a4c476b3064362f626c756574686f6f74732e6a7067.jpg)

</details>

<details>
  <summary>Telefonos irányítás kódja</summary>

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


## Beüzemelés:
A választott működési vázlat alapján összerakjuk a kapcsolást. Ellenőrizzük a kapcsolatokat, ha a Nano vörösen világít, illetve a HC-05 modul pirosan villog, akkor a kapcsolatok megfelelők.
## Használat
A robot működését a kapcsolóval tudjuk befolyásolni, melynek két állása van. Ha az automatikus irányba kapcsoljuk (1), a robot egy automatikus mozgást fog végrehajtani. Ha a manuális vezérlés irányába kapcsoljuk (2), telefonon bluetooth kapcsolatot bekacsoljuk és csatlakozunk a HC-05 nevű lehetőséghez.(Általános jelszó: 1234) Ezután elindítjuk az alkalmazást, alkalmazáson belül ellenőrizzük a bluetooth kapcsolatot, majd a csúszkák segítségével vezéreljük a robot motorjait.
## Fizikai hibák
* A motorok nem megfelelő pozícionálása hatására a fa alkatrészek elrepedhetnek/eltörhetnek.
* Hosszú időtartamú használat után a csavarok kilazulhatnak, ezáltal széteshet a szerkezet.
* A robotkar túl nagy sebességű mozgatás hatására sérülhet, elrepedhet/eltörhet.

## Applikációs hibák:
* BrokenPipe: Ellenőrizze a HC-05-ös modul csatlakozásait, a Nano-t NE USB-n keresztül táplálja, hanem külső áramforrással.
* Connection Lost: Ellenőrizze a telefon és a HC-05 kapcsolatát, újra csatlakozást igényel a rendszer.

## Működési minta:
* [Automatikus működés videó]()
* [Telefonos vezérlés videó]()

## Szerző:
* Név: Rádli Dorián
* Neptun kód: CLQQ5R
* E-mail: dorian.radli@gmail.com
* Tantárgy neve: Mikroelektromechanikai rendszerek
* Tantárgy kódja: GKNB_INTM020
* Oktató neve: Kajdocsi László

