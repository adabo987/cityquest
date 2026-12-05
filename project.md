# CityQuest

Jednoduchá mobilná aplikácia, ktorá z prechádzky po meste robí hru: používateľ chodí na zaujímavé miesta, odpovedá na kvízy a zbiera odznaky.

---

## 1. Aký problém riešim (jednou vetou)

Spoznávanie mesta a jeho histórie je pre mladých ľudí a turistov nudné a pasívne, preto ich chcem motivovať, aby miesta reálne navštívili a niečo sa o nich naučili formou hry.

## 2. Kto sú moji používatelia

- **Študenti a mladí ľudia (15–30 rokov)** – chcú zábavu, súťaženie a „zbieranie“ niečoho.
- **Turisti** – chcú rýchlo zistiť, čo stojí za to vidieť, a dozvedieť sa pár zaujímavostí.
- **Školy / učitelia** (neskôr) – vychádzky s triedou formou hry.
- **Miestni obyvatelia** – chcú objaviť miesta vo svojom meste, o ktorých nevedia.

## 3. Ako chcem problém vyriešiť (MVP)

Aplikácia má **3 obrazovky** (spodná navigácia s tromi záložkami):

### Obrazovka 1 – Profil
- Meno a priezvisko (zadané pri prvom spustení, uložené v telefóne).
- Počet navštívených miest a získaných odznakov.
- Mriežka odznakov – získané farebne, nezískané sivo („zamknuté“).

### Obrazovka 2 – Mapa
- Mapa s polohou používateľa a s **10–15 bodmi záujmu** v jednom meste (pamiatky, parky…).
- Po kliknutí na bod sa zobrazí názov, krátky popis a vzdialenosť.
- **Odomknutie bodu:** keď je používateľ fyzicky bližšie ako ~50 m (kontrola GPS pri otvorenom bode / tlačidlo „Som tu“), odomkne sa:
  - historická zaujímavosť (text + obrázok),
  - krátky kvíz (3 otázky, výber z možností).
- **Odznak** získa za: príchod na miesto **a** zodpovedaný kvíz (aspoň 2 z 3 otázok správne).
- Bonus: tlačidlo „Odfotiť“ – fotka sa uloží do telefónu k danému miestu (bez nahrávania na server). Nie je podmienkou odznaku miesta, započítava sa len do výzvy Fotograf.

### Obrazovka 3 – Výzvy / Zoznam miest
- Zoznam všetkých miest so stavom: ✅ splnené / 🔓 navštívené / 🔒 nenavštívené.
- Ukazovateľ pokroku (napr. „6 / 15 miest“).
- Jednoduché **výzvy** (napr. „Navštív 5 miest“, „Splň 3 parky“), za ktoré sú špeciálne odznaky.
- Kliknutím na miesto sa presuniem na mapu / k jeho detailu.

### Dáta v MVP
- Miesta, fakty a kvízy sú v **jednom JSON súbore priamo v aplikácii** (žiadny server).
- Postup používateľa (odznaky, navštívené miesta) sa ukladá **lokálne v telefóne**.

## 4. Čo v MVP nebude (non-goals) a prečo

| Nebude v MVP | Prečo |
|---|---|
| **Rozšírená realita (AR)** | Najnáročnejšia časť vývoja (3D modely, ARCore/ARKit, testovanie na reálnych zariadeniach). Neprináša jadro hodnoty – tým je návšteva miesta + kvíz. |
| **Gyroskop a akcelerometer** | Potrebné hlavne pre AR. Bez AR ich nepotrebujeme (smer na mape rieši mapová knižnica sama). |
| **Geofencing na pozadí** (notifikácia, keď prídem k miestu so zatvorenou appkou) | Zložité povolenia polohy na pozadí (Android aj iOS), spotreba batérie. Stačí kontrola polohy, keď je aplikácia otvorená. |
| **Registrácia, prihlasovanie, vlastný backend** | Zbytočná práca navyše (server, databáza, bezpečnosť). Profil stačí lokálne. |
| **Rebríčky a súťaženie medzi používateľmi** | Vyžaduje server a účty. Dá sa pridať neskôr. |
| **Overovanie fotiek (rozpoznanie, či je fotka naozaj z miesta)** | Vyžaduje strojové učenie alebo server. Fotka je v MVP len bonus. |
| **Viac miest / miest v rôznych mestách, admin rozhranie na pridávanie bodov** | Pre overenie nápadu stačí jedno mesto a pevne zadané dáta. |
| **Viac jazykov** | MVP bude len v slovenčine. |

## 5. Aké technológie potrebujem

### Vývoj
- **React Native + Expo** (JavaScript/TypeScript) – jedna aplikácia pre Android aj iOS, rýchle testovanie cez aplikáciu Expo Go v mobile.
  - `expo-location` – GPS poloha a výpočet vzdialenosti k bodu
  - `react-native-maps` – mapa a značky (markery)
  - `expo-image-picker` (režim kamera) – fotka z miesta
  - `expo-router` – navigácia medzi 3 obrazovkami (spodné záložky)
  - `zustand` – stav aplikácie (odznaky, navštívené miesta)
  - `@react-native-async-storage/async-storage` – lokálne uloženie profilu a odznakov
- **JSON súbor** s dátami miest (názov, súradnice, popis, fakt, otázky kvízu).
- **Git + GitHub** – verzovanie kódu.

*(Alternatíva: Flutter + Dart, ak preferujem tento jazyk.)*

### Zariadenia a senzory v telefóne
| Senzor | Použitie | V MVP? |
|---|---|---|
| GPS (určovanie polohy) | Poloha na mape, odomykanie miest | ✅ áno |
| Fotoaparát | Fotka z miesta | ✅ áno (bonus) |
| Internet (Wi-Fi / mobilné dáta) | Načítanie mapových podkladov | ✅ áno |
| Gyroskop a akcelerometer | AR | ❌ až neskôr |

### Možné rozšírenia po MVP
1. Firebase (prihlásenie, cloud databáza, rebríček)
2. Geofencing na pozadí + notifikácie
3. AR zážitky na vybraných miestach
4. Viac miest a admin rozhranie
