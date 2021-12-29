# Arduino Nano vezérlésű, szervohajtásos robotkar felhasználói dokumentáció.
## Feladat
Egy 4 szervohajtásos robotkar automatikus mozgásának programozása vagy a robotkar telefonnal való irányítása.
## A futási környezet:
* [Arduino IDE 1.8.16](https://www.arduino.cc/en/software) futtatására alkalmas operációs rendszer (min. Windows7).
* Periféria igények: Egér, Billentyűzet.
* Telefon operációs rendszere: Android
* Szükséges applikáció: [Applikáció](https://drive.google.com/file/d/1CMS4IN4Hxd922cu4Q6afkjA03YsoZK6r/view).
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

