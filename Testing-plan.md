# 1. Bevezetés
A csapatunk egy közös megbeszélés keretében vitatta meg, hogy hogyan és miként fogjuk ellenőrizni azt, hogy minden funkcionális és biztonsági követelménynek megfelelünk-e. Ehhez első körben azt kellett eldöntenünk, hogy milyen technológiákat fogunk használni. Miután megismertük egymás preferenciáját, az alábbi közös döntést hoztuk meg:

* Backend: Spring keretrendszer
* Frontend: Angular keretrendszer
* CAFF Parser natív komponens: C++

# 2. Tesztelési terv
Az alábbi fejezetben ismertetjük, hogy az egyes komponensek esetén milyen szoftverek segítségével fogjuk a tesztelést elvégezni.

## 2.1 Backend
Mivel az alkalmazásunk backend-je Spring alapú lesz, és a csapatunk már korábban fejlesztett ilyen alkalmazást, így itt volt a legnagyobb egyetértés abban, hogy mit használjunk. Rövid megbeszélés után arra jutottunk, hogy a SonarQube-ot és a JUnit-ot fogjuk használni. 

A SonarQube egy nyílt forráskódú szoftver forráskód-minőség ellenőrzésére és követésére. Grafikonokat készít a forráskód olyan minőségi kritériumairól, mint a duplikált kód mennyisége, a kód szabványok betartása, unit tesztek mennyisége és az általuk lefedett forráskód, a forráskód komplexitása, esetleges hibák, dokumentáltság, valamint az architektúra. Mindezeket a mérési eredményeket több ellenőrzésen keresztül megtartja és az értékek változását is meg tudja jeleníteni.

A JUnit egy unittest-keretrendszer (egységteszt-keretrendszer) Java programozási nyelvhez. Egységtesztek karbantartására, csoportos futtatására szolgál ez a keretrendszer. A JUnit-teszteket gyakran a build folyamat részeként szokták beépíteni. A release akkor hibátlan, ha az összes teszt hibátlanul lefut.

## 2.2 Frontend
Frontend esetében nem volt sok korábbi tapasztalatunk tesztelést illetően, így itt egy kisebb kutatómunkával indítottunk. Végül úgy döntöttünk, hogy a Karma nevű npm csomagot fogjuk használni. A Karma, mint függőség kerül hozzárendelésre az alkalmazásunkhoz. Segítségével JavaScript kódot tudunk végrehajtani több valódi böngészőben is, így a tesztelésben tud segítséget nyújtani.

## 2.3 CAFF Parser natív komponens
A natív komponenst C++ nyelven fogjuk implementálni. Az órán tanultak szerint fuzzolnánk az afl szoftver segítségével, illetve megkeresnénk a memóriakezeléssel kapcsolatos hibákat. Utóbbit a valgrind szoftverrel oldanánk meg.
