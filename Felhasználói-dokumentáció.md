# Arduino Nano vezérlésű, szervohajtásos robotkar felhasználói dokumentáció.
## Feladat
Egy 4 szervohajtásos robotkar automatikus mozgásának programozása vagy a robotkar telefonnal való irányítása.
## A futási környezet:
* [Arduino IDE 1.8.16](https://www.arduino.cc/en/software) futtatására alkalmas operációs rendszer (min. Windows7).
* Periféria igények: Egér, Billentyűzet.
* Telefon operációs rendszere: Android
* Szükséges applikáció: [Applikáció](https://drive.google.com/file/d/1CMS4IN4Hxd922cu4Q6afkjA03YsoZK6r/view).
## Beüzemelés:
Csatlakoztatjuk a robot mind két Arduino Nano vezérlőegységét a laptopunkhoz.  Ellenőrizzük a kapcsolatokat, ha mind a két Nano vörösen világít, illetve a HC-05 modul pirosan villog, akkor a kapcsolatok megfelelők.
## Használat
A roboton található kapcsoló elbillentése a megfelelő irányba. Ha az automatikus irányba kapcsoljuk, a robot egy automatikus mozgást fog végrehajtani. Ha a manuális vezérlés irányába kapcsoljuk, telefonon bluetooth kapcsolatot bekacsoljuk és csatlakozunk a HC-05 nevű lehetőséghez. Ezután elindítjuk az alkalmazást, alkalmazáson belül ellenőrizzük a bluetooth kapcsolatot, majd a csúszkák segítségével vezéreljük a robot motorjait.
## Hibák
* A motorok nem megfelelő pozícionálása hatására a fa alkatrészek elrepedhetnek/eltörhetnek.
* Hosszú időtartamú használat után a csavarok kilazulhatnak, ezáltal széteshet a szerkezet.
* A robotkar túl nagy sebességű mozgatás hatására sérülhet, elrepedhet/eltörhet.
## Működési minta:
* [Automatikus működés videó]()
* [Telefonos vezérlés videó]()
