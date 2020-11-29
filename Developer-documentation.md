**Fejlesztői dokumentáció – NullPointerException**

_BME-VIK, Számítógép-biztonság (VIHIMA06)_

_Csapattagok névsora:_

1. **Bedő Bence**
2. **Csordás Márk**
3. **Gál Norbert**
4. **Hargitai Tamás**
5. **Rácz Domán Attila**

1. **Specifikáció, alapvető követelmények meghatározása**

Egy open source alkalmazást készítettünk a félév során. Egy olyan online áruházat készítettünk, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftverünk támogatja a CAFF (CrySyS Animated File Format) formátumot. A rendszer tartalmaz egy http protokollon elérhető távoli szolgáltatást, valamint az ehhez tartozó webes klienst.

Mivel a rendszernek kétféle felhasználója is van (felhasználó, admin), ezért sokféle felhasználási szcenárióra kellett felkészítenünk. Így a következő követelmények teljesülésére figyeltünk a fejlesztés során:

- felhasználóknak kell tudni regisztrálni és belépni
- felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
- felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
- a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

1. **Biztonsági követelmények, és az azoknak való megfelelés**

A webáruházat felhasználók és adminisztrátorok használják, velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. A rendszer működtetéséhez szükség van a felhasználók és adminisztrátorok adatainak tárolására, valamint az egyes CAFF fájlokra. A tárolt adatok és fájlok között kapcsolatot is kell létesíteni: a felhasználókat összekötjük a feltöltött CAFF fájlokkal. A webáruház, mint szoftver, biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg.

1. A felhasználók a személyes adataikat csak ők maguk, és az adminisztrátorok ismerhetik meg.  A felhasználók adatai adatbázisban vannak tárolva, azokhoz más semmilyen módon nem férhet hozzá.
2. A felhasználók csak a saját személyes adataikat módosíthatják.  Más felhasználó adataihoz felhasználók nem férnek hozzá, szerep alapú hozzáférést valósítottunk meg a szoftverünkben.
3. Csak az adminisztrátor módosíthat adatokat és törölhet CAFF fájlokat.  Adminisztrátor szerepkörrel engedélyeztük a felhasználók adataihoz való hozzáférést, illetve a CAFF fájlok törlését.
4. A felhasználók folyamatosan tölthetnek fel és le, valamint kommentelhetnek a CAFF fájlokhoz.  A webáruház http protokollon elérhető szolgáltatásként folyamatosan működik.
5. A felhasználók csak bejelentkezés után tölthetnek fel és le, illetve kereshetnek CAFF fájlokat.  A letöltés, illetve a feltöltés is ellenőrizzük, hogy be van-e jelentkezve a felhasználó.
6. Az adminisztrátorok csak bejelentkezés után módosíthatnak adatokat, illetve törölhetnek adatokat, CAFF fájlokat.  A felhasználók adataihoz való hozzáférés, illetve törlés csak bejelentkezés után van engedélyezve.
7. Mind a CAFF fájlok keresése, le- és feltöltése, módosítása, kommentek írása szerepkörhöz kötött tevékenység.  A szoftverben minden műveletnél szerepkör alapú authentikációt, illetve authorizációt valósítottunk meg.

1. **Futási környezet leírása, telepítési útmutató**

Ebben a fejezetben bemutatjuk a szoftverünk használatának alapvető lépéseit, illetve leírjuk a futási környezetet. Alfejezetekben mutatjuk be az egyes komponensekhez tartozó installációs lépéseket.

**III/A Frontend**

A projektünkhöz webes klienst készítettünk, Angular alapokon. Azért esett az Angularra a választás, mert a csapatból korábban már többen fejlesztettünk ebben a technológiában, és ezt láttuk a legjobban kivitelezhetőnek. A frontend futtatásához fontos, hogy a backend már el legyen indítva. Erre azért van szükség, mert a frontend a backend portjára proxyzik át.

A frontend futtatásához a következők telepítése és rendelkezésre állása szükséges:

- Node Package Manager

A frontend gyökerében állva (_webshop-ui_) ki kell adni az _npm install_ parancsot, amely telepíti a projekt függőségeit. Ezután az _npm start_ paranccsal tudjuk futtatni a projektet. A parancsok tetszőlegesen kiadhatóak parancssorból, vagy egy támogatott IDE-ből is (pl.: Visual Studio Code).

**III/B Parser és backend**

A CAFF fájlok feldolgozásáért felelős parsert C++ nyelven implementáltuk. A forráskódból makefile segítségével _dll_ kiterjesztésű fájlt készítettünk, és ezt használtuk a backendnél Java Native Interface (JNI) segítségével. A backend Spring Boot alapokon készült el. Akárcsak a frontendnél, a választást itt is a korábbi tapasztalat indokolta. Az adatokat adatbázisban tároljuk, ehhez a sebességet, és az adatok feletti kontrollt megfontolva saját, lokális adatbázist készítettünk.

A parser elkészítéséhez és a backend futtatásához a következők telepítése és rendelkezésre állása szükséges:

- MinGW
- MinGW (64-bit)
- JDK 11.0.9, vagy frissebb verziójú
- Maven
- MySQL Community Server

Első lépésként a dll-t kell legenerálnunk a parser komponensből. Ehhez adjuk ki a _make_ parancsot a _Parser\_cpp_ könyvtárban. A legenerált dll-t másoljuk be a Java telepítési könyvtárának _bin_ mappájába. Ezután a projekt backend gyökerében (_SzamBiztWebshop_) adjuk ki a mvn clean package parancsot, majd a generált JAR fájlt a target mappából futtassuk az alábbi paranccsal: _java -jar SzamBiztWebshop-0.0.1-SNAPSHOT.jar_

Az adatbázishoz a MySQL Command Line kliens segítségével férhetünk hozzá a legegyszerűbben.

1. **Tesztelés megvalósítása**