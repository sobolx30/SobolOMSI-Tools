# PolRoad – edytor znaków kategorii E

Otwórz `index.html` w Chrome lub Edge (bez instalacji, działa offline).
Font **Drogowskaz** (Emil Wojtacki) jest wbudowany w `index.html` – nic nie trzeba instalować, wymiary tablic są takie same u każdego (status widać w nagłówku). Inny font można wczytać przyciskiem „TTF…”.

Font jest freeware do użytku niekomercyjnego; licencja w `font/licencja.txt` (rozpowszechnianie bez zmian w plikach, użycie komercyjne po powiadomieniu autora). W folderze `font` jest oryginalny plik z archiwum autora (`Drogowskaz.otf`) – do instalacji w systemie.

## Kreator znaku (lewy panel, na górze)
Wybierasz rodzaj znaku i wypełniasz pola – znak buduje się sam, z zachowaniem marginesów. Wynik to zwykłe elementy,
więc można go potem poprawić ręcznie (kolejna zmiana w kreatorze nadpisze ręczne poprawki).

**Wybór znaku** – kliknięcie listy „Znak” (albo spacja / Enter na niej) otwiera okno z kafelkami: podgląd domyślnego wzoru każdego znaku, kod i opis,

**Wybór znaku na tablicy** (znak na ramieniu / zjeździe / przy nazwach, F-5, F-6, F-6a) – kliknięcie listy otwiera okno z kafelkami znaków pogrupowanych na ostrzegawcze, zakazu, nakazu i informacyjne, z wyszukiwaniem po kodzie lub opisie (np. „B-33”, „ciężarowe”). Okno pokazuje te same znaki co lista (F-6a – tylko ostrzegawcze). Esc zamyka, Enter wybiera pierwszy widoczny.
pogrupowane (przeddrogowskazowe, drogowskazy tablicowe, strzałowe, turystyczne, kierunkowe i szlaków, miejscowości, węzły, F, R). Pole wyszukiwania
filtruje po kodzie i opisie (np. `E2`, `węzeł`, `rower`); Enter wybiera pierwszy widoczny kafelek, Esc zamyka okno. Podglądy liczą się raz, przy pierwszym otwarciu.

**Gdzie stoi znak** – zamiast grupy wielkości wybierasz sytuację; kreator dobiera grupę (pkt 1.2.1) i pokazuje tylko pisma dopuszczalne dla danego znaku (tab. 1.9):

| Sytuacja | Grupa |
|---|---|
| autostrada – jezdnia główna | W |
| droga ekspresowa – jezdnia główna; dwujezdniowa poza obszarem zabudowanym; dwujezdniowa w obszarze zabudowanym > 60 km/h | D |
| dwujezdniowa w obszarze zabudowanym ≤ 60 km/h; łącznica / jezdnia inna niż główna A i S; krajowa lub wojewódzka jednojezdniowa; powiatowa | S |
| gminna; drogowskazy tablicowe E-2 na drodze powiatowej | M |

Pisma: E-1 W 420/348/282, D 282/210/162/132, S 210/162/132 · E-2a/b/e/f W 420/348/282, D 282/210, S 210/162, M 132/102 (E-2c, E-2d – tylko autostrada) ·
E-3 W 420/348, D 348–132, S 282–132 (z pismami przy dwóch nazwach i na DK przy skrzyżowaniu z DW) · E-5, E-19a 282 / 210 / 132 / 132 · E-13 D, S 162, M 132 ·
E-14 W 420 (rys. 9.5.45 w brzmieniu z 2026), 348, 282, D 210/162, S 162/132 · E-21 162 (rys. 9.5.50) albo 282 / 210 / 132 (tab. 9.5.7) · E-20a 420–162 jak znak nad nim.
Stałe wymiary: E-17a, E-18a (162), E-20 (420), E-7 … E-12a (strzała 250). Na liście są tylko sytuacje możliwe dla danego znaku (E-1b, E-2e, E-2f bez autostrady, E-13 bez autostrady, E-1, E-3, E-14 bez dróg gminnych).
Pozycja „inne – grupa i pismo ręcznie” przywraca ręczny wybór; starsze projekty z grupą lub pismem spoza tabeli otwierają się w tym trybie bez zmian.

| Znak | Co podajesz |
|---|---|
| E-1a | osobny generator wg rys. 6.3.1.8 / 6.3.1.9 i 9.5.16: u góry numer + kierunek główny; podwójna strzała do dolnej ramki: obrys ±125, dwa trzony po 100 z przerwą 50, grot 300 × 300 o ramionach 150 ze szczeliną między trzonami; zjazd – pas 100 będący przedłużeniem prawego trzonu, łuk R1000 przechodzący w odcinek prosty, mały grot (zadziory 120 od osi i 120 wstecz); ze znakiem na zjeździe czubek 1200 mm w prawo i 700 mm w dół od czubka strzały (rys. 9.5.16), bez znaku – krótki zjazd (łuk do 45°, czubek ok. 650 mm od osi strzały, jak na tablicach w terenie); pismo zjazdów takie samo jak kierunku na wprost, treść pól ≥ d od prawej krawędzi, odległość pismem o stopień mniejszym; **kilka zjazdów** (każdy kierunek bez pierwszeństwa, do 4) – kolejne niżej, każdy z własnym polem kierunku 2 gr od grotu, dochodzącym do prawej ramki; na zjeździe dowolny znak (np. B-33 Ø400); odległość w prawym dolnym rogu Wymiary strzał z rys. 9.5.16 odpowiadają pismu 420 – przy mniejszym piśmie strzały skalują się proporcjonalnie (d / 420); opcja „Grubość strzałek” (100 / 90 / 80 / 70 % przekroju, długości bez zmian). Każdy kierunek ma „Odstęp góra / dół [mm]” – dodatkowe miejsce nad i pod zestawem, strzałki przesuwają się razem z nim. Pole zjazdu dochodzące do ramki ma wyoblenia po obu stronach linii ramki (symetrycznie). Grot zjazdu wskazuje środek pierwszego rzędu numerów dróg zjazdu (np. A1); bez numerów – środek zestawu. Strzała na wprost stoi w osi pierwszego numeru drogi kierunku głównego (np. A2), grot 4 gr pod numerami (nazwy obok nie odsuwają grotu); bez numerów – jak dotąd, przy lewej krawędzi, pod całym zestawem. |
| E-1, E-1b | układ: **skrzyżowanie** albo **rondo** (pełny pierścień od wlotu do ostatniego wylotu, dalej cienka linia); lista kierunków; odległość w prawym dolnym rogu – pole przyklejone do ramki tablicy jak na E-2d (linie górna i lewa wchodzą w ramkę wyobleniami z obu stron), pismo w połowie między d pola a stopniem mniejszym, po 6 gr marginesu z boków (to samo na E-1a). Kierunek „łukiem zjazdu w prawo / w lewo / skośnie” (lista Kierunek) rysuje strzałkę zjazdu wyrastającą z linii głównej (łuk R650, szer. 100 – rys. 9.5.15), znak na łuku stoi ≥ 2 gr od linii głównej. Dla każdego kierunku: **skrzyżowanie** (1 – na końcu linii głównej, 2, 3 … – kolejne, niżej na linii głównej; kilka skrzyżowań na jednym znaku), **strzałka zjazdu** (łuk R650, szer. 100, pień 200 – rys. 9.5.15) dla ramion w bok i skośnych, **znak na ramieniu** (A-9, A-10, A-17, A-21, A-24, A-27, B-1 … B-33, C-18; wartości na B-15 … B-19, B-33, B-5 / B-7 z masą do wpisania) z opcjonalną tabliczką pod znakiem. Ramiona wg rys. 9.5.8–9.5.10: podporządkowane 200 od krawędzi linii + grot, z pierwszeństwem ≥ 350 + grot; zestaw przy ramieniu skośnym 2i nad (pod) grotem, oś ramienia w 0,2 ÷ 0,5 długości zestawu (rys. 9.5.10, 9.5.14) |
| E-2a, E-2c, E-2e | lista kierunków; na E-2c / E-2e człon kierunku innego rodzaju drogi (autostrada – niebieski, droga krajowa / ekspresowa – zielony) domyślnie jako pełne pole na całą szerokość (wiersze ze strzałkami, sortowane: na wprost → w lewo → w prawo); linie rozdzielające ustawiane dla całego znaku i osobno pod każdym kierunkiem; pole kierunku do autostrady jako ramka wokół zestawu albo pełny pas wiersza |
| E-2b, E-2d, E-2f | lista kierunków; generujesz po jednym członie (każdy człon to osobna tekstura) E-2b: w kierunku pole „Znak przy nazwach” – znak z listy (np. B-33 z napisem) z lewej strony nazw, wyśrodkowany na całym zestawie; Ø ≈ 1,9 d, odstęp od nazw 5 gr (wg zdjęć tablic, nie z rozporządzenia). |
| E-2d (nowy / stary wzór – osobne pozycje listy) | **nowy** wg rys. 9.5.23 w brzmieniu Dz.U. 2026 poz. 132: obrzeże 5, ramka 20, każdy człon = pole górne (numery i nazwa wyśrodkowane, min. d od ramki; przy zjeździe strzałka 45° tylko po stronie odgałęzienia) + pole dolne 671 mm ze strzałkami pasów 660 × 426 (trzon 210) w osi każdego pasa (p/2) albo pasa wyłączania (pw/2, obrót 45°); szerokość członu na wprost = liczba pasów × p (szerokość jezdni j), członu zjazdu = liczba pasów zjazdowych × pw (1–4, ustawiane przy kierunku; strzałka 45° w osi każdego pasa; pw+ gdy treść się nie mieści); wszystkie człony tej samej wysokości; szerokość pasa p i pw do ustawienia (auto: 3750 autostrada, 3500 droga ekspresowa). **Stary** – rys. 9.5.23 (2019): wysokość wg wierszy 140 / 420 / 280 / 420 / 280 (d = 420, inne d skalowane), treść (pismo, numery, tabliczki) wyśrodkowana w pionie, tabliczki ≥ 2 gr i numery ≥ 60 od ramki; strzałki grotowe (trzon 100, ramiona grotu 45° na ±150, krawędź ramienia do 292 od czubka, krawędź wewnętrzna 45° do trzonu), pionowa 1200 przy wysokości 1610, 315 od ramki i przed numerem, skośna 950 mm 280 od nazwy i ramki; człon zjazdu: opcja „Strzałka przy nazwie: długa” – długa strzałka skośna zamiast krótkiej z tab. 9.5.6 (pole 2,5 d, proporcje ze zdjęć tablic, nie z rozporządzenia); dodatki wg tablic w terenie (poza rozporządzeniem): „Barwa członu” przy kierunku (zielona / niebieska / biała – na białej pismo niebieskie, tabliczki obwiedzione), „Nagłówek” – osobne białe pole nad polem górnym, z niebieską ramką, z nazwą ulicy (pismo o grupę mniejsze, 5 gr nad i pod napisem, kilka wierszy), odległość (ramka na pismo o grupę mniejsze od nazw, samo pismo w pół drogi do kolejnej mniejszej grupy) w ramce przyklejonej do prawego dolnego rogu pola górnego (linie górna i lewa ramki dochodzą do ramki tablicy wyobleniami – od zewnątrz i od środka ramki, symetrycznie), na styku pól (nagłówek / pole górne / pole dolne) jedna linia grubości ramki e (bez pasa tła między ramkami) – a gdy ramki stykających się pól mają różne barwy (niebieski nagłówek nad polem z białą ramką), dwie linie po e, każda w barwie swojego pola, dochodząca do ramki bocznej wyobleniami nad i pod linią, „Pasy pod członem” dla członu na wprost, „Przesunięcie strzałek pasów [mm]” (+ w prawo, − w lewo), „Wysokość tablicy [mm]” – narzucona wysokość wszystkich członów (mniejsza niż potrzebna jest ignorowana) |
| E-13 | wiersze `nazwa;km`; wiersze dodawane w kreatorze jako osobne pola (nazwa, odległość) |
| E-14 | numery drogi u góry + wiersze dodawane w kreatorze jako osobne pola (nazwa, odległość, nr krzyżującej się drogi; przyciski ↑ ↓ ✕, „+ wiersz”, „+ wiersz węzła”); wiersz „najbliższy węzeł” – symbol węzła i numer w ramce (rys. 6.3.6.3, Dz.U. 2026 poz. 132) albo symbol i numer w owalu (oznakowanie eksperymentalne, proporcje ze zdjęcia ściśnięte do wysokości wiersza: ramka 10 gr, owal 8 gr, cyfry 0,75 d). W projekcie wiersze zapisane jak dawniej: `nazwa;km;nr`, węzeł `#numer;km` |
| E-19a | napis i kierunek strzały |
| E-3 | strzała z numerem drogi i dowolną liczbą nazw (wzór wielowierszowy); numer przy pierwszej nazwie, na środku albo przy każdej nazwie; opcjonalnie odległość; odległość przy każdej nazwie: wiersz „Miejscowość;20” – liczby w kolumnie wyrównanej do prawej, 4,5 gr za najdłuższą nazwą; wysokość b z tab. 9.5.7 (282 → 650, 210 → 450, 132 → 300), treść wyśrodkowana w pionie (rys. 9.5.24–9.5.26) |
| E-5 (E-6 z symbolem) | biała strzała z niebieskim napisem (dzielnica, informacja lokalna); wysokość i wyśrodkowanie jak E-3 |
| E-12a z R-4 | symbol „znak R-4”: R-4 200 mm 45 od ramki, napis 132 mm 80 za znakiem, linia pisma 39 nad ramką, 30 do grotu (rys. 8.2.7, 9.5.41a) |
| E-7 … E-12a | symbol, opcjonalny górny wiersz (42 mm) i główny napis (102 mm albo 72 mm przy dwóch wierszach); strzała w prawo / w lewo (grot 125, krawędź pola 50 przed wierzchołkiem – rys. 9.5.41a / 9.5.42) albo prostokąt „na wprost” – zawsze 250 mm wysokości |
| E-17a, E-18a, E-21 | E-17a / E-18a: zielone albo stary wzór PRL (biały, czarny napis) jako osobne pozycje listy; E-21 białe z niebieskim napisem i ramką (rys. 6.3.12.1); nazwa; wysokość 530 mm (159 + 162 + 159 wewnątrz ramki 5 + 20), długość 1000 mm dla napisu ≤ 800 mm, dalej a > 75 (rys. 9.5.50 / 9.5.51), E-18a z czerwonym pasem 50 mm; E-17a / E-18a: zielone z białym napisem (domyślnie) albo białe z czarnym (wzór PRL) |
| E-20 | wysokość 1500: ramka 30, pole górne 820 (napis 420, 180 od góry), biały pas 30, pole dolne 590 (napis 282, po 154), boki 240 od ramki (rys. 9.5.52); wariant z symbolem węzła na siatce 9 × 8 pól, 240 od ramki i 240 przed nazwą (rys. 9.5.53) |
| E-20 (osobne pozycje na liście) | **wzór 2026** (rys. 6.3.11.1, Dz.U. 2026 poz. 132): lewe pole 240 + 922,5 + 240 z symbolem węzła u góry i numerem węzła u dołu, pionowy pas 30, po prawej nazwa (wyśrodkowana) nad kreską i odległość pod kreską; przy kilku wierszach nazwy symbol i numer przesuwają się razem tak, by zostały wyśrodkowane w pionie, a lewe pole poszerza się, gdy numer (np. R11) jest szerszy od symbolu; pusty numer – droga inna niż A / S (symbol niżej); **eksperymentalny** – lewe pole z symbolem i numerem w owalu, nazwa i odległość wyśrodkowane bez kreski (proporcje ze zdjęć tablic, nie z rozporządzenia; owal wydłuża się z numerem); **stare wzory 2019** – symbol i nazwa / „Wyjazd 17”. Nazwa może mieć kilka wierszy (pole górne rośnie o 10 gr na wiersz). Projekty zapisane przed podziałem otwierają się jako stare wzory |
| E-20a | numer węzła na autostradzie (tło niebieskie) lub drodze ekspresowej (tło zielone) wg rys. 9.5.53a i tab. 9.5.7a (Dz.U. 2026 poz. 132): ramka 30, R30, wymiary h / b / k / m / p / q dla d = 420 / 348 / 282 / 210 / 162 (pismo jak największe na tablicy, nad którą stoi znak); symbol zwektoryzowany z rysunku znaku, numer wyśrodkowany w polu za symbolem (przy długim numerze tablica się wydłuża); wariant „numer w owalu” wg starszych tablic w terenie (owal wysokości k, linia k/16, cyfry ok. 0,62 k, owal wydłuża się z długością numeru – proporcje ze zdjęcia, rozporządzenie go nie opisuje) |
| F-3, F-3a, F-3b, F-3c | województwo / powiat / gmina (puste pole pomija parę wierszy), F-3c – „Miasto Powiat” + nazwa; ramka 20 mm, pismo 132 mm (102), napis 44 (34) od ramki, odstęp wierszy 88 (68), boki min. 44 (34) od ramki; wysokość 520 / 960 / 1400 (410 / 750 / 1100) dla 2 / 4 / 6 wierszy (rys. 9.6.4–9.6.6) |
| F-4 | nazwa rzeki; 500 × 800 mm (400 × 600), ramka 20 mm bez obwódki, napis 70 mm od góry; fale: 3 pasy po 4 łuki (cięciwa 4 gr, R 3 gr, grubość 1 gr, co 2 gr), szerokość 16 gr, górna linia 200 mm od dołu (160 przy 400); dłuższa nazwa – margines 2 gr (rys. 9.6.7) |
| F-5 | znak zakazu (lub C-18) z wartością do wpisania, opcjonalna tabliczka, odległość; 1000 × 1200 (900 × 900), ramka 20, R30, linia 100 w 0,3 szerokości z grotem 60° 35 od ramki, znak Ø400 240 pod grotem, odległość: cyfry 132 (102), litery 102 (72) (rys. 9.6.8, 7.2.5.1) |
| F-6, F-6a | lista ramion (na wprost, w lewo, w prawo, skośnie), każde z numerem skrzyżowania (1 – górne, 2, 3 … – wcześniejsze, niżej; jak na E-1) i opcjonalnym znakiem (F-6: zakazu / C-18, F-6a: ostrzegawczy) z wartością i tabliczką; układ: skrzyżowanie albo rondo; grubsza linia: poprzeczna (ramiona 100, przelotowa 60) albo na wprost (przelotowa 100, ramiona 60 – wymiary w nawiasach rys. 9.6.9); tabliczka: biały prostokąt bez obwódki, cyfry 132 / litery 102 (albo o grupę mniejsze 102 / 72), część po przecinku („3,5 t”) pismem liter, „\|” – nowy wiersz, wiersz bez liczb (adnotacja, np. „nie dotyczy\|dostaw”) pismem 72; masa może być też na samym znaku (B-5 / B-7 z masą) z adnotacją w tabliczce Tabliczka znaku: „położenie tabliczki” – pod znakiem (rys. 9.6.9) albo z prawej / lewej strony znaku, wyśrodkowana na nim (wg zdjęć tablic). Tabliczka pod znakiem na ramieniu na wprost odsuwa znak od skrzyżowania tak, by była ≥ 60 mm od ramion poprzecznych. |
| F-8 | kierunek u góry, strona objazdu (prawa / lewa), nazwy węzłów A–D, opcjonalny napis w znaku zakazu (puste = B-1, np. `3,5t`); objazd linią 80 mm, zamknięty odcinek dwiema cienkimi liniami, min. 1400 × 1700 mm (rys. 9.6.11) |
| F-9 | dowolny napis (także kilka wierszy), strzałka (na wprost, w bok, skos, skręt, w dół) i jej strona; żółte tło, ramka 10 + 10 mm, wysokość 500 mm (460 dla pisma 132), długość ≥ 1200 mm (rys. 9.6.12) |
| F-13 | strzała 400 mm w prawo / w lewo z symbolem przy grocie (ciężarowy, prom samochodowy T-11, autobus, trolejbus, osobowy, motocykl albo bez) i opcjonalnym napisem, także w kilku wierszach (tablica rośnie: napis ≥ 2 gr od ramki); opcjonalne pole ograniczenia przy grocie – białe pole z symbolem (np. towary niebezpieczne) i napisem (np. godziny 8-16), wg tablic w terenie |
| R-3 | 400 × 200, białe tło, ramka 5; kolumna 90 mm z literami organizacji (28 mm co 36) i nazwą szlaku, rower, strzałka, napis 26 mm (rys. 9.10.6) |
| R-4, R-4b | 200 × 200 (R-4b 300: część prostokątna 194 + grot 80), pomarańczowe, ramka czarna 6, R30; rower wg szablonu C-13 (wys. 75), pole numeru 72 mm z cyframi 42 mm albo barwne oznaczenie 90 × 72 (rys. 9.10.7, 9.10.9) |
| R-4c, R-4d | R-4 (188) + przegroda 6 + pole napisów 42 mm; R-4c: do 2 wierszy `nazwa;km`, kolumna km, 31,5 do strzałki 62,5 i 31,5 do ramki; R-4d: jeden napis i grot 80 (rys. 9.10.10, 9.10.11) |
| R-4e | ramka 20; u góry R-4 i nazwa (72 mm) co 48 mm; schemat: rondo R75 / R115 (pierścień tylko od wlotu do ostatniego wylotu, jak na E-1, bez obrysu) albo skrzyżowanie, ramiona 40 mm zakończone ostrzem 35; wyloty w lewo / w prawo z nazwą i opcjonalnym R-4 (numer / barwa) (rys. 9.10.12) |
| F-10, F-15 … F-19 | jeden typ „tablica pasów ruchu” o dowolnym układzie: lista pasów (strzałka + opcjonalny pojazd / napis) i linie między nimi; wzory startowe F-10, F-15, F-16, F-17, F-18/a/b, F-19 wczytasz z listy i dalej zmienisz (szczegóły niżej) |
| SIM Poznań | drogowskaz Systemu Informacji Miejskiej Poznania – **wg zdjęć tablic, nie z rozporządzenia**: tło białe, pismo i ramka niebieskie, każdy kierunek to sekcja oddzielona linią grubości ramki, czarna strzałka w żółtym kwadracie (w lewo / na wprost – z lewej, w prawo – z prawej), wyśrodkowana na wierszach sekcji. Proporcje zmierzone na zdjęciach (w d): ramka i linia 0,14, kwadrat 1,55, kwadrat 0,33 od ramki i 0,5 od nazw, wiersze co 10 gr. Kreator pokazuje tylko kierunek i nazwy. Opcje (wg zdjęć): „Strzałki” – pełne albo liniowe (kreski 0,12 boku kwadratu, czubek i koniec trzonu 0,1 boku od krawędzi, otwarty grot pod 45° – zewnętrzna krawędź ramienia 0,39 boku od osi, końce ramion ścięte, wierzchołek ostry); „Szerokość [mm]” – szersza tablica niż wymaga treść: strzałki w prawo przy prawej ramce, nazwy w kolumnie przy lewej; „Linia pod” przy kierunku – auto: bez linii między dwoma kierunkami jednowierszowymi (wiersze dalej co 10 gr, jak na zdjęciach), albo tak / nie; „Kolor pisma” przy każdym kierunku – niebieski albo czarny (ramka czarna, gdy wszystkie sekcje czarne; linia między dwiema czarnymi sekcjami czarna, inaczej niebieska). |
| SIM Poznań – wersja czarna | jak wyżej, ale pismo, ramka, linie i strzałki czarne, strzałka bez żółtego kwadratu (wg zdjęć tablic). |

**Tablica pasów ruchu** (F-10, F-15 … F-19 to jeden typ znaku) składa się z dowolnej liczby pasów. Lista „Wczytaj wzór” wstawia układ z rozporządzenia, który potem dowolnie zmieniasz. Kolejność pasów zmieniasz przyciskami ← →. Starsze projekty z osobnymi typami F-15 … F-19 wczytują się jako ten typ.
- **Strzałka**: na wprost, przeciwny kierunek, skos w lewo / w prawo (zmiana pasa, F-16), w lewo, w prawo, ich połączenia (na wprost i w lewo, na wprost i w prawo, w lewo i w prawo, wszystkie trzy), zawracanie i jego połączenia, symbol D-4 „koniec pasa” (F-17), **oba kierunki** (strzałka w dół i w górę obok siebie, np. nad rowerem na pasie dwukierunkowym) albo brak.
- **Pojazd / napis**: BUS, TAXI, TRAM, BUS / TRAM, rower (C-13), karetka (F-18), straż pożarna (F-18a), autobus (T-23f), trolejbus (T-23g), samochód osobowy (F-20), ciężarowy (F-13), motocykl (T-23a), towary niebezpieczne (T-23h), prom samochodowy (piktogram z tabliczki T-11, rys. 9.7.12 – kadłub z nadbudówką i anteną, trzy samochody w kolorze tła; przy promie strzałka ma pełną wielkość). Wybierasz, czy symbol stoi nad strzałką, czy pod nią.
- **Linia między pasami**: przerywana, ciągła, podwójna ciągła, ciągła + przerywana, przerywana + ciągła, podwójna przerywana, **pas wyłączony** (pas 170 × 640 wymierzony ze zdjęcia: dwie pionowe linie 20 bez poziomych zamknięć, między nimi ukośne pasy opadające w prawo, w pionie 30 bieli co 75 – powierzchnia wyłączona z ruchu; wymiary wg zdjęć tablic, rozporządzenie ich nie podaje) albo brak.

Wymiary wg rys. 9.6.13 i 9.6.21–9.6.27:
- wysokość 720 mm, ramka 10 mm, R30;
- pas 380 mm, z pojazdem 580 mm, ze skośną strzałką 580 mm, z D-4 600 mm, z rowerem 630 mm;
- linie 25 mm (podwójna 3 × 25), kreski 120 mm, przerwy 120 mm;
- strzałka 550 mm: trzon 100, grot 250 × 200, podstawa 80 mm nad ramką; z pojazdem skraca się do 250 mm, z napisem do 350 mm;
- skręt (rys. 9.6.13): trzon 70, łuk R80 / R180, oś ramienia 200 nad podstawą, grot 80 za krawędzią trzonu; w skrajnym pasie czubek 10 mm od ramki – stąd pasy 485 i 445 i szerokość F-10 1785 mm.

Wymiary z rozporządzenia wychodzą dokładnie: F-15 1260, F-16 1460, F-17 1430, F-18 1460, F-19 1460 mm.

**Kolorystyka** znaków F: niebiesko-biała (stała) albo żółto-czarna (tymczasowa, domyślna dla F-8 i F-9). Czerwone elementy (belka D-4, krzyż, tabliczka STRAŻ, znak zakazu) zostają czerwone.

**Białe tło** wybrane ręcznie na znaku, który domyślnie ma inne tło (E-1, E-2, E-3 …), daje niebieskie napisy, strzałki, ramkę i linie. Tak wyglądają drogowskazy do dzielnic, obiektów i zakładów, np. „↖ PESA Bydgoszcz S.A.” na E-2b. Znaki białe z definicji (E-17a, E-18a, E-21, E-19a, E-7 … E-12a) zachowują swoje kolory.

Dla całego znaku wybierasz **wyrównanie numerów dróg** w ich kolumnie: do prawej (przy nazwach), wyśrodkowane albo do lewej.

Linie rozdzielające kierunki łączą się z ramką wyobleniem o promieniu wewnętrznego narożnika ramki, więc każde pole wiersza ma zaokrąglone narożniki. Znak diakrytyczny nad wielką literą w górnym wierszu (Ś, Ż, Ó …) zawsze mieści się w polu lub ramce, a pole rośnie wtedy symetrycznie u góry i u dołu.

Każdy **kierunek** (zjazd) ma:
- **kierunek strzałki**: na wprost, skośnie, w bok albo wstecz; na E-1 także „z pierwszeństwem” (linia a i pismo o grupę większe), przy dowolnej liczbie kierunków, także żadnym albo wszystkich;
- **odległość**: na E-2 i E-3;
- **położenie strzałki / ramienia** (gdy zestawów jest kilka): na środku całości, w osi wybranego zestawu albo między dwoma zestawami. „Auto” na E-1 przy ramieniu w bok prowadzi ramię między zestawem 1 i 2, a w pozostałych przypadkach strzałka stoi w osi zestawu 1;
- na E-2: **pole autostrady** (ramka wokół zestawu albo pełny pas wiersza) i **linię pod kierunkiem**;
- listę **zestawów** jeden pod drugim, w dowolnej liczbie. Kolejność zmieniasz przyciskami ↑↓, a dodajesz je przyciskiem „+ zestaw”.

Każdy **zestaw** ma:
- **numery dróg**: lista; przy każdym numerze klasa „auto” albo wybrana ręcznie (E-15a/b/c/d/e/f/g/h, E-16, autostrada płatna).
  W trybie auto 1–2 cyfry dają E-15a, 3–4 cyfry E-15b, `A…` E-15c z D-9, `A…P` (np. `A2P`) autostradę płatną (D-9 + numer + pas „Płatna”), `S…` E-15d z D-7, `E…` E-16. Bez piktogramu D-9 / D-7 (spotykane w terenie): `A4-`, `S7-` albo klasa „… bez piktogramu” z listy. Przy klasie wybranej ręcznie dopisane numery `E…` (np. `S7 E77`) też dają osobny znak E-16.
  E-15e i E-15f (nacisk osi 10 t) mają ramkę w szachownicę wg rys. 9.5.49: czarne i białe pola o × o na prostych odcinkach ramki, czarne na obu końcach, białe narożniki.
  Przy kilku nazwach pod numerem jest lista „przy: …”, która przypisuje go do konkretnej nazwy albo wyśrodkowuje względem wybranych nazw („środek: nazwy 1.–2.”) lub wszystkich („środek: wszystkie nazwy”); lista jest widoczna także przy jednym numerze; zapis tekstowy `7@2`, `7@1-2`, `7@all`;
- **położenie numerów**: na środku nazw, przy pierwszej nazwie albo przy każdej nazwie (numer powtórzony);
- **położenie strzałki** (E-2) / **ramienia** (E-1), niezależnie od numerów: wg położenia numerów (domyślnie), na środku nazw albo przy wybranym wierszu;
- **miejscowości**: jedna w wierszu, z dodatkami:
  - `Gorzów Wlkp. [Centrum]` – tabliczka informacji lokalnej obok nazwy;
  - tabliczka informacji lokalnej w kilku wierszach: `|` w napisie tabliczki zaczyna nowy wiersz (np. `Centrum Usług|Mulnik`); `{S}` w wierszu tabliczki dodaje wyróżnik państwa (owal 2 gr za napisem, np. `Ystad {S}|Trelleborg {S}`); wyrównanie wierszy do wyboru (auto – wyśrodkowane, z symbolem do prawej; do lewej; wyśrodkowane; do prawej);
  - „Szerokość tabliczek: jednakowa” (zestaw z co najmniej dwiema tabliczkami): tabliczki stojące jedna pod drugą (w wierszach bez nazwy) dostają szerokość najszerszej; napis zostaje wyrównany wg ustawienia wierszy (z symbolem – przy prawej krawędzi);
  - „Układ tabliczek: obok siebie” (zestaw z co najmniej dwiema tabliczkami): wszystkie tabliczki zestawu w jednym wierszu, odstęp 2 gr, jednakowa wysokość (najwyższej), wyśrodkowane w pionie; razem z opcją szerokości – także jednakowa szerokość;
  - „Układ tabliczek: obok nazwy, jedna pod drugą” (także przy jednej tabliczce): tabliczki zestawu w kolumnie 2 gr za najdłuższą nazwą, blok tabliczek wyśrodkowany w pionie na nazwach (układ wg zdjęć tablic, np. Świnoujście + Łunowo / Karsibór)
  - `Kostrzyn nad Odrą {PL D}` – wyróżniki państw przy przejściu granicznym (owale wg tab. 9.5.5); `{PL D}` w osobnym wierszu stawia je pod nazwą; Litery w owalu mają 0,5 wysokości owalu; dłuższy wyróżnik (np. `RUS`, `MNE`, `BIH`) ma pismo zmniejszone tak, by mieścił się w owalu z odstępem od obwódki.
- **tabliczki** (informacja lokalna): lista wierszy z piktogramem z listy (lotnisko E-6, stacja kolejowa E-6a, dworzec autobusowy E-6b, przystań promowa E-6c, pogotowie – czerwony krzyż, obiekt przemysłowy, parking) i napisem. Białe pole z niebieskim napisem o grupę mniejszym niż nazwy i marginesem 3,5 gr pisma tabliczki dookoła (tabliczka ma ok. 2,2 wysokości wielkich liter, jak na tablicach w terenie).

Każdy zestaw dostaje własne pole: zestaw z numerem autostrady ma niebieskie. Numery E (E-16) mają własną kolumnę przy nazwach, a pozostałe numery stoją w kolumnie po lewej. Nazwy wszystkich zestawów i wierszy E-2 zaczynają się w jednej linii, a pola autostrady rozciągają się do prawej krawędzi treści.

Starsze projekty (jeden zestaw w polach kierunku, „drugi zestaw”, zapis `#lotnisko`) przeliczają się same po wczytaniu.

Kierunek prowadzący na autostradę dostaje niebieskie pole. Na tablicy autostradowej kierunek na drogę zwykłą dostaje pole zielone (rys. 6.3.1.8, 6.3.1.10, 6.3.2.8).

## Co liczy edytor (Dz.U. 2019 poz. 2311, zał. 1)

- **Obwódka i ramka nie skalują się z pismem.** Grubość ramki (e), obwódki (c) i promień narożników wynikają z grupy wielkości znaku (tabela 9.5.3) albo z rysunku danego znaku (F-3, F-4: ramka 20, R30; E-20: ramka 30; SIM: ramka i linie z grupy wielkości). Zmiana pisma skaluje treść – napisy, symbole, strzałki i odstępy – ale nie obwódki.
- Barwy pól kierunków (Dz.U. 2026 poz. 132, pkt 6.3.1, 6.3.2, 6.3.6.1): na tablicy autostradowej (E-1a, E-2c, E-14 na autostradzie) zestaw z kierunkiem do drogi innej niż autostrada – także do drogi ekspresowej (S) – dostaje zielone pole; na tablicach zielonych zestaw z kierunkiem do autostrady – niebieskie. Pole liczone jest dla każdego zestawu osobno.
- **Pismo** – tabela 1.8: grupy I–IX, d = wysokość wersalików, gr = d/6, m = 4 gr, interlinia i = 2 gr, pas pisma p = 10 gr.
  Odstęp międzywyrazowy 4,5 gr, folia pryzmatyczna: odstęp liter o = 1,8 gr (pkt 1.4.2).
- **Marginesy** – pkt 1.4.2: napis ≥ 2 gr od ramki w poziomie, ≥ i od górnej ramki, pas pisma może przylegać do dołu (linia pisma ≥ 4 gr).
  Nazwa ↔ numer drogi ≥ 2 gr, grot ↔ ramka ≥ 2 gr, odstęp między numerami 80 mm (160 mm na autostradach), linia pisma ↔ grot ≥ 2i.
- **Obramowanie** – tabela 9.5.2: obwódka c = 5 mm, ramka e = 30 mm (W, D) / 20 mm (S), promień r = 100 / 50 mm.
  Wszystko w mm, więc przy stałym eksporcie px/mm ramka ma w każdej teksturze tę samą grubość w px.
- **Numery dróg** – tabela 9.5.3 (h, d1, b, o, m, P zależne od wysokości nazwy), a dla znaków samodzielnych h = 300 mm.
- **Linie kierunku** – szerokości a / a1 z tabeli 9.5.1, grot jako trójkąt równoboczny (rys. 9.5.8: 150 → 130 mm).
- **Strzałki E-2** – tabela 9.5.6.
- **Drogowskazy strzałowe** – rys. 9.5.24–9.5.26: grot pola wewnętrznego krótszy o 0,4 długości grotu (ramka w grocie się rozszerza).
- **Rondo** – rys. 6.3.1.4: gruby pas od wlotu do ostatniego wylotu, ucięty równo z krawędziami ramion; wyspa i obrys domknięte cienką linią.
- Długość napisu jest pokazana dwa razy: wg fontu i wg tabeli 1.10.

Rozmiar fizyczny tablicy (mm / m) jest w nagłówku i w panelu eksportu. Projekt zapisuje się automatycznie w przeglądarce,
a przyciskiem „Zapisz projekt” – do pliku JSON.
Nazwa pliku PNG i JSON (wpisana w „Nazwa pliku” albo automatyczna) dostaje na końcu wyliczone wymiary tablicy w mm, np. `E-1_Gdansk_5530x1860.png`; jeśli wpisana nazwa kończy się już takim dopiskiem, zostaje on zastąpiony aktualnymi wymiarami.

## Numery dróg w kilku rzędach
Przy każdym numerze drogi wybierasz rząd (1–3); rzędy stoją jeden pod drugim i są razem wyśrodkowane przy nazwach (np. „5 E261” nad „8 E67” przy jednej nazwie). W zapisie tekstowym rząd rozdziela „/”.

## Uproszczenia
- Miniatury D-7 / D-9 są odwzorowane wg wzorów znaków, w proporcjach tarczy (pole 0,8 × wysokość). Inne piktogramy (np. węzeł, lotnisko) wczytasz jako obraz.
- Kreator E-1 rozmieszcza napisy wg pkt 6.3.1.2 w uproszczeniu:
  - na wprost: odcinek pomiarowy w osi linii;
  - w bok: oś liter w osi linii;
  - skos podporządkowany: zestaw obok grotu.

  Ramiona mają długości z rys. 9.5.8–9.5.10; przy kolizji napisów najpierw rozsuwane są skrzyżowania i wydłużane ramię z pierwszeństwem, dopiero potem własne ramię. Schemat E-1b jest tym samym schematem skrzyżowania co na E-1. E-1a: kąt prostego odcinka zjazdu (50° od pionu) dobrany tak, by przy łuku R1000 grot wypadł 1200 / 700 od czubka strzały – rysunek nie podaje go wprost.
- Tabliczki pod R-4 / R-4b (rys. 9.10.13 – wzniesienie, spadek, zwężenie, nierówności) i znak R-4a nie są generowane.
- E-2d w nowym formacie: rys. 9.5.23 (Dz.U. 2026 poz. 132) nie wymiaruje wysokości pola górnego – przyjęto odstęp d od ramki nad i pod treścią (na rysunku daje to ok. 940 mm przy d = 282).
- Znaki A/B/C na ramionach E-1 i na F-5 / F-6 / F-6a są zwektoryzowane z plików w folderze `Dodatkowe znaki do E-1` (napisy na B-15 … B-19, B-33, B-5 / B-7 z masą rysowane fontem edytora). Znaku D-7 i innych znaków informacyjnych nie ma na liście.
- Na jednym ramieniu E-1 mogą stać do trzech znaków (pola „Znak”, „Znak 2”, „Znak 3”): na ramieniu pionowym i skośnym jeden pod drugim (każdy z tabliczką pod sobą), na poziomym obok siebie, odstęp 60 mm. Znak łączony B-6 / B-8 / B-9 (ciągniki, rowery, wozy konne) jest zwektoryzowany z rysunku znaku. Tabliczka rozpoznaje zakres liczb („8-16”) jako cyfry.
- E-1, układ „rondo złożone”: kąt każdego ramienia wpisywany w stopniach (0 = na wprost, w prawo dodatnie, w lewo ujemne, do ±170). Ramiona mają jednakową długość, dopóki nie stoją na nich znaki. Opis kierunku stoi przy grocie: u góry nad grotem, przy ramionach bocznych i skośnych z boku (oś liter w osi grotu), przy ramionach wstecz pod grotem. Kilka znaków na skośnym ramieniu stoi jeden za drugim wzdłuż ramienia (Znak 1 najbliżej ronda), a odstęp od ronda i grotu jest liczony od narożnika znaku. Układ wg tablic w terenie; rozporządzenie pokazuje rondo z ramionami co 45°.
- E-1, opcja kierunku „Długość ramienia: stała”: ramię zostaje domyślnej długości, a gdy opis koliduje z innymi kierunkami, edytor przesuwa go w wolne miejsce w kierunku strzałki (wzdłuż i w poprzek), z zachowaniem odstępów (linie ≥ 4 gr, własna strzałka ≥ 2 gr, inne zestawy 2 / 4 gr) i tak, by jak najmniej poszerzyć tablicę (szerokość liczona mocniej niż wysokość). Gdy kolizję robi znak na ramieniu, ramię nadal się wydłuża.
- E-1, „Przesunięcie opisu [%]” (każdy kierunek): ręczne przesunięcie zestawu względem grotu – poziomo w % szerokości opisu (+ w prawo), pionowo w % wysokości (+ w górę). Reszta tablicy dostosowuje się jak przy zwykłym rozsuwaniu (ramiona się wydłużają, tablica rośnie). Przesunięcie w stronę własnej strzałki jest ograniczane osobno w poziomie i w pionie tak, by opis został ≥ 4 gr nad grotem (kierunek na wprost) albo ≥ 2 gr od linii.
- „Położenie nr” – opcja „nad nazwą (kierunkiem)”: numery dróg w jednym rzędzie nad nazwami, wyśrodkowane nad kolumną nazw, 2 gr nad pismem (jak na tablicach w terenie; numer przypisany do konkretnego wiersza zostaje przy nim).
- Znak D-37 „tunel” (prostokątny, na tablicy 400 × 500) do postawienia na ramieniu, zwektoryzowany z rysunku znaku.
- Kierunek na wprost na E-1: opcja „W osi strzałki” – środek całego zestawu (domyślnie), sama nazwa albo same numery dróg; przy kilku numerach w rzędzie (np. `S7 E77`) także wybrany numer – 1., 2. … od lewej (w każdym rzędzie numerów).
- Symbole E-7…E-12a są uproszczonymi wektorami (kotwica, plaża, jeździec, muzeum, zamek, kościół, cmentarz, drzewo, grota, skała, ptak, punkt widokowy, rower, pieszy, zakład) – nie kopiują dokładnie szablonów z rys. 9.5.28–9.5.42.
- Strzałki ze skrętem na tablicach pasów są budowane wg rys. 9.6.13 (F-10): trzon 100, łuk R75 / R175, grot 250 × 200 tuż za łukiem; strzałka samego skrętu stoi na tej samej podstawie co strzałki na wprost. Zawracanie i jego połączenia (na wprost + zawracanie, na wprost + w lewo + zawracanie, w lewo + zawracanie) są obrysowane z atlasu tablic F-10, bo rozporządzenie ich nie rysuje.
- Wszystkie symbole pojazdów są obrysami rysunków rozporządzenia: karetka i straż z F-18 / F-18a, ciężarowy z F-13, osobowy z F-20, rower z C-13, autobus, trolejbus, motocykl i towary niebezpieczne z tabliczek T-23.
- Strzałki grotowe (jak na rys. 9.5.23 z 2019 r. i tablicach autostradowych) są na E-2c i E-2d (oba wzory); na E-2c strzałka skośna ma długość ≈ 1,13 × wysokość treści członu (nie mniej niż c); E-2a, E-2b, E-2e, E-2f mają strzałkę z rys. 9.5.18.
- Strzały (E-3, E-5, E-7 … E-12a, E-19a, R-4b, R-4d) mają tylny koniec bez zaokrągleń.
- Zmiana kształtu tablicy „strzała w prawo” ↔ „strzała w lewo”: znak z kreatora (E-3, E-5, E-7 … E-12a, F-13) jest generowany od nowa w drugą stronę (jak zmiana kierunku w kreatorze); inną treść edytor odbija lustrzanie w części prostokątnej (kolumny napisów razem, symbole pojazdów odwrócone, prom bez zmian), żeby nic nie wchodziło w grot.
- Wielowierszowa E-3 nie jest opisana w rozporządzeniu z 2019 r. – układ wg zdjęć nowych tablic (numer w osi pierwszego wiersza).
- Grupa W strzałek E-2 i grupa M linii kierunku to ekstrapolacja (rozporządzenie ich nie podaje).
- Kolory tła są przybliżone wartościami sRGB z tekstur w `Samples` (rozporządzenie podaje współrzędne chromatyczności, nie RGB).

Symbole (samolot, pociąg, autobus, prom, krzyż oraz symbole E-7 … E-12a i obiektu przemysłowego) są obrysami wzorów z rysunków rozporządzenia (rys. 6.3.3.1–6.3.3.5, 6.3.4.1–6.3.4.18), zapisanymi wektorowo – ostre przy każdej skali eksportu.


### Podgląd znaków wieloczłonowych
E-2b, E-2d i E-2f (osobna tablica na każdy kierunek): obok edytowanego członu widać pozostałe człony, w kolejności kierunków, wyrównane do góry. Służą tylko do podglądu – eksport PNG dotyczy edytowanego członu. Kliknięcie w inny człon przełącza edycję na niego (jak „Generuj człon”).
