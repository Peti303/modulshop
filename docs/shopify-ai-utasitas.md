# Utasítás a Shopify AI-nak (Sidekick)

Másold be az alábbi szöveget a Shopify adminban a Sidekicknek. Ha egyszerre túl hosszú, add oda szakaszonként (1–5).

---

Szia! Ez a bolt egy kitalált elektronikai webáruház, a neve **Module**. Dizájnreferenciának készül, ezért nem maradhat benne semmilyen más bolt neve, szövege vagy adata. Kérlek, hajtsd végre pontosan az alábbiakat. Terméket NE törölj és NE hozz létre, csak a meglévőket írd át. Ha valamit nem tudsz megcsinálni, a végén sorold fel.

## 1. Bolt adatai
- **Áruház neve** (Beállítások → Áruház adatai): `Module`
- **Kezdőlap címe** (Online áruház → Beállítások → Cím és metaleírás): `Module – elektronikai alkatrészek és modulok`
- **Kezdőlap metaleírása:** `Fejlesztőpanelek, szenzorok, kijelzők, erősítők és műszerek budapesti raktárról. A 10 óráig leadott rendelést még aznap feladjuk.`
- Az áruház e-mail-címét és a feladó nevét ne módosítsd. Ha a feladó neve tartalmazza a „modulshop” szót, írd át erre: `Module`.
- A myshopify-címet (`modulshop-hu-dd1b00hc.myshopify.com`) ne próbáld megváltoztatni, az nem módosítható.

## 2. Mind a 8 termék: közös teendők
Minden terméknél:
- **Gyártó (Vendor):** `Module`
- **Vonalkód (Barcode/GTIN):** töröld, maradjon üres.
- **Képek alternatív szövege:** az új terméknév (1. kép: a név; további képek: a név + „– 2. kép”, „– 3. kép”).
- **SEO-cím:** az új terméknév + ` – Module`. **SEO-leírás:** a leírás első mondata.
- **URL-azonosító (handle):** az alábbi táblázat szerinti új érték. Ha a Shopify felajánlja, kérj átirányítást a régi címről.
- **Leírás:** a régi leírást TELJESEN cseréld le az alábbi új szövegre. A régiből semmi ne maradjon.
- A termék típusát (Product type), a címkéket és a kollekciókat ne módosítsd.

## 3. Termékenként: új név, cikkszám, ár, készlet, URL
A cikkszámok egyediek; más termék nem kaphatja meg őket.

| Jelenlegi cím | Új cím | Új cikkszám (SKU) | Új ár | Új készlet | Új URL-azonosító |
|---|---|---|---|---|---|
| Uno R3 - ATmega328P - Arduino kompatibilis usb C | UNO R3 kompatibilis panel, ATmega328P, USB-C | MD-1101 | 2 490 Ft | 42 | uno-r3-kompatibilis-panel-usb-c |
| ESP32-C3 Szuper mini, WiFi, BT 5.0, usb-C | ESP32-C3 mini fejlesztőpanel, Wi-Fi, BLE 5.0, USB-C | MD-1102 | 1 990 Ft | 58 | esp32-c3-mini-fejlesztopanel |
| DHT11 Hőmérséklet és páratartalom érzékelő modul | DHT11 hőmérséklet- és páratartalom-érzékelő modul | MD-2201 | 690 Ft | 73 | dht11-homerseklet-paratartalom-modul |
| Relé modul 1 portos 5V/220V | Egycsatornás relémodul, 5 V vezérlés, 230 V kapcsolás | MD-3301 | 690 Ft | 64 | egycsatornas-relemodul-5v |
| 0,96" Oled kijelző/Fehér, 128*64, I2C | 0,96" OLED kijelző, 128 × 64, I2C, fehér | MD-4401 | 1 290 Ft | 37 | oled-kijelzo-0-96-128x64-i2c |
| XH-M577 sztereó erősítőmodul 2*80W 24 V, hangszínszabályzással | XH-M577 sztereó erősítőmodul, 2 × 80 W | MD-5501 | 2 690 Ft | 21 | xh-m577-sztereo-erosito-2x80w |
| Multiméter DT-830B | DT-830B digitális multiméter | MD-8801 | 1 790 Ft | 49 | dt-830b-digitalis-multimeter |
| Próbapanel/breadboard jumper vezetékek /65 db | Jumper vezetékkészlet próbapanelhez, 65 db | MD-9901 | 690 Ft | 86 | jumper-vezetekkeszlet-65-db |

A „Régi ár” (összehasonlító ár) mező maradjon üres.

## 4. Az új leírások
Mindegyiket formázott leírásként mentsd: egy bekezdés, alatta felsorolás.

**MD-1101 – UNO R3 kompatibilis panel, ATmega328P, USB-C**
Az egyik legnépszerűbb kezdőpanel: ATmega328P mikrovezérlő, USB-C csatlakozó, és a megszokott tüskesor-kiosztás, így a legtöbb shield és oktatóanyag gond nélkül használható vele.
- Mikrovezérlő: ATmega328P, 16 MHz
- 14 digitális I/O (ebből 6 PWM), 6 analóg bemenet
- Tápellátás: USB-C vagy 7–12 V DC
- Programozás: Arduino IDE

**MD-1102 – ESP32-C3 mini fejlesztőpanel, Wi-Fi, BLE 5.0, USB-C**
Bélyegnyi méretű, Wi-Fi-s és Bluetooth-os panel okosotthon-projektekhez és szenzoros mérőpontokhoz. Az USB-C-n keresztül tölthető fel rá a program, külön programozó nélkül.
- Processzor: ESP32-C3, RISC-V, 160 MHz
- Vezeték nélküli: Wi-Fi 2,4 GHz, Bluetooth LE 5.0
- Tápfeszültség: 5 V (USB-C), logikai szint 3,3 V
- Programozás: Arduino IDE, ESP-IDF, MicroPython

**MD-2201 – DHT11 hőmérséklet- és páratartalom-érzékelő modul**
Egyszerű, olcsó érzékelő beltéri hőmérséklet- és páratartalom-méréshez. Egyetlen adatvezetékkel köthető bármilyen mikrovezérlőhöz.
- Mérési tartomány: 0–50 °C, 20–90% relatív páratartalom
- Tápfeszültség: 3,3–5 V
- Kimenet: digitális, egyvezetékes
- 3 tűs csatlakozó, beépített felhúzó ellenállással

**MD-3301 – Egycsatornás relémodul, 5 V vezérlés, 230 V kapcsolás**
Mikrovezérlőről kapcsolhatsz vele hálózati fogyasztót, például lámpát vagy szivattyút. Állapotjelző LED-del és csavaros sorkapoccsal.
- Vezérlés: 5 V, a jelszint 3,3 V-os panelekkel is működik
- Terhelhetőség: 10 A / 250 V AC, 10 A / 30 V DC
- Kimenet: váltóérintkező (NO/NC)
- Figyelem: hálózati feszültséggel csak szakszerűen dolgozz!

**MD-4401 – 0,96" OLED kijelző, 128 × 64, I2C, fehér**
Kis méretű, éles kontrasztú kijelző mérési adatok, menük vagy egyszerű grafikák megjelenítésére. Négy vezetékkel bekötheted.
- Felbontás: 128 × 64 pixel, fehér képpontok
- Meghajtó: SSD1306, I2C interfész
- Tápfeszültség: 3,3–5 V
- Háttérvilágítás nem kell, alacsony fogyasztás

**MD-5501 – XH-M577 sztereó erősítőmodul, 2 × 80 W**
D osztályú sztereó erősítőpanel hangszínszabályzással: hangerő, mély és magas külön állítható. Ideális hangfalépítéshez és régi rádiók felújításához.
- Kimeneti teljesítmény: 2 × 80 W
- Tápfeszültség: 12–24 V DC
- Szabályzók: hangerő, mély, magas
- Hűtőbordával szerelve

**MD-8801 – DT-830B digitális multiméter**
Megbízható alapműszer a műhelybe és az iskolai labormunkához: feszültség, áram és ellenállás mérésére, dióda- és tranzisztorteszttel.
- Egyenfeszültség: 200 mV – 600 V; váltakozó feszültség: 200–600 V
- Egyenáram: 200 µA – 10 A
- Ellenállás: 200 Ω – 2 MΩ
- Mérőzsinórokkal és elemmel szállítjuk

**MD-9901 – Jumper vezetékkészlet próbapanelhez, 65 db**
Különböző hosszúságú, hajlékony vezetékek dugaszolós próbapanelhez. Forrasztás nélkül, gyorsan összerakhatod velük a kapcsolásokat.
- 65 darab, többféle hosszban és színben
- Mindkét végén tüskés csatlakozó (apa–apa)
- 2,54 mm-es raszterhez

## 5. Egyéb ellenőrzés
- Nézd át a kollekciók leírását, a navigációs menüket, az oldalakat (Online áruház → Oldalak) és a szabályzatokat (Beállítások → Szabályzatok). Ahol a „Modulshop”, „modulshop.hu”, „Nováki”, „Nefelejcs”, „info@modulshop.hu” vagy a „+36 70 944 7641” szerepel, töröld, vagy írd át `Module`-ra. Személy- és cégnév, cím, telefonszám, e-mail és adószám ne maradjon.
- A végén írd le röviden, mit módosítottál, és mi maradt ki.
