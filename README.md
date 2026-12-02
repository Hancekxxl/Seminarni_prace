===================================================================
SEMESTRÁLNÍ PRÁCE: PIA 1
Aplikace: Výpočet obsahu externích částic v mediu (průřez cévy - erytrocyty v krvi) 
Téma: Rozpoznávání buněk a media pomocí OpenCV
Jazyk: C++
===================================================================

0. ÚVOD
--------------------
Cílem práce je pomocí knihovny OpenCV automaticky analyzovat snímek
průřezu cévy: oddělit erytrocyty (červené krvinky) od okolního media
(krevní plazmy) a spočítat procentuální zastoupení obou složek.
Vstupem je šedotónový mikroskopický snímek, výstupem je obrázek s
vyznačenými buňkami, tabulka výsledků (CSV) a procentuální poměr
buněk a media.

Program je napsaný v jazyce C++ s využitím knihovny OpenCV a sestavuje
se pomocí CMake. Zpracování probíhá v šesti krocích, které jsou popsány
níže (kapitola 2). Výsledky na sadě testovacích snímků jsou shrnuty
v kapitole 3.

1. ZÁKLADNÍ POJMY A KNIHOVNA
---------------------------
* OpenCV (Open Source Computer Vision Library): 
  Otevřená C++ knihovna určená pro počítačové vidění a zpracování obrazu.
* Pixel (obrazový bod):
  Základní jednotka digitálního obrazu s přiřazenou číselnou hodnotou barvy.
  Pro představu: 1 pixel na Full HD monitoru měří přibližně 0,27 mm.
* Barevný model RGB / BGR:
  Způsob reprezentace barev pomocí tří složek: Red (červená), Green (zelená), 
  Blue (modrá). Každý pixel obsahuje kombinaci těchto tří barevných kanálů.


2. PRINCIP A POSTUP
--------------------------------------

1) Načtení vstupu
   - Načtení obrazku ze souboru do datové struktury OpenCV (cv::Mat).
	- Obrázek průřezu cévy, který obsahuje buňky erytrocytů a zbytek media
	  - následně počítáme obsahy jednotlivých částí.

2) Odbarvení (Převod do Grayscale)
   - Převod barevného RGB obrazu na jednokanálový obraz v odstínech šedi 
     pomocí funkce cv::cvtColor.
   - Význam: Výrazná redukce datového objemu (z 3 barevných kanálů na 1) 
     a snížení výpočetní náročnosti při dalším zpracování.

2b) Omezení na kruhovou pracovní oblast
   - Zpracovává se jen kruh uprostřed snímku (střed snímku, poloměr =
     50 % kratší strany), kde je pozadí rovnoměrné a nejlépe osvětlené.
   - Venku je maska černá (pozadí), hranice kruhu se kreslí modře.

3) Stanovení prahu z histogramu
   - Šedotónový obraz se nejprve rozostří (cv::GaussianBlur 5×5), aby se
     potlačil drobný šum.
   - Z rozostřeného obrazu se spočítá histogram intenzit (256 binů)
     jen z vnitřku kruhu, a vyhladí se klouzavým průměrem.
   - Najdou se dva dominantní peaky: tmavé buňky a světlé pozadí.
   - Práh se určí jako údolí (minimum) mezi těmito dvěma peaky.
   - Prahováním (cv::threshold, THRESH_BINARY_INV) vznikne binární maska:
     buňky (tmavé) → bílá, pozadí (světlé) → černá.
   - Morfologické operace (OPEN + CLOSE) odstraní drobný šum a zaplní dírky.

3b) Oddělení slepených buněk (watershed)
   - Dotýkající se buňky by splynuly do jednoho obrysu a nezapočítaly se.
   - Vzdálenostní transformace (cv::distanceTransform) najde středy buněk,
     které poslouží jako markery pro cv::watershed.
   - Watershed rozdělí slepené buňky čarou v místě jejich dotyku.

4) Detekce obrysů
   - Program prohledá hranice mezi černou a bílou plochou a najde 
     souvislé křivky jednotlivých objektů pomocí cv::findContours.

5) Doplnění a klasifikace buněk
   - Konvexní obal (cv::convexHull) slouží k posouzení tvaru a ke kreslení:
     doplní buňku, která je „skoro kruh, ale část je světlejší“, na plný tvar.
   - Plocha buňky se ale počítá ze skutečného obrysu (cv::contourArea),
     ne z konvexního obalu: slepený shluk buněk se tak započítá celý jako
     buňky, ale mezery mezi jednotlivými buňkami (= medium) se nezapočítají.
   - Kruhovitost se počítá z konvexního obalu, aby shluk buněk zůstal
     „kulatý“ a nebyl vyřazen jako šum.
   - Obrys se považuje za buňku, pokud jeho plocha leží v povoleném
     rozmezí a kruhovitost je dostatečně vysoká (erytrocyty jsou kulaté).
   - Součet ploch všech buněk = celkový obsah buněk.

6) Výstup (procentuální obsazení jednotlivých částí)
   - Spočítá se podíl plochy buněk vůči ploše kruhové pracovní oblasti
     (cévy, π·r²) v %.
   - Výsledek se uloží jako obrázek s vyznačenými buňkami (zeleně jako
     doplněné konvexní obaly, červeně nezařazené obrysy), CSV souhrn
     (plocha, obvod, kruhovitost, typ) a vypíše se do konzole.


3. VÝSLEDKY
--------------------------------------

Na vzorovém snímku vzorek.jpg (1024×1024 px):

- Pracovní kruh: poloměr 512 px (50 % kratší strany)
- Práh z histogramu: 144 (peaky intenzit 33 a 231)
- Počet buněk: 86
- Plocha buněk: 388 227 px → 47,1 % (vůči ploše kruhu)
- Plocha media: 435 323 px → 52,9 %

Přehled všech testovacích snímků (procento = plocha buněk vůči ploše kruhu):

| Vzorek      | Práh | Buněk | % buněk |
|-------------|------|-------|---------|
| vzorek.jpg  | 144  | 86    | 47,1 %  |
| vzorek2     | 141  | 81    | 43,4 %  |
| vzorek3     | 191  | 58    | 14,6 %  |
| vzorek4     | 146  | 58    | 27,7 %  |
| vzorek5     | 151  | 43    | 20,0 %  |
| vzorek6     | 155  | 90    | 24,9 %  |
| vzorek7     | 148  | 52    | 26,4 %  |
| vzorek8     | 152  | 53    | 27,4 %  |
| vzorek9     | 169  | 49    | 23,4 %  |
| vzorek10    | 154  | 54    | 24,9 %  |


4. ZÁVĚR
--------------------------------------
Program úspěšně segmentuje erytrocyty od media v průřezu cévy. Celá
pipeline (grayscale → kruhová oblast → práh z histogramu → morfologie →
watershed → findContours → klasifikace) je funkční a dává konzistentní
výsledky na všech deseti testovacích snímcích.

Klíčové vlastnosti řešení:

- Práh se určuje automaticky z histogramu (údolí mezi peaky buněk a pozadí),
  takže program nevyžaduje ruční nastavení pro každý snímek.
- Watershed rozdělí dotýkající se buňky, takže se nezapočítávají jako jeden
  útvar.
- Slepené shluky buněk se započítávají do obsahu buněk svojí skutečnou
  plochou (mezery mezi buňkami = medium se nezapočítávají).

Omezení a možná rozšíření:

- U snímků s nevýrazným bimodálním histogramem může být automatický práh
  méně přesný.
- Silně slepené shluky zůstávají jako jeden obrys; pro přesné rozdělení by
  bylo možné watershed dále dolaďovat.
- Pro ověření přesnosti by bylo vhodné porovnat výsledky s ručním
  (referenčním) počtem buněk.
