# Összeszerelés
1. A DHT senzor kábeleire hozzuk rá megfelelő méretre darabolt zsugorcsövet (kb 2,5 cm)
2. Forrasszuk össze a megegyező színű tüskés kábeleket a DHT szeznor kábeleivel. 
3. Húzzuk a forrasztás fölé a zsugorcsövet, majd melegítsük rá úgy, hogy a forassztást eltakarja. (Melegítés történhet öngyújtóval vagy a forrasztó páka végével.)
***
4. Csatlakoztassuk az arduino uno-ra az ethernet panelt. 
5. Az ethernet panel 2-es pin-jébe csatlakoztassuk a DHT senzor sárga színű kábelét. Ezen fog történni a kommunikáció.
6. Az ethernet panel 5V pin-jébe csatlakoztassuk a DHT senzor piros színű kábelét. Ez biztosítja az áramellátást.
7. Az ethernet panel GND pin-jébe csatlakoztassuk a DHT senzor fekete színű kábelét. Ez biztosítja a testet.
***
8. Csatlakoztassunk az UTP kábelt az etehernet panel RJ45-ös aljzatába, majd csatlakoztassuk az USB kábelt az arduino USB portjához, de a számítógéphez ne, amíg az Arduino Studio nem lett telepítve!

# Telepítés/Fordítás
1. Töltsük le az arduino honlapjáról a számítógépünknek megfelelő Arduino Studio-t. (https://www.arduino.cc/en/Main/Software)
2. Telepítsük a programot. 
3. Csatlakoztassuk az arduino-t a számítógéphez.
4. Ellenőrizzük az eszközkezelőben, hogy megfelelő drivert sikerült e feltelepíteni.
![](https://github.com/mcgeri/mems-beadando/blob/master/Eszk%C3%B6zkezel%C5%91.PNG)
5. Indítsuk el az Arudino nevű programot.
6. Tools/Board menü alatt válasszuk ki az "Arduino/Genuino Uno"-t
7. Tools/Port menü alatt válasszuk ki azt a portot, ahol az Arduino eszköz neve szerepel.
8. Töltsük le az Ethernet, Blynk és DHT példakönyvtárakat a Sketch/Include Library/Library Manager alatt.
9. Keresőbe először írjuk be DHT kulcsszót. Telepítsük a DHT sensor library 1.2.2-es verzióját.
10. DHT írjuk át a keresőben Blynk-re majd telepítsük a Blynk 0.5.4-es verzióját.
11. Blynk-et írjuk át a keresőben Ethernet-re majd telepítsük az Ethernet 2.0.0-ás verzióját.
12. Töltsük le a SimpleTimer kiegészítőt. Az alábbi helyról: https://github.com/jfturcot/SimpleTimer (Clone or Download menü, majd download zip.)
13. Telepítsük az Arudino program Sketch/Include Library/Add .ZIP Library menüje alatt a letöltött zip kiválasztásával. 
14. Töltsük le a már elkészült programkódot, majd nyissuk meg az Arduino fordítóba. 
   * (https://github.com/mcgeri/mems-beadando/blob/master/Memsbeadando.ino) -> Thingspeak és Blynk 
   * (https://github.com/mcgeri/mems-beadando/blob/master/WandThink.ino) -> Thingspeak és webserver
15. #define DHTPIN 2 sor határozza meg, hogy a korábban 2-es pin-be dugott érzékelő jele itt fog érkezni. 
16. #define DHTTYPE DHT21 sor állítja be, hogy milyen eszközzel használjuk. Jelen esetben a DHT21.
17. char auth[] = "d8bfff1ed6cb40ab8197ffa5ac07c6bb"; sorban kell megadni a Blynk regisztrálásakor emailben kapott api kulcsot. 
18. String writeAPIKey = "P5JTDZFCHQTUQDL8";   sorban kell megadni a Thnigspeak regisztrálásakor kapott api kulcsot. Ez később is elérhető a weboldalukon.
19. Ezen beállítok megadása után jöhet a fordítás. Sketch/Upload menü elindulása után történik. 
20. Ha minden sikeres volt, akkor Toos/Serial Monitor elindítása után az alábbi péládhoz hasonló üzeneteket fogjuk kapni:
  1. Thingspeak és Blynk esetén:
   * Starting ethernet...192.168.28.128
   * Connecting to Blynk…
   * Connecting to ThingSpeak…
   * &field1=29.80&field2=27.40
   * Connecting to Blynk…
   * Connecting to ThingSpeak…
   * &field1=29.70&field2=27.30
   * Connecting to Blynk…
   * Connecting to ThingSpeak…
   * &field1=29.70&field2=27.40
 2. Thingspeak és webserver esetén:
   * Update temp/hum...
   * Refresh rate:60
   * Starting ethernet...192.168.28.122
   * Update temp/hum...
   * Temp:30.10  Hum:26.80
   * Adatkuldes a ThingSpeaknek
   * &field1=30.10&field2=26.80
   * Update temp/hum...
   * Temp:30.20  Hum:26.80
   * Adatkuldes a ThingSpeaknek
   * &field1=30.20&field2=26.80

21. Ellenőrizzük az adatokat a Thnigspeak weboldalán (és a Blynk alaklamzásban).
![](https://github.com/mcgeri/mems-beadando/blob/master/ThnigSpeakAdat.PNG)
22. Webserver-es verzió estén, a böngészőbe a soros porti monitoron visszakapott IP címet beírva az alábbi felületet látjuk:
![](https://github.com/mcgeri/mems-beadando/blob/master/weboldal.PNG)
Itt módosítható a frissítés gyakorisága és látható az aktuális utolsó adat, valamint a sikeres frissítések száma.


# Regisztráció
## Thnigspeak
1. Regisztráljon a [ThingSpeak](https://thingspeak.com/) weboldalon. https://thingspeak.com/
2. Hozzon létre egy új csatornát.
3. A csatornának adjon nevet, majd hozzon létre két mezőt a hőmérséklet és páratartalomnak. Menthető a csatorna beállításai.
![](https://github.com/mcgeri/mems-beadando/blob/master/ThnigSpeak.PNG)
4. Az elkészült csatorna API Keys menüje alatt a Write API Key mezőnél találjuk a programunkhoz szükséges kulcsot.+
5. A Public View menü-re kattintva majd ezt a linket megosztva ismerőseinkkel/barátainkkal is megoszthatjuk az adatokat.

## Blynk
1. töltse le az alkalmazást a készülékére.
   * [IOS](https://itunes.apple.com/us/app/blynk-control-arduino-raspberry/id808760481?ls=1&mt=8)
   * [Android](https://play.google.com/store/apps/details?id=cc.blynk)
2. Regisztráljon egy új felhasználót majd készítsen egy új projektet.
3. Project létrehozása után fogja megkapni a használathoz szükséges autentikációs kulcsot.
