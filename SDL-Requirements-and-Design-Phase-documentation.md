# 1. Bevezetés
A félév során egy open source alkalmazást kell elkészíteni csapatokban. A projekt célja a tanult módszerek alkalmazása a gyakorlatban, egy biztonságkritikus szoftver teljes tervezési, fejlesztési, és tesztelési folyamatának az elvégzése. Egy olyan online áruházat kell készíteni, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftvernek a CAFF (CrySyS Animated File Format) formátumot kell támogatnia. A teljes rendszer kell, hogy tartalmazzon egy HTTP(S) protokollon elérhető távoli szolgáltatást, valamint az ahhoz tartozó webes vagy mobil klienst.


# 2. Követelmények
## 2.1 Funkcionális követelmények
Mivel a rendszernek kétféle felhasználója (felhasználók, adminisztrátorok) is lesz, sokféle felhasználási szcenárióra kell felkészíteni. A legfontosabb felhasználási szcenáriókat az 1. ábra foglalja össze.

* felhasználóknak kell tudni regisztrálni és belépni
* felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
* felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
* a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

![1, ábra](https://i.ibb.co/SNmCTnK/elso-abra.png)

1. ábra: A rendszer felhasználási szcenáriói

## 2.2 Biztonsági követelmények és célok
A funkcionális követelmények ismeretében nagy vonalakban fel tudjuk vázolni a rendszert és annak környezetét, ahogy azt a 2. ábra mutatja. A webáruházat felhasználók és adminisztrátorok használják, velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. Az ábrán ezt szaggatott piros vonallal jelezzük. A rendszer működtetéséhez szükség lesz a felhasználók és adminisztrátorok adatainak tárolására, valamint az egyes CAFF fájlokra. A tárolt adatok és fájlok között kapcsolatot is kell létesíteni: a felhasználókat össze kell tudnunk kötni a feltöltött CAFF fájlokkal. A webáruház, mint szoftver, biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg.

* Bizalmasság (Confidentiality): 
A felhasználók a személyes adataikat csak ők maguk, és az adminisztrátorok ismerhetik meg. 
* Integritás (Integrity):
A felhasználók csak a saját személyes adataikat módosíthatják.
Csak az adminisztrátor módosíthat adatokat és törölhet CAFF fájlokat.
A felhasználók csak a megvásárolt fájlokat tölthetik le.
* Elérhetőség (Availability):
A felhasználók folyamatosan tölthetnek fel és le, valamint kommentelhetnek a CAFF fájlokhoz.
* Autentikáció (Authentication):
A felhasználók csak bejelentkezés után tölthetnek fel és le, illetve kereshetnek CAFF fájlokat.
Az adminisztrátorok csak bejelentkezés után módosíthatnak adatokat, illetve törölhetnek adatokat, CAFF fájlokat.
* Autorizáció (Authorization):
Mind a CAFF fájlok keresése, le- és feltöltése, módosítása, kommentek írása szerepkörhöz kötött tevékenység.
* Auditálás (Auditing):
A felhasználók és adminisztrátorok tevékenységét naplózni kell.

![2. ábra](https://i.ibb.co/1fZSNGv/masodik-abra.png)

2. ábra: A CAFF webshop és környezet
## 2.3 Threat Assessment
A threat assessment két nagyobb elemből áll össze: assetek azonosítása és assetekre leselkedő veszélyek (threat) azonosítása. Az assetek azonosításához iteratívan kell elemeznünk a rendszer use case-eit, figyelembe véve a biztonsági követelményeket. A veszélyek megállapításához a STRIDE keretrendszer nyújt segítséget.
### 2.3.1 Assetek megállapítása
A felhasználók négyfajta use case-ben jelennek meg: CAFF fájl letöltése, CAFF fájl feltöltése, CAFF fájl keresése, CAFF fájlhoz megjegyzés írása. A biztonsági követelmények kielégítéséhez azonban újabb use case merül fel velük kapcsolatban: bejelentkezés. A felhasználókkal kapcsolatos use case-eket a 3. ábra foglalja össze. Az ábrán az egyes tevékenységek közötti megkötéseket is ábrázoljuk: a különböző tevékenységek előtt szükség van arra, hogy a felhasználó bejelentkezzen.
A use case-ek alapján megállapíthatjuk a megvalósításukhoz szükséges asseteket. Egyrészt kelleni fognak szerverek, fizikai gépek, amin a szoftvereket futtathatjuk. A távoli elérést biztosítandó, hálózati eszközökre is szükségünk lesz. A use case alapján egyféle emberi assetet tudunk meghatározni: a felhasználó.
A rendszer felületét böngészőben fogjuk megjeleníteni a felhasználók számára. Mivel minden tevékenység bejelentkezéshez kötött, szükségünk lesz egy autentikációt megvalósító komponensre. Ennek a komponensnek szüksége van a felhasználók adataira, ezt egy adatnázisban fogjuk tárolni. A CAFF fájlok feltöltéséhez és letöltéséhez két assetre is szükségünk van: tárolnunk kell a CAFF fájlokat egy adatbázisban, illetve a felhasználókat össze kell kötnünk ezekkel a fájlokkal. Az asseteket összefoglaló adatfolyam diagramot a 5. ábra mutatja.
A adminok számára biztosítani kell az adatok törlését, adatok módosítását, CAFF fájlok törlését, illetve a bejelentkezést. A megállapított use case-eket a 4. ábra szemlélteti.
Az adminisztrátori use case-ek elemzése során új assetekkel és/vagy adatfolyamokkal egészítjük ki a 5. ábrát. Az adatok módosítására, adatok törlésére, CAFF fájlok törlésére kell koncentrálnunk. Ehhez a use case-hez egy új emberi asset tartozik, az adminisztrátor. Az adatfolyamok szintjén a CAFF fájlok törlése egy újfajta interakciót jelent a képkezelővel, ezért egy új elemet veszünk fel az oda érkező lehetséges kérések közé. Az adatfolyamok szintjén az adatok törlése, módosítása újfajta interakciókat jelent a felhasználói adatkezelővel, ezért egy új elemeket veszünk fel az oda érkező lehetséges kérések közé.

![3. ábra](https://i.ibb.co/WgRThKs/harmadik-abra.png)

3. ábra: Felhasználóhoz köthető use case-ek

![4. ábra](https://i.ibb.co/FgYkb9G/negyedik-abra.png)

4. ábra: Adminisztrátorhoz köthető use case-ek

![5. ábra](https://i.ibb.co/FqDCb3N/otodik-abra.png)

5. ábra: A rendszer adatfolyam ábrája

### 2.3.2 Támadó modell kidolgozása
A támadó modell kidolgozásához számba kell vennünk az egyes assetek potenciális gyengeségeit és az azokra leselkedő veszélyeket. A veszélyforrások rendszerezéséhez segítséget nyújt a STRIDE keretrendszer, melynek elemei a következők:
Megszemélyesítés
Hamisítás
Tevékenységek letagadása
Információ szivárgás
Szolgáltatás-megtagadás
Jogosultsági szint emelése

Megszemélyesítéssel kapcsolatos veszélyek forrása lehet bármelyik külső szereplő, akivel interakcióba lépünk: elképzelhető, hogy a támadók felhasználónak vagy adminisztrátornak adják ki magukat és az ő nevükben próbálnak meg kéréseket intézni a rendszerhez.
Felhasználó megpróbál CAFF fájlt törölni pedig azt csak az adminisztrátor tehetné meg.
A felhasználó megpróbál adatokat módosítani, pedig azt csak adminisztrátor tehetné meg.
A felhasználó megpróbál hozzáférni más felhasználók adataihoz, pedig csak az adminisztrátorok férhetnek hozzá.

Hamisítással kapcsolatos veszélyekre kell felkészülnünk a belső folyamatok, adattárak és az adatfolyamok megvalósítása során. A belső folyamatokat sokféleképpen támadhatják pl. implementációs sérülékenységek kihasználásával megváltoztathatják a támadók a komponensek viselkedését. Az adattárak kompromittálása során hamis adatokat helyezhetnek el az adatbázisokban, pl. jogtalanul megváltoztathatják az egyes felhasználók szerepköreit vagy felhasználók beszerezhetnek olyanok CAFF fájlokkal amelyeket nem vettek meg. Az adatfolyamok esetében a komponensek közötti kérések és válaszok manipulációjáról beszélhetünk. Amennyiben a támadók hozzáférnek a webszerver és az autentikációs szerver közötti hálózathoz, akkor megpróbálhatják a hálózati csomagokban utazó kéréseket és válaszokat manipulálni. Megpróbálhatnak például sikertelen autentikációt úgy módosítani, hogy az sikeresnek tűnjön.

A tevékenységek letagadása akkor történik, amikor az alkalmazás vagy a rendszer nem követi nyomon vagy nem naplózza a felhasználók tevékenységeit megfelelően. Ez lehetővé teszi a rosszindulatú manipulációt vagy új műveletek azonosításának meghamisítását. Az ilyen fajta támadás során téves adatok kerülhetnek a naplófájlokba. Ha ez a támadás megtörténik, a naplófájlokban tárolt adatok érvénytelennek vagy félrevezetőnek tekinthetők. Tehát a kommunikáció során garantálni kell a származás eredetét.

Az információ szivárgás során olyan információ osztunk meg, vagy szerzünk meg amelyet nem lenne szabad. Ez főként a bizalmasságot és az integrációt érinti. Ez azt jelenti, hogy hozzáférhetünk akár felhasználó nevek listájához, különböző személyes adatokhoz, fájl struktúrákhoz, üzleti adatokhoz, vagy akár a weboldal technológia vagy infrastruktúrai részleteihez. Jelen projektünkben, ez azt jelenti, hogy akár a nem felhasználók férnek hozzá felhasználói szintű adatokhoz, vagy esetleg a felhasználók adminisztrátori szintű adatokhoz.
Felmerülhet az, is hogy esetleg felhasználók számára láthatók a különböző technológiai megvalósítások, például ha a weboldalon explicit vannak megemlítve vagy láthatók adatbázis táblák nevei, sorainak és oszlopainak nevei hibaüzenetekben, vagy esetleg IP címek, vagy adatbázis hitelesítő adatok. Fontos, hogy teljesen elkülönítsük a belső privát és külső publikus tartalmakat. Valamint meghatározzuk, mely adatokat kell érzékenyen kezelni.
Továbbá fontos megvizsgálni azokat a helyeket, ahol bizalmassági szint lépés merül fel, generikus hibaüzeneteket kell használnunk ahol csak lehet, valamint különösen ellenőrizni kell, hogy nem maradt e hibajavító vagy diagnosztikai funkció bekapcsolva.

Szolgáltatás-megtagadással járó támadásra kell felkészülnünk az alkalmazásunk megvalósítása során, hogy elkerüljük a rendszer részleges vagy teljes megbénulását és megakadályozzuk, hogy a felhasználók számára elérhetetlenné váljon az alkalmazás. Az alkalmazás szervert fel kell készíteni ezekre a támadásokra. Fontos, hogy detektáljuk a lehetséges támadásokat és ilyen esetekben biztosítsuk ezek elhárítását. pl.: Ha az alkalmazásunkat kiszolgáló szerverre indokolatlanul gyorsan érkeznek a kérések egy adott ip-címről akkor tagadjuk meg az adott cím felőli kiszolgálást. Alkalmazáson belül korlátozzuk, hogy egy felhasználó milyen gyakran küldhet kéréseket. Gyanús felhasználói viselkedés bann-al járhat.

A jogosultsági szint emelése az egyik legnagyobb veszélyforrás lehet egy többfelhasználós, rendszerben. Ez a veszély akkor áll fenn, ha az ezt végrehajtó személynek alapértelmezetten nem lenne szabad végrehajtani ezt a műveletet, ám valamilyen külső vagy belső támadás következtében erre lehetősége adódik. Például a webáruházban a felhasználónak lehetősége van adminisztrátori jogosultságot adni saját magának, és ezzel olyan műveleteket tud végrehajtani, amit korábban csak admin tudott. Így szabadon módosíthat, illetve törölhet felhasználói adatokat. Ebből láthatjuk, hogy a biztonsági, illetve adatvédelmi követelmények egyből kompromittálva lennének. Ez a veszély akkor is előfordulhat, ha az adminisztrátor nem kellően óvatos, és olyan embernek emeli meg a jogosultságát, akinek a legfőbb célja, hogy kárt tegyen a rendszerben. Így ezt a veszélyforrást legkönnyebben kellő körültekintéssel, és megfelelő védelmi mechanizmusok alkalmazásával a legkönnyebb kivédeni.


## 2.4 Szükséges biztonsági funkcionalitások
A biztonsági követelmények kielégítéséhez többféle biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. A szükséges biztonsági funkcionalitások listáját a biztonsági követelmények és a use-casek elemzésével kaphatjuk meg. Először is a webáruház használatához autentikációt kell megvalósítanunk. Általánosságban az autentikáció lehet jelszó alapú, hardver token alapú vagy biometrikus azonosításra épülő autentikáció. Mivel a webáruházzal böngészőn keresztül léphetnek interakcióba a felhasználók, ezért úgy döntöttünk, hogy jelszó alapú autentikációt fogunk megvalósítani. A felhasználókhoz kétféle szerepkört tudunk meghatározni: egyszerű felhasználó, illetve adminisztrátor. Az egyes tevékenységek csak bizonyos szerepkörbe tartozó felhasználók számára érhetőek el, ezért az tevékenységek elvégzése előtt ellenőriznünk kell, hogy az adott felhasználó jogosult-e, pl. CAFF fájl törlésére. Emiatt szerep alapú autorizációs mechanizmust kell implementálnunk. Az adminisztrátorok tevékenységét csak részben korlátozzák a biztonsági követelmények: hozzáférhetnek, módosíthatnak, és törölhetnek személyes adatokat, bejelentkezhetnek a webáruházba, illetve CAFF fájlokat törölhetnek. Az ő és a többi felhasználó elszámoltathatóságához fontos a tevékenységek naplózása. A felhasználók személyes adatait és az autentikációhoz szükséges jelszót védenünk kell szivárgás és illetéktelen hozzáférés ellen. Ezért a személyes adatokat titkosítanunk kell tárolás es átvitel során, a jelszavakat pedig biztonságosan kell tárolnunk (hashelés). A felhasználói fiókok biztonságához jelszó policyt dolgozhatunk ki (pl. hány és milyen típusú karakterből álljon a jelszó, milyen gyakran kelljen azt cserélni).

# 3. Architektúra tervek
A rendszer struktúráját komponens diagramon, viselkedését pedig szekvencia diagramon keresztül szemléltetjük.
## 3.1 A rendszer struktúrája

![6. ábra](https://i.ibb.co/Svw7R0L/hatodik-abra.png)

6. ábra: A webáruház komponens diagramja

A rendszer több komponensből áll, amiket a 6. ábra szemléltet. A rendszer összesen 10 interfészt nyújt a felhasználók számára:
* Regisztráció: Ezen az interfészen keresztül tudnak a felhasználók saját felhasználói fiókot létrehozni.
* Bejelentkezés: A felhasználók ezen az interfészen keresztül tudnak bejelentkezni a rendszerbe.
* Adatok módosítása: Az adminok ezen az interfészen keresztül tudnak felhasználó adatokat módosítani.
* Adatok törlése: Az adminok ezen az interfészen keresztül tudnak felhasználó adatok törölni.
* Adatok lekérése: Az adminok ezen az interfészen keresztül tudnak felhasználói adatokat lekérdezni.
* CAFF fájl feltöltése: A felhasználók ezen az interfészen keresztül tudnak új CAFF fájlokat feltölteni.
* CAFF fájl letöltése: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokat letölteni.
* CAFF fájl törlése: Az adminok ezen az interfészen keresztül tudnak CAFF fájlokat törölni.
* CAFF fájl keresése: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokat keresni.
* CAFF fájlhoz megjegyzés írása: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokhoz megjegyzéseket írni.

## 3.2 A rendszer viselkedése
A rendszer viselkedésének tervezéséhez minden use-case-et egy szekvencia diagrammal mutatunk be.
### 3.2.1 Felhasználói use-case-ek szekvencia diagramjai:
Regisztráció
![7. ábra](https://i.ibb.co/YdBM8PB/hetedik-abra.png)







Bejelentkezés
![8. ábra](https://i.ibb.co/pR8Bc6n/nyolcadik-abra.png)




















CAFF fájl letöltése
![9. ábra](https://i.ibb.co/cDhxWGx/kilencedik-abra.png)

CAFF fájl feltöltése
![10. ábra](https://i.ibb.co/RTWFTfZ/tizedik-abra.png)


CAFF fájlok keresése
![11. ábra](https://i.ibb.co/dJsCNQZ/tizenegyedik-abra.png)


CAFF fájlokhoz megjegyzés írása
![12. ábra](https://i.ibb.co/zsnm1Gj/tizenkettedik-abra.png)







### 3.2.2 Admin use-case-ek szekvencia diagramjai:
Bejelentkezés
![13. ábra](https://i.ibb.co/gJS91Lz/tizenharmadik-abra.png)

















Adatok módosítása
![14. ábra](https://i.ibb.co/fFcsZrg/tizennegyedik-abra.png)











Adatok törlése
![15. ábra](https://i.ibb.co/hZgGMY0/tizenotodik-abra.png)
