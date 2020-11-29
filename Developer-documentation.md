# **Specifikáció, alapvető követelmények meghatározása**

Egy open source alkalmazást készítettünk a félév során. Egy olyan online áruházat implementáltunk, amiben egyedi formátumú animált képeket lehet vásárolni. A szoftverünk támogatja a CAFF (CrySyS Animated File Format) formátumú fájlok feldolgozását, illetve megjelenítését az oldalon. A rendszer tartalmaz egy http protokollon elérhető távoli szolgáltatást, valamint egy ehhez tartozó webes klienst.

Mivel a rendszernek kétféle felhasználója is van (felhasználó, admin), ezért sokféle felhasználási szcenárióra kellett felkészülnünk. Így a következő követelmények teljesülésére figyeltünk a fejlesztés során:

- felhasználóknak kell tudni regisztrálni és belépni
- felhasználóknak kell tudni CAFF fájlt feltölteni, letölteni, keresni
- felhasználóknak kell tudni CAFF fájlhoz megjegyzést hozzáfűzni
- a rendszerben legyen adminisztrátor felhasználó, aki tud adatokat módosítani, törölni

# **Biztonsági követelmények, és az azoknak való megfelelés**

A webáruházat felhasználók és adminisztrátorok használják, velük kerülhet interakcióba a rendszer. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. A rendszer működtetéséhez szükség van a felhasználók és adminisztrátorok adatainak tárolására, valamint az egyes CAFF fájlokra. A tárolt adatok és fájlok között kapcsolatot is kell létesíteni: a felhasználókat összekötjük a feltöltött CAFF fájlokkal. A webáruház, mint szoftver, biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg.

**Követelmény**: A felhasználók a személyes adataikat csak ők maguk, és az adminisztrátorok ismerhetik meg.

**Megoldás**: A felhasználók adatai adatbázisban vannak tárolva, azokhoz más semmilyen módon nem férhet hozzá.


**Követelmény**: A felhasználók csak a saját személyes adataikat módosíthatják. 

**Megoldás**: Más felhasználó adataihoz felhasználók nem férnek hozzá, szerep alapú hozzáférést valósítottunk meg a szoftverünkben.


**Követelmény**: Csak az adminisztrátor módosíthat adatokat és törölhet CAFF fájlokat.

**Megoldás**: Adminisztrátor szerepkörrel engedélyeztük a felhasználók adataihoz való hozzáférést, illetve a CAFF fájlok törlését.


**Követelmény**: A felhasználók folyamatosan tölthetnek fel és le, valamint kommentelhetnek a CAFF fájlokhoz.

**Megoldás**: A webáruház http protokollon elérhető szolgáltatásként folyamatosan működik.


**Követelmény**: A felhasználók csak bejelentkezés után tölthetnek fel és le, illetve kereshetnek CAFF fájlokat.

**Megoldás**: A letöltésnél, illetve a feltöltésnél is ellenőrizzük, hogy be van-e jelentkezve a felhasználó.


**Követelmény**: Az adminisztrátorok csak bejelentkezés után módosíthatnak , illetve törölhetnek adatokat, CAFF fájlokat.

**Megoldás**: A felhasználók adataihoz való hozzáférés, illetve törlés csak bejelentkezés után van engedélyezve.


**Követelmény**: Mind a CAFF fájlok keresése, le- és feltöltése, módosítása, kommentek írása szerepkörhöz kötött tevékenység.

**Megoldás**: A szoftverben minden műveletnél szerepkör alapú authentikációt, illetve authorizációt valósítottunk meg.

A szerepkörrel történő azonosítást a Spring Security segítségével oldottuk meg. A _SecurityConf.java_ fájlban található az implementáció. Itt oldottuk meg az egyes végpontok engedélyezését, és letiltását is. Az AuthenticationManagerBean-t használtuk az autentikáció megvalósításához.

Ezen felül további biztonsági szempontokat is figyelembe vettünk: az e-mail cím minden felhasználónál egyedinek kell lennie, a jelszót hashelve tároljuk BCryptPassworEncoder segítségével, illetve adatbázisnál az alapértelmezett jelszót lecseréltük. Admin felhasználót a backend első indításakor készítünk. Az admin felhasználóval az _ADMIN@ADMIN.ADMIN_ email címmel, és a _123userPassword!200_ jelszóval van lehetőség belépni.

# **Futási környezet leírása, telepítési útmutató**

Ebben a fejezetben bemutatjuk a szoftverünk használatának alapvető lépéseit, illetve leírjuk a futási környezetet. Alfejezetekben mutatjuk be az egyes komponensekhez tartozó installációs lépéseket.

## Frontend

A projektünkhöz webes klienst készítettünk, Angular alapokon. Azért esett az Angularra a választás, mert a csapatból korábban már többen fejlesztettünk ebben a technológiában, és ezt láttuk a legjobban kivitelezhetőnek. A frontend futtatásához fontos, hogy a backend már el legyen indítva. Erre azért van szükség, mert a frontend a backend portjára proxyzik át.

A frontend futtatásához a következők telepítése és rendelkezésre állása szükséges:

- Node Package Manager

A frontend gyökerében állva (_webshop-ui_) ki kell adni az _npm install_ parancsot, amely telepíti a projekt függőségeit. Ezután az _npm start_ paranccsal tudjuk futtatni a projektet. A parancsok tetszőlegesen kiadhatóak parancssorból, vagy egy támogatott IDE-ből is (pl.: Visual Studio Code).

## Parser és backend

A CAFF fájlok feldolgozásáért felelős parsert C++ nyelven implementáltuk. A forráskódból makefile segítségével _dll_ kiterjesztésű fájlt készítettünk, és ezt használtuk a backendnél Java Native Interface (JNI) segítségével. A backend Spring Boot alapokon készült el. Akárcsak a frontendnél, a választást itt is a korábbi tapasztalat indokolta. Az adatokat adatbázisban tároljuk, ehhez a sebességet, és az adatok feletti kontrollt megfontolva saját, lokális adatbázist készítettünk.

A parser elkészítéséhez és a backend futtatásához a következők telepítése és rendelkezésre állása szükséges:

- MinGW
- MinGW (64-bit)
- JDK 11.0.9, vagy frissebb verziójú
- Maven
- MySQL Community Server

Első lépésként a dll-t kell legenerálnunk a parser komponensből. Ehhez adjuk ki a _make_ parancsot a _Parser\_cpp_ könyvtárban. A legenerált dll-t másoljuk be a Java telepítési könyvtárának _bin_ mappájába. Ezután a projekt backend gyökerében (_SzamBiztWebshop_) adjuk ki a mvn clean package parancsot, majd a generált JAR fájlt a target mappából futtassuk az alábbi paranccsal: _java -jar SzamBiztWebshop-0.0.1-SNAPSHOT.jar_

Az adatbázishoz a MySQL Command Line kliens segítségével férhetünk hozzá a legegyszerűbben. Azért, hogy a nagyméretű CAFF fájlokat tudjuk tárolni, az adatbázis elindításakor a következő parancsot szükséges kiadni: _SET GLOBAL max_allowed_packet=1073741824;_

# Tesztelés megvalósítása
A C++ parser komponensnél a memóriaszivárgást _valgrind_ segítségével ellenőríztük. Először ugyan volt memóriaszivárgás, de javítva a forráskódon sikerült elérnünk, hogy a szoftver ne találjon felszabadítatlan memóriaterületet.
![](https://i.ibb.co/0YpPhPK/128364523-215114380015703-3725837255724980322-n.png)
![](https://i.ibb.co/d7MqmpM/128304993-1017980645387609-2052335187029400746-n.png)
![](https://i.ibb.co/cJdzYMK/122765685-394497748269487-6438909583036081614-n.png)
A backend teszteléséhez a JUnit keretrendszert használtuk fel. Egységteszteket írtunk, amelyek a legfontosabb funkciókat tesztelik:
* **testGetPosts**: azt teszteli, hogy működik-e az összes caff posztot visszaadó függvény.
* **testGetCaffById**: azt teszteli, hogy működik-e egy adott caff posztot az ID alapján visszaadó függvény.
* **testDeletePost**: azt teszteli, hogy ha nem létező ID-jű caff posztot akarunk törölni, akkor a megfelelő kivételt kapjuk-e.
* **testUploadPost**: azt teszteli, hogy a caff fájlt feltöltő függvény működik-e.
* **testGetCaffByTitle**: azt teszteli, hogy működik-e egy adott caff posztot a cím alapján visszaadó függvény.
* **testGetUsers**: azt teszteli, hogy működik-e az összes felhasználót visszaadó függvény.

# Példaképek a projektről
![](https://i.ibb.co/kBbbN2t/pic1.png)
![](https://i.ibb.co/cQCfvKd/pic2.png)