# CityQuest – Dizajn dokument (DESIGN)

Verzia: 1.0 (MVP)
Súvisiace dokumenty: [project.md](project.md), [SPEC.md](SPEC.md)

Tento dokument popisuje **ako** bude aplikácia postavená – architektúru, štruktúru kódu, dáta, logiku a vzhľad. Čísla požiadaviek (F-xx, N-xx) odkazujú na `SPEC.md`.

---

## 1. Technologický stack

| Oblasť | Voľba | Prečo |
|---|---|---|
| Framework | **React Native + Expo SDK 58** | Jeden kód pre Android aj iOS, testovanie cez Expo Go. |
| Jazyk | **TypeScript** | Menej chýb vďaka typom (napr. pri dátach miest). |
| Navigácia | **Expo Router** (súborová navigácia, tabs) | Jednoduché záložky aj podobrazovky. |
| Mapa | `react-native-maps` | Hotové značky, poloha používateľa, funguje v Expo Go. |
| Poloha | `expo-location` | Povolenia + sledovanie polohy v popredí. |
| Fotoaparát | `expo-image-picker` (režim kamera) | Jednoduchšie ako vlastná kamera. |
| Ukladanie súborov | `expo-file-system` | Trvalé uloženie fotiek. |
| Ukladanie dát | `@react-native-async-storage/async-storage` | Jednoduché key-value úložisko. |
| Stav aplikácie | **Zustand** (+ `persist` middleware) | Malý, jednoduchý, automaticky ukladá do AsyncStorage. |
| Spodný panel | vlastný komponent (`Animated`) | Panel s detailom miesta na mape – bez ďalšej knižnice, funguje v Expo Go. |
| Stav siete | `@react-native-community/netinfo` | Banner „Si offline“. |
| Ikony | `@expo/vector-icons` | Súčasť Expo. |

---

## 2. Architektúra

Jednoduchá trojvrstvová architektúra, všetko v telefóne:

```
┌──────────────────────────────────────────┐
│  UI vrstva (obrazovky + komponenty)       │
│  Profil · Mapa · Výzvy · Detail · Kvíz    │
└───────────────┬──────────────────────────┘
                │ čítajú stav / volajú akcie
┌───────────────▼──────────────────────────┐
│  Logika (store + služby)                  │
│  useGameStore  ·  location  ·  badges     │
│  geo  ·  quiz  ·  photos                  │
└───────┬───────────────────────┬──────────┘
        │                       │
┌───────▼─────────┐   ┌─────────▼──────────┐
│ Statické dáta   │   │ Lokálne úložisko    │
│ places.json     │   │ AsyncStorage (stav) │
│ challenges.json │   │ FileSystem (fotky)  │
└─────────────────┘   └────────────────────┘
```

- **Statické dáta** (miesta, kvízy, výzvy) sú súčasťou aplikácie a nemenia sa.
- **Stav používateľa** (profil, navštívenia, odznaky, fotky) je v Zustand store, ktorý sa automaticky ukladá.
- Obrazovky neobsahujú hernú logiku – len volajú akcie zo store.

---

## 3. Štruktúra projektu

```
cityquest/
├── src/
│   ├── app/                      # Expo Router – každý súbor je obrazovka
│   │   ├── _layout.tsx           # koreňový Stack, načítanie stavu, modál nového odznaku
│   │   ├── index.tsx             # presmerovanie: onboarding alebo Mapa
│   │   ├── onboarding.tsx        # prvé spustenie (F-01 – F-05)
│   │   ├── (tabs)/
│   │   │   ├── _layout.tsx       # spodná navigácia (3 záložky)
│   │   │   ├── profile.tsx       # Profil
│   │   │   ├── map.tsx           # Mapa
│   │   │   └── challenges.tsx    # Výzvy
│   │   ├── place/[id].tsx        # Detail miesta
│   │   └── quiz/[id].tsx         # Kvíz (modal)
│   ├── components/
│   │   ├── Banners.tsx           # banner polohy a offline
│   │   ├── BadgeGrid.tsx
│   │   ├── BadgeItem.tsx
│   │   ├── Icon.tsx              # obal nad MaterialCommunityIcons
│   │   ├── NameForm.tsx          # meno + priezvisko (onboarding, úprava)
│   │   ├── NewBadgeModal.tsx     # animácia nového odznaku
│   │   ├── PlaceSheet.tsx        # spodný panel na mape
│   │   ├── PlaceListItem.tsx     # riadok miesta + ChallengeItem
│   │   ├── ProgressBar.tsx
│   │   └── PrimaryButton.tsx
│   ├── store/
│   │   └── useGameStore.ts       # Zustand store + persist
│   ├── services/
│   │   ├── geo.ts                # haversine, formát vzdialenosti, checkUnlock
│   │   ├── location.ts           # povolenia + useLocationTracking hook
│   │   ├── badges.ts             # pravidlá odznakov a výziev (čisté funkcie)
│   │   ├── quiz.ts               # miešanie odpovedí, vyhodnotenie podľa textu
│   │   └── photos.ts             # odfotenie + uloženie
│   ├── data/
│   │   ├── places.json
│   │   ├── challenges.json
│   │   ├── images.ts             # statické require obrázkov miest
│   │   └── index.ts              # PLACES, CHALLENGES, ALL_BADGES
│   ├── utils/validation.ts
│   ├── __tests__/                # Jest testy
│   ├── types.ts
│   └── theme.ts                  # farby, písmo, rozostupy
├── assets/
│   └── places/                   # obrázky miest (zatiaľ zástupné)
├── project.md
├── SPEC.md
└── DESIGN.md
```

Ikony odznakov sú z knižnice MaterialCommunityIcons (súčasť `@expo/vector-icons`), preto nie je potrebný priečinok `assets/badges`.

---

## 4. Dátový model

### 4.1 Typy (`src/types.ts`)

```ts
export type Category = 'pamiatka' | 'park' | 'zaujimavost';

export interface QuizQuestion {
  question: string;
  options: [string, string, string, string];
  correctIndex: 0 | 1 | 2 | 3;
}

export interface Place {
  id: string;
  name: string;
  category: Category;
  lat: number;
  lng: number;
  shortDescription: string;
  fact: string;
  image: string;            // názov súboru v assets/places
  quiz: [QuizQuestion, QuizQuestion, QuizQuestion];
  badge: { name: string; icon: string };
}

export type ChallengeRule =
  | { type: 'visited_count'; count: number }
  | { type: 'completed_category'; category: Category; count: number }
  | { type: 'perfect_quizzes'; count: number }
  | { type: 'photos_count'; count: number }
  | { type: 'all_completed' };

export interface Challenge {
  id: string;
  name: string;
  description: string;
  icon: string;
  rule: ChallengeRule;
}
```

### 4.2 Príklad `places.json`

```json
[
  {
    "id": "bratislavsky-hrad",
    "name": "Bratislavský hrad",
    "category": "pamiatka",
    "lat": 48.1421,
    "lng": 17.1000,
    "shortDescription": "Dominanta mesta nad Dunajom so štyrmi vežami.",
    "fact": "…",
    "image": "bratislavsky-hrad.png",
    "quiz": [
      { "question": "…", "options": ["…", "…", "…", "…"], "correctIndex": 1 },
      { "question": "…", "options": ["…", "…", "…", "…"], "correctIndex": 0 },
      { "question": "…", "options": ["…", "…", "…", "…"], "correctIndex": 3 }
    ],
    "badge": { "name": "Strážca hradu", "icon": "castle" }
  }
]
```

### 4.3 Stav používateľa (store)

```ts
interface PlaceProgress {
  visitedAt?: string;       // ISO dátum
  completedAt?: string;
  bestScore: number;        // 0–3
  photoUri?: string;
}

interface GameState {
  profile: { firstName: string; lastName: string } | null;
  progress: Record<string, PlaceProgress>;   // kľúč = place.id
  badges: Record<string, string>;            // badgeId -> dátum získania
  // akcie
  setProfile(firstName: string, lastName: string): void;
  markVisited(placeId: string): string[];                 // vráti nové odznaky
  submitQuiz(placeId: string, score: number): string[];   // vráti nové odznaky
  setPhoto(placeId: string, uri: string): string[];      // vráti nové odznaky
  resetProgress(): void;                                  // zmaže aj priečinok photos/
  // pomocné (neukladajú sa)
  pendingBadges: string[];      // odznaky čakajúce na modálne okno (F-62)
  dismissPendingBadge(): void;
  hydrated: boolean;            // true po načítaní stavu z AsyncStorage
}
```

- ID odznaku miesta = `place:<placeId>`, ID odznaku výzvy = `challenge:<challengeId>`.
- Store sa ukladá pod kľúčom `cityquest-state-v1` (verzia v názve kvôli budúcim zmenám). Ukladajú sa len `profile`, `progress` a `badges`.
- Akcie store len volajú čisté funkcie `applyVisit`, `applyQuiz`, `applyPhoto` zo `services/badges.ts` – vďaka tomu sa herné pravidlá dajú testovať bez telefónu.

---

## 5. Kľúčová logika

### 5.1 Vzdialenosť (`services/geo.ts`)

Haversinov vzorec – vzdialenosť dvoch bodov na Zemi v metroch:

```ts
export function distanceMeters(lat1: number, lng1: number, lat2: number, lng2: number) {
  const R = 6371000;
  const toRad = (d: number) => (d * Math.PI) / 180;
  const dLat = toRad(lat2 - lat1);
  const dLng = toRad(lng2 - lng1);
  const a = Math.sin(dLat / 2) ** 2 +
            Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLng / 2) ** 2;
  return 2 * R * Math.asin(Math.sqrt(a));
}

export const formatDistance = (m: number) =>
  m < 1000 ? `${Math.round(m)} m` : `${(m / 1000).toFixed(1).replace('.', ',')} km`;  // slovenská desatinná čiarka
```

### 5.2 Odomknutie miesta („Som tu“, F-24)

```
UNLOCK_RADIUS = 50 m
MAX_ACCURACY  = 30 m

stlačenie "Som tu":
  ak nie je poloha            → hláška "Zapni polohu"
  ak accuracy > MAX_ACCURACY → "Čakám na presnejšiu polohu…"
  d = distanceMeters(user, place)
  ak d <= UNLOCK_RADIUS        → markVisited(place.id), otvor /place/[id]
  inak                       → "Si ešte {formatDistance(d)} ďaleko"
```

Namiesto skutočného geofencingu (na pozadí) ide o **kontrolu polohy na požiadanie** – jednoduchšie a bez povolení na pozadí (N-03).

### 5.3 Sledovanie polohy (`services/location.ts`)

- Hook `useLocationTracking()` volá `Location.watchPositionAsync` s `accuracy: High`, `timeInterval: 5000`, `distanceInterval: 10`.
- Sledovanie sa spustí pri otvorení Mapy/Výziev a zastaví pri odchode (`useFocusEffect`) – šetrí batériu.

### 5.4 Kvíz a odznaky (`services/badges.ts`)

```
applyQuiz(placeId, score):          // volá ju submitQuiz v store
  ak miesto nie je navštívené → nič (F-33)
  progress.bestScore = max(bestScore, score)
  ak score >= 2 a miesto ešte nie je splnené:
      completedAt = teraz
      udel odznak "place:<placeId>"
  nové = evaluateChallenges(state)
  vráť zoznam novo získaných odznakov (pre hlášku/animáciu)
```

`evaluateChallenges` prejde všetky výzvy a pre každé `rule.type` spočíta hodnotu zo `progress`:

| rule.type | výpočet |
|---|---|
| `visited_count` | počet miest s `visitedAt` |
| `completed_category` | počet splnených miest danej kategórie |
| `perfect_quizzes` | počet miest s `bestScore === 3` |
| `photos_count` | počet miest s `photoUri` |
| `all_completed` | všetky miesta splnené |

Tá istá funkcia vracia aj pokrok (`current / target`) pre obrazovku Výzvy. Volá sa aj po `markVisited` a `setPhoto` – preto všetky tri akcie vracajú zoznam nových odznakov, aby sa dala zobraziť hláška (F-62).

### 5.5 Fotky (`services/photos.ts`)

1. `ImagePicker.requestCameraPermissionsAsync()`
2. `ImagePicker.launchCameraAsync({ quality: 0.6 })`
3. Skopírovať súbor do `Paths.document/photos/<placeId>-<čas>.jpg` (nové API `File` / `Directory` z `expo-file-system`) a starú fotku zmazať. Čas v názve zabráni zobrazeniu starej fotky z cache.
4. `setPhoto(placeId, uri)`.

---

## 6. Navigácia

```
_layout (koreň)
 ├─ index: profil == null → onboarding, inak → Mapa
 └─ (tabs)
     ├─ Profil      (ikona: account)
     ├─ Mapa        (ikona: map)        ← predvolená záložka
     └─ Výzvy       (ikona: trophy)
 ├─ place/[id]   (push, z Mapy alebo Výziev)
 └─ quiz/[id]    (modal, z Detailu miesta)
```

---

## 7. Používateľské rozhranie

### 7.1 Vizuálny štýl (`theme.ts`)

| Token | Hodnota | Použitie |
|---|---|---|
| `primary` | `#2E7D5B` (zelená) | tlačidlá, splnené miesta, aktívna záložka |
| `accent` | `#F2A541` (oranžová) | navštívené miesta, zvýraznenia |
| `locked` | `#9AA0A6` (sivá) | nenavštívené miesta, zamknuté odznaky |
| `error` | `#D64545` | nesprávna odpoveď |
| `background` | `#F7F7F5` | pozadie |
| `surface` | `#FFFFFF` | karty, panely |
| `text` | `#1F2933` | text |

- Písmo: systémové; nadpis 24 pt bold, podnadpis 18 pt semibold, text 15 pt.
- Rozostupy: násobky 8 (8 / 16 / 24 / 32). Zaoblenie kariet 16, tlačidiel 12.
- Odznaky: kruhové ikony 72×72; nezískané v sivej s malou ikonou zámku.

### 7.2 Wireframy

**Onboarding**
```
┌─────────────────────────┐
│                         │
│      🗺️  CityQuest       │
│  Objav mesto, zbieraj   │
│        odznaky          │
│                         │
│  Meno      [__________] │
│  Priezvisko[__________] │
│                         │
│      [   Začať   ]      │
└─────────────────────────┘
```

**Profil**
```
┌─────────────────────────┐
│        ( JK )           │
│     Ján Kováč           │
│   [ Upraviť meno ]      │
│ ┌─────┬─────┬─────┐     │
│ │  7  │  5  │ 6/20│     │
│ │navš.│spln.│odzn.│     │
│ └─────┴─────┴─────┘     │
│ Odznaky                 │
│  (🏰)  (🌳)  (🔒)       │
│  Hrad  Park  ???        │
│  (🔒)  (⭐)  (🔒)       │
│        ...              │
│ [ Vymazať postup ]      │
├─────────────────────────┤
│ 👤 Profil  🗺 Mapa  🏆 Výzvy│
└─────────────────────────┘
```

**Mapa + spodný panel**
```
┌─────────────────────────┐
│   ● (sivá)        ●     │
│         🔵 ja           │
│     ● (zelená)          │
│               ● (oranž.)│
│                    [◎]  │ ← moja poloha
├─────────────────────────┤
│ ▔▔▔                     │
│ [obrázok] Bratislavský  │
│           hrad · 120 m  │
│ Dominanta mesta nad...  │
│      [  Som tu  ]       │
├─────────────────────────┤
│ 👤 Profil  🗺 Mapa  🏆 Výzvy│
└─────────────────────────┘
```

**Detail miesta**
```
┌─────────────────────────┐
│ ←                       │
│ [     veľký obrázok   ] │
│ Bratislavský hrad       │
│ 🔓 Vedel si, že…        │
│ Lorem ipsum fakt o      │
│ histórii miesta…        │
│                         │
│ [  Spustiť kvíz  ]      │
│ [ 📷 Odfotiť ]          │
│ [náhľad fotky]          │
└─────────────────────────┘
```

**Kvíz**
```
┌─────────────────────────┐
│ ✕          Otázka 2 / 3 │
│ ▓▓▓▓▓▓▓▓░░░░            │
│ V ktorom storočí bol    │
│ hrad prestavaný?        │
│ [ 15. storočie       ]  │
│ [ 18. storočie    ✓ ]  │ ← zelená
│ [ 12. storočie       ]  │
│ [ 20. storočie       ]  │
│            [ Ďalej ]    │
└─────────────────────────┘
```

**Výzvy**
```
┌─────────────────────────┐
│ Splnené miesta  5 / 15  │
│ ▓▓▓▓▓░░░░░░░░░          │
│ Výzvy                   │
│ 🌳 Milovník parkov  2/3 │
│ 📷 Fotograf         3/3✓│
│ Miesta                  │
│ ✅ Hrad          120 m  │
│ 🔓 Dóm sv. Martina 350 m│
│ 🔒 Modrý kostolík 1,2 km│
├─────────────────────────┤
│ 👤 Profil  🗺 Mapa  🏆 Výzvy│
└─────────────────────────┘
```

---

## 8. Chyby a stavy

| Stav | UI |
|---|---|
| Načítavanie polohy | Malý indikátor na tlačidle „Moja poloha“, „Som tu“ neaktívne. |
| Poloha zamietnutá | Žltý banner hore na Mape/Výzvach + tlačidlo „Nastavenia“ (`Linking.openSettings()`). |
| Offline | Sivý banner „Si offline – mapa sa nemusí načítať“ (`@react-native-community/netinfo`). |
| Nový odznak | Modálne okno s ikonou odznaku, krátka animácia (zväčšenie), tlačidlo „Super!“. |
| Chyba ukladania fotky | Hláška (`Alert`) „Fotku sa nepodarilo uložiť“. |

---

## 9. Testovanie

- **Unit testy (Jest):** `distanceMeters`, `formatDistance`, `checkUnlock`, `evaluateChallenges`, `applyVisit` / `applyQuiz` / `applyPhoto` (prah 2/3, opakovanie, žiadne duplicitné odznaky), miešanie kvízu, validácia mena.
- **Validácia dát:** test, že každé miesto v `places.json` má 3 otázky, 4 možnosti a platný `correctIndex`.
- **Simulácia polohy:** v Android emulátore (Extended controls → Location) a v iOS simulátore (Features → Location) – overenie hranice 50 m bez chodenia.
- **Terénny test:** fyzicky aspoň 2 miesta (akceptačné kritérium 3 v SPEC).
- **Debug prepínač (len vo vývoji):** `DEBUG_LARGE_RADIUS = true` v `src/services/geo.ts` – polomer 5 km a ignoruje sa presnosť GPS. Test overuje, že je pred odovzdaním vypnutý.

---

## 10. Plán implementácie

| Krok | Obsah | Výsledok |
|---|---|---|
| 1 | Expo projekt, TypeScript, Expo Router, 3 prázdne záložky | Navigácia funguje |
| 2 | `types.ts`, `places.json` (3 testovacie miesta), `theme.ts` | Dáta pripravené |
| 3 | Zustand store + persist, onboarding, Profil | Profil sa uloží |
| 4 | Mapa s polohou a značkami, spodný panel, „Som tu“ | Odomykanie funguje |
| 5 | Detail miesta + kvíz + odznaky miest | Hlavná herná slučka |
| 6 | Výzvy + `evaluateChallenges` + obrazovka Výzvy | Kompletné 3 obrazovky |
| 7 | Fotoaparát + ukladanie fotiek | Fotky |
| 8 | Chybové stavy, povolenia, offline banner | Stabilita |
| 9 | Doplnenie všetkých 10–15 miest, testy, terénny test | MVP hotové |

---

## 11. Budúce rozšírenia (mimo MVP)

- Firebase Auth + Firestore → účty, synchronizácia, rebríček.
- Geofencing na pozadí (`expo-location` + `expo-task-manager`) + notifikácie.
- AR na vybraných miestach (gyroskop, akcelerometer) – napr. `expo-gl` / ViroReact.
- Viac miest, admin rozhranie na správu obsahu.
