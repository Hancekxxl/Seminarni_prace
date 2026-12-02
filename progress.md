# Progress — Seminární práce PIA 1

Mezipaměť stavu projektu: co je hotové a co ještě zbývá udělat.

- **Poslední aktualizace:** 2026-12-02
- **Stav:** dokončeno (zbývá jen volitelné ruční ground-truth ověření)

## Projekt

| | |
|---|---|
| **Téma** | Rozpoznávání buněk a media pomocí OpenCV |
| **Aplikace** | Výpočet obsahu erytrocytů v průřezu cévy |
| **Jazyk** | C++ (OpenCV) |
| **Repo** | https://github.com/Hancekxxl/Seminarni_prace |
| **Vzorový obrázek** | `vzorek.jpg` |

## Hotovo

| # | Úkol | Soubor | Poznámka |
|---|------|--------|----------|
| 1 | Stažení vzorového obrázku z GitHubu | `vzorek.jpg` | 1024×1024, šedotónový snímek erytrocytů |
| 2 | Kompletní pipeline (kroky 1–6) | `main.cpp` | načtení → grayscale → práh → morfologie → findContours → klasifikace → výstup |
| 3 | Oprava pádu na `cv::imshow` | `main.cpp` | headless-safe |
| 4 | Práh z histogramu (nahrazuje Otsu) | `main.cpp` | dva dominantní peaky → práh = údolí mezi nimi |
| 5 | Kruhová pracovní oblast uprostřed | `main.cpp` | práh + detekce jen uvnitř kruhu, procento vůči π·r², modrá = kruh |
| 6 | Oddělení slepených buněk (watershed) | `main.cpp` | distanceTransform → jádra (markery) → cv::watershed |
| 7 | Doplnění neúplných buněk (konvexní obal) | `main.cpp` | `cv::convexHull` doplní světlejší část buňky na plný tvar |
| 8 | Volnější kruhovitost (0,40) + větší kruh (0,50) | `main.cpp` | tolerance pro oválné buňky, kruh vepsaný do snímku |
| 9 | Doplnění popisu kroků v README | `README.md` | histogram, kruh, watershed, klasifikace, výstup |
| 10 | Test na všech vzorcích | `vzorky/` | 10 snímků, výsledky níže |
| 11 | CMake soubor pro sestavení a spuštění | `CMakeLists.txt` | `cmake -S . -B build`, cíl `run` spustí program na vzorku |
| 12 | Omezení slučování shluků konvexním obalem | `main.cpp` | plocha buňky ze skutečného obrysu, ne z konvexního obalu (shluky = buňky, mezery = medium) |
| 13 | Doladění a ověření parametrů | `Parametry.h` | `polomerKruhu`, `prahJader`, `minKruhovitost` ověřeny na 10 vzorcích, hodnoty ponechány |
| 14 | Závěrečná zpráva práce | `README.md` | úvod, teorie, postup, výsledky (10 vzorků), závěr |
| 15 | Spojený automatický náhled | `main.cpp` | všech 5 kroků pipeline (šedý, maska, čistá, odděleno, výsledek) v jednom okně s popisky |

## Bude ještě udělat

| # | Úkol | Priorita | Soubor | Poznámka |
|---|------|----------|--------|----------|
| 1 | Ověřit robustnost na dalších vzorcích | nízká | — | porovnat s ručním počtem buněk (ground truth), vyžaduje lidské počítání |

## Výsledek (na `vzorek.jpg`)

- Pracovní kruh: poloměr **512 px** (50 % kratší strany)
- Práh (z histogramu, uvnitř kruhu): **144** (peaky 33 a 231)
- Počet buněk: **86**
- Plocha buněk: **388 227 px → 47,1 %** (vůči ploše kruhu)
- Plocha media: **435 323 px → 52,9 %**

Přehled všech vzorků (procento = vůči ploše kruhu):

| Vzorek | Práh | Buněk | % buněk |
|--------|------|-------|---------|
| vzorek.jpg | 144 | 86 | 47,1 % |
| vzorek2 | 141 | 81 | 43,4 % |
| vzorek3 | 191 | 58 | 14,6 % |
| vzorek4 | 146 | 58 | 27,7 % |
| vzorek5 | 151 | 43 | 20,0 % |
| vzorek6 | 155 | 90 | 24,9 % |
| vzorek7 | 148 | 52 | 26,4 % |
| vzorek8 | 152 | 53 | 27,4 % |
| vzorek9 | 169 | 49 | 23,4 % |
| vzorek10 | 154 | 54 | 24,9 % |

## Sestavení a spuštění

Přes CMake (doporučeno):

```bash
cmake -S . -B build
cmake --build build
cmake --build build --target run
```

Přímo přes g++ (alternativa):

```bash
g++ main.cpp -o semestralni_prace $(pkg-config --cflags --libs opencv4) -std=c++17
./semestralni_prace vzorek.jpg
```

Výstupy se ukládají do složky `vystup/` (maska, oddělená maska, výsledek, `souhrn.csv`).
