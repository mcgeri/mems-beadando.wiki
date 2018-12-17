# Tervezési fázis

1. Az eszközök adottak voltak ezért ehhez kerestem megoldást az adatok rögzítésére. A meglévő eszközök mérete kompakt és ára kicsi. Így nem kerül túl nagy kiadásba.
2. Az adatok rögzítésére sok lehetőség van. Az interneten keresgélve minden képen olyan választottam, ami online elérhető és más hálózatból is lekérdezhető. 
***
3. A thingspeak rendelkezik online felülettel. A grafikonok egyedire szabhatóak és létezik rajta publikus csatorna, ahol az adatok másokkal is megoszthatóak. 
4. A Blynk ugyan nem érhető el böngészőn keresztül, de a mobilos alkalmazásuk a két legnagyobb platformra megjelent, ingyenes és könnyen kezelhető. 
***
5. A program kapott egy webes felületet, a jelenleg minimális információkat jelenít meg. 

# Jelenlegi megoldás előnyei
1. Költséghatékony megoldás.
2. Külső érzékelő pontosabb mint a panelra szerelt társai.
3. Kis méret és áram fogyasztás.
4. Alkatrészek könnyen beszerezhetőek.
5. Az arduino rendelkezik egy nagy közösségi hátérrel és nagyon sok példa program elérhető a témában.

# Fejlesztési lehetőség

1. Legfőbb probléma az uno kicsi memória mérete okozza. Így a 3 funkció nem rakható össze egy kódban, mert nem lehet ráfordítani. Első lépésként az uno-t egy magára cserélném. 
2. Mai világban senki nem szeret látni kábeleket a házában ezért az ethernet boardot egy ESP8266-os wifi-s modulra cserélném.
3. Megá-ra cserélés esetén a saját webserver is tovább fejleszthető lenne. 
4. Az áramellátást az USB helyett elemre cserélni (tölthető vagy akkumulátor).