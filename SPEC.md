# CityQuest – Špecifikácia (SPEC)

Verzia: 1.0 (MVP)
Súvisiace dokumenty: [project.md](project.md), [DESIGN.md](DESIGN.md)

Tento dokument popisuje **čo** aplikácia robí – funkcie, pravidlá a akceptačné kritériá. **Ako** je to technicky postavené, popisuje `DESIGN.md`.

---

## 1. Rozsah MVP

- Platforma: Android a iOS (React Native + Expo)
- Jedno mesto, 10–15 bodov záujmu (ďalej „miesto“)
- 3 obrazovky: **Profil**, **Mapa**, **Výzvy**
- Bez servera a bez prihlasovania – všetky dáta sú lokálne v telefóne
- Jazyk: slovenčina

---

## 2. Pojmy

| Pojem | Význam |
|---|---|
| **Miesto** | Bod záujmu na mape (pamiatka, park, zaujímavosť) so súradnicami, popisom, faktom a kvízom. |
| **Navštívenie** | Používateľ bol fyzicky v okruhu **50 m** od miesta a stlačil „Som tu“. |
| **Kvíz** | 3 otázky s výberom zo 4 možností, práve jedna je správna. |
| **Splnenie miesta** | Miesto je navštívené **a** kvíz je zodpovedaný aspoň na 2 z 3 otázok správne. |
| **Odznak** | Ocenenie. Každé miesto má svoj odznak + existujú odznaky za výzvy. |
| **Výzva** | Úloha naprieč miestami (napr. „Splň 3 parky“), za ktorú je špeciálny odznak. |

---

## 3. Používateľské príbehy (user stories)

| ID | Ako… | chcem… | aby… |
|---|---|---|---|
| US-01 | nový používateľ | zadať meno a priezvisko | aplikácia mala môj profil |
| US-02 | používateľ | vidieť na mape svoju polohu a miesta | vedel, kam ísť |
| US-03 | používateľ | kliknúť na miesto a vidieť popis a vzdialenosť | sa rozhodol, či tam pôjdem |
| US-04 | používateľ na mieste | odomknúť zaujímavosť | sa dozvedel niečo nové |
| US-05 | používateľ na mieste | vyplniť kvíz | získal odznak |
| US-06 | používateľ, ktorý miesto navštívil | odfotiť miesto | mal spomienku |
| US-07 | používateľ | vidieť svoje odznaky v profile | videl svoj pokrok |
| US-08 | používateľ | vidieť zoznam miest a výziev | vedel, čo mi ešte chýba |
| US-09 | používateľ | upraviť svoje meno | mal v profile správne údaje |
| US-10 | používateľ | vymazať svoj postup | mohol hrať odznova |

Prepojenie príbehov a požiadaviek: US-01 → F-01 – F-05 · US-02 → F-20 – F-22, F-26 · US-03 → F-23 · US-04 → F-24, F-25, F-30, F-33 · US-05 → F-31, F-40 – F-43, F-60 · US-06 → F-32 · US-07 → F-10 – F-13, F-62, F-63 · US-08 → F-50 – F-53, F-61 · US-09 → F-14 · US-10 → F-15

---

## 4. Funkčné požiadavky

### 4.1 Prvé spustenie (Onboarding)

- **F-01** Pri prvom spustení sa zobrazí obrazovka „Vitaj v CityQuest“ s poliami **Meno** a **Priezvisko**.
- **F-02** Obe polia sú povinné, 1–30 znakov, bez medzier na začiatku/konci.
- **F-03** Tlačidlo „Začať“ je aktívne, až keď sú obe polia platné.
- **F-04** Po potvrdení aplikácia požiada o povolenie **polohy** (len „pri používaní aplikácie“).
- **F-05** Profil sa uloží lokálne; onboarding sa už nezobrazí.

### 4.2 Obrazovka Profil

- **F-10** Zobrazuje: iniciály (kruhový avatar), meno a priezvisko.
- **F-11** Štatistiky: počet navštívených miest, počet splnených miest, počet odznakov (napr. „6 / 20“).
- **F-12** Mriežka všetkých odznakov (3 stĺpce):
  - získaný → farebná ikona + názov,
  - nezískaný → sivá ikona so zámkom + názov.
- **F-13** Klik na odznak zobrazí detail: názov, popis, ako sa získava, dátum získania (ak je získaný).
- **F-14** Tlačidlo „Upraviť meno“ umožní zmeniť meno a priezvisko (rovnaká validácia ako F-02).
- **F-15** Tlačidlo „Vymazať postup“ (s potvrdením) zmaže odznaky, navštívenia a fotky (aj súbory fotiek v telefóne). Profil zostane.

### 4.3 Obrazovka Mapa

- **F-20** Mapa sa vycentruje na polohu používateľa; ak poloha nie je dostupná, na stred mesta.
- **F-21** Každé miesto je značka (marker) s farbou podľa stavu:
  - sivá = nenavštívené, oranžová = navštívené (kvíz nesplnený), zelená = splnené.
- **F-22** Tlačidlo „Moja poloha“ vráti mapu na polohu používateľa.
- **F-23** Klik na značku otvorí **spodný panel (bottom sheet)** s: názvom, obrázkom, krátkym popisom a aktuálnou vzdialenosťou (m / km).
- **F-24** Tlačidlo **„Som tu“** v paneli:
  - ak vzdialenosť ≤ 50 m → miesto sa označí ako navštívené a otvorí sa **Detail miesta**,
  - ak > 50 m → hláška „Si ešte X m ďaleko. Podíď bližšie.“
- **F-25** Ak je miesto už navštívené, panel namiesto „Som tu“ zobrazí „Otvoriť“ (detail sa dá otvoriť odkiaľkoľvek).
- **F-26** Poloha sa obnovuje každých ~5 s alebo pri pohybe o 10 m, len kým je otvorená obrazovka Mapa alebo Výzvy.

### 4.4 Detail miesta (podobrazovka z Mapy aj Výziev)

- **F-30** Zobrazuje: obrázok, názov, **historickú zaujímavosť** (odomknutú).
- **F-31** Tlačidlo **„Spustiť kvíz“** (ak ešte nie je splnený), inak „Kvíz splnený ✓“ s najlepším skóre. Ak skóre nie je 3 / 3, je k dispozícii „Skúsiť znova na 3 / 3“ (kvôli výzve Perfekcionista).
- **F-32** Tlačidlo **„Odfotiť“** otvorí fotoaparát; fotka sa uloží k miestu a zobrazí sa ako náhľad. Max. 1 fotka na miesto (nová prepíše starú).
- **F-33** Ak miesto nie je navštívené, detail sa nedá otvoriť (fakt aj kvíz sú zamknuté).

### 4.5 Kvíz

- **F-40** 3 otázky, jedna po druhej, každá so 4 možnosťami.
- **F-41** Po výbere možnosti sa hneď ukáže, či bola správna (zelená / červená) a správna odpoveď; tlačidlo „Ďalej“.
- **F-42** Na konci výsledok „X / 3“.
  - ≥ 2 správne a miesto ešte nebolo splnené → „Gratulujeme! Získal si odznak {názov}“ + animácia odznaku, miesto sa označí ako splnené.
  - ≥ 2 správne pri opakovaní už splneného miesta → „Výborne! Miesto už máš splnené.“ (odznak sa neudelí znova).
  - < 2 správne → „Skús to znova“; kvíz sa dá opakovať neobmedzene.
- **F-43** Poradie možností sa pri každom pokuse premieša (správnosť sa vyhodnocuje podľa textu odpovede, nie podľa pozície).

### 4.6 Obrazovka Výzvy

- **F-50** Hore ukazovateľ pokroku: „Splnené miesta: X / N“ (progress bar).
- **F-51** Sekcia **Výzvy** – každá výzva zobrazuje názov, popis, pokrok (napr. „2 / 3“) a stav (splnená ✓).
- **F-52** Sekcia **Miesta** – zoznam všetkých miest so stavom 🔒 / 🔓 / ✅ a vzdialenosťou od používateľa, zoradený podľa vzdialenosti.
- **F-53** Klik na miesto: ak je navštívené → Detail miesta; inak → prepne na Mapu a vycentruje na miesto.

### 4.7 Odznaky a výzvy (pravidlá)

- **F-60** Každé miesto má 1 odznak, získa sa pri **splnení miesta**.
- **F-61** Výzvy v MVP (pevne dané v dátach):

| ID | Názov | Podmienka |
|---|---|---|
| `first_step` | Prvý krok | Navštív 1 miesto |
| `explorer` | Prieskumník | Navštív 5 miest |
| `park_lover` | Milovník parkov | Splň 3 miesta kategórie *park* |
| `historian` | Historik | Splň 5 miest kategórie *pamiatka* |
| `perfectionist` | Perfekcionista | Kvíz na 3 / 3 na 5 rôznych miestach |
| `photographer` | Fotograf | Odfoť 3 miesta |
| `city_master` | Majster mesta | Splň všetky miesta |

- **F-62** Výzvy sa vyhodnocujú automaticky po každej zmene (navštívenie, kvíz, fotka). Pri splnení sa zobrazí hláška s novým odznakom.
- **F-63** Získaný odznak sa nedá stratiť (okrem „Vymazať postup“).

---

## 5. Nefunkčné požiadavky

- **N-01** Aplikácia funguje bez internetu okrem mapových podkladov (dáta miest sú súčasťou aplikácie).
- **N-02** Spustenie aplikácie do 3 s na bežnom telefóne.
- **N-03** Poloha sa sleduje **len v popredí** – žiadne sledovanie na pozadí.
- **N-04** Žiadne osobné dáta neopúšťajú telefón.
- **N-05** Text čitateľný (min. 14 pt), dostatočný kontrast, tlačidlá min. 44×44 pt.
- **N-06** Podpora Android 10+ a iOS 16.4+ (iOS 16.4 je minimum pre Expo SDK 58).

---

## 6. Povolenia

| Povolenie | Kedy sa pýta | Ak používateľ odmietne |
|---|---|---|
| Poloha (pri používaní) | Po onboardingu | Mapa ukazuje mesto bez polohy, „Som tu“ je neaktívne, zobrazí sa banner „Zapni polohu v nastaveniach“ s odkazom. |
| Fotoaparát | Pri prvom kliknutí na „Odfotiť“ | Hláška „Bez fotoaparátu sa nedá odfotiť“; zvyšok funguje. |

---

## 7. Hraničné situácie

| Situácia | Správanie |
|---|---|
| GPS je nepresné (presnosť horšia ako 30 m) | „Som tu“ zobrazí hlášku „Čakám na presnejšiu polohu…“ a miesto neodomkne. |
| Bez internetu | Mapa môže byť prázdna/šedá, značky a zoznam miest fungujú. Banner „Si offline“. |
| Používateľ zatvorí appku uprostred kvízu | Pokus sa neuloží, kvíz začne odznova. |
| Vypnutá poloha v systéme | Rovnako ako odmietnuté povolenie. |
| Používateľ je ďaleko od mesta | Mapa ukazuje mesto, vo Výzvach sa vzdialenosti zobrazia v km. |

---

## 8. Dáta miesta (obsah)

Každé miesto musí mať:

- `id`, `name` (názov), `category` (`pamiatka` / `park` / `zaujimavost`)
- `lat`, `lng` (súradnice)
- `shortDescription` (max. 150 znakov – do panelu na mape)
- `fact` (historická zaujímavosť, 300–800 znakov)
- `image` (obrázok)
- `quiz` – presne 3 otázky, každá so 4 možnosťami a indexom správnej
- `badge` – názov a ikona odznaku

---

## 9. Akceptačné kritériá MVP

MVP je hotové, keď:

1. ☐ Nový používateľ prejde onboardingom a vidí svoje meno v profile.
2. ☐ Mapa zobrazuje polohu používateľa a všetky miesta so správnymi farbami.
3. ☐ „Som tu“ odomkne miesto len v okruhu 50 m (overené fyzicky aspoň na 2 miestach).
4. ☐ Po odomknutí sa zobrazí fakt; kvíz s ≥ 2/3 správnymi udelí odznak.
5. ☐ Fotka sa dá urobiť a zostane uložená aj po reštarte aplikácie.
6. ☐ Výzvy sa správne vyhodnocujú a udelia odznak.
7. ☐ Postup (odznaky, navštívenia, fotky) zostane po zatvorení a znovuotvorení aplikácie.
8. ☐ Aplikácia nespadne pri odmietnutí povolení ani bez internetu.
9. ☐ Aplikácia beží na Androide aj iOS (Expo Go).
