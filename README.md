# Internet a prosperita českých regionů

**Czech Digital Divide** · Projekt Power BI pro Datovou akademii ENGETO

Jak se liší rychlosti naměřené uživateli ČTÚ-NetTestu v osmi regionech soudržnosti a jak souvisejí s příjmy domácností, HDP a zaměstnaností? Report pracuje s roky 2022–2024. Výsledky popisují dostupná měření. Neumožňují odhadovat pokrytí všech domácností ani prokázat příčinný vliv internetu na ekonomiku.

**[Stáhnout sestavu včetně dat (.pbix)](https://github.com/drpetrkoudelka-ops/Czech-Digital-Divide/raw/refs/heads/main/Czech-Digital-Divide.pbix)** · Otevřete v aktuálním Power BI Desktop. Pro kontrolu vyberte na stránce Přehled ČR rok 2024 a Prahu. Při všech sítích uvidíte 72 486 měření a přibližně 73,4 Mb/s.

## Jak se liší rychlosti mezi regiony?

V roce 2024 měla Praha nejvyšší medián rychlosti stahování (73,44 Mb/s), následovaná Moravskoslezskem (41,16 Mb/s). Nejnižší medián vykázal Jihozápad (30,46 Mb/s). Střední Čechy přitom měly druhý nejvyšší příjem domácností (19 400 PPS na osobu), ale v rychlosti stahování obsadily sedmou příčku. Pořadí regionů podle příjmu a rychlosti se tedy liší.

Rozdíl mezi Prahou a Jihozápadem činil 42,97 Mb/s. I po vynechání Prahy zbývá mezi nejrychlejším a nejpomalejším regionem rozdíl 10,69 Mb/s. V roce 2024 byla navíc v Moravskoslezsku nejdelší mediánová odezva (22,1 ms). Rychlé stahování tedy samo o sobě nezaručuje krátkou odezvu.

## Jak se měření vyvíjela?

| Rok | Platná měření s polohou v ČR | Medián regionálních mediánů | Bez Prahy |
|---|---:|---:|---:|
| 2022 | 217 284 | 28,71 Mb/s | 28,56 Mb/s |
| 2023 | 471 947 | 32,84 Mb/s | 32,26 Mb/s |
| 2024 | 535 468 | 36,66 Mb/s | 33,41 Mb/s |

Mezi roky 2023 a 2024 se medián stahování zvýšil ve všech osmi regionech. Nejvíce vzrostl v Praze (+15,04 Mb/s), nejméně na Jihozápadě (+0,95 Mb/s). Při srovnání s rokem 2022 je nutná opatrnost kvůli tehdejší převaze měření přes LAN.

## Souvisí rychlejší internet s ekonomickou situací?

Pro každý rok porovnáváme regionální medián stahování přes všechny sítě s každým ekonomickým ukazatelem zvlášť. Tabulka uvádí Pearsonův korelační koeficient pro rok 2024. Každý region má stejnou váhu. Kladné hodnoty znamenají, že vyšší hodnoty obou ukazatelů mají tendenci se vyskytovat společně, záporné značí opačný směr.

| Ukazatel | Osm regionů | Sedm regionů bez Prahy |
|---|---:|---:|
| HDP na obyvatele v EUR | +0,91 | −0,41 |
| Čistý disponibilní příjem na osobu v PPS | +0,78 | −0,53 |
| Zaměstnanost ve věku 20–64 let | +0,44 | −0,67 |

**HDP.** Praha má vysoké HDP na osobu (62 400 EUR) i rychlost. Severozápad s nejnižším HDP (19 900 EUR) byl v rychlosti třetí (41,02 Mb/s).

**Kupní síla.** Ani podle disponibilního příjmu nelze spolehlivě odhadnout rychlost. Střední Čechy s příjmem 19 400 PPS zaostaly v rychlosti za Moravskoslezskem s 16 000 PPS o 9,60 Mb/s.

**Zaměstnanost.** Moravskoslezsko mělo nejnižší zaměstnanost (79,7 %) a druhé nejrychlejší stahování. Jihozápad se zaměstnaností 83,4 % měl nejpomalejší stahování.

**Závěr.** Po vynechání Prahy se u všech tří ukazatelů obrátí znaménko korelace. Stejná změna směru nastala také v letech 2022 a 2023. Výsledek výrazně závisí na jediném regionu. Ze sedmi či osmi pozorování za rok nelze vyvozovat, že rychlejší internet zvyšuje nebo snižuje prosperitu. Pro podrobnější šetření doporučuji porovnat Jihozápad a Střední Čechy po jednotlivých technologiích a doplnit údaje o dostupnosti připojení v obcích.

## Proč období končí rokem 2024?

Při kontrole 21. 12. 2026 bylo za rok 2025 dostupných všech 12 měsíčních archivů ČTÚ i zaměstnanost pro osm regionů. U regionálního HDP a čistého disponibilního příjmu domácností chyběly v použitých řadách Eurostatu údaje za rok 2025 pro všech osm regionů. Rok 2024 je poslední společný rok. Výběr 2022–2024 umožňuje porovnat tři celé roky bez dosazování starších ekonomických hodnot. Odkazy a kódy řad uvádí oddíl Zdroje a úpravy.

## Rozsah měření

Z 3 173 529 záznamů prošlo výběrem 1 224 699 (38,6 %). Vyřazeno bylo 75 neplatných testů, 1 918 058 záznamů kvůli poloze nebo její přesnosti a 30 697 bodů mimo použité polygony. Část dat bez použitelné polohy může mít jiné vlastnosti než zahrnutá měření.

## Otevření a práce s reportem

Pro práci se zdrojovou verzí stáhněte [projekt Power BI](Digital.zip) a rozbalte celý archiv do jedné složky. V Power BI Desktop s podporou projektů a formátu PBIR otevřete soubor `PowerBI/Digital.pbip` a zvolte **Aktualizovat**. Tabulky jsou vložené přímo do dotazů Power Query. Připojení k externím databázím ani cesty k místním souborům nejsou pro načtení modelu potřeba.

1. **Přehled ČR** porovnává regiony podle stahování a příjmů. Začněte výběrem roku 2024.
2. **Internet** ukazuje měsíční mediány, odezvu a velikost vzorku. Zvolte jednu síť pro srovnání v čase.
3. **Ekonomika** porovnává HDP, příjmy a zaměstnanost. Přepínač skupiny oddělí Prahu od ostatních regionů.
4. **Souvislosti** porovnávají ekonomické ukazatele s rychlostí. Vyberte jeden rok a zopakujte srovnání bez Prahy.
5. **Detail regionu** ukazuje rozdíl proti referenční hodnotě všech regionů. Vyberte jeden region a sledujte roční hodnoty.

Dole je navigátor stránek. Průřezy platí pro aktuální stránku. Ve výchozím stavu se počítá se všemi sítěmi. Při více hodnotách technologie používá míra kategorii Vše.

## Jak číst hodnoty

- Rychlost v Mb/s je počet kbit/s dělený 1 000. Odezva je v ms. Čím méně ms, tím kratší čekání. Jeden test není jeden unikátní člověk.
- Medián se počítá ze všech přijatých testů zvlášť za každý region, rok a síť. Měsíce se zpracovávají zvlášť. Kategorie Vše má vlastní medián z jednotlivých měření. **Nesčítejte** její počty se síťovými kategoriemi. DAX vybírá právě jeden souhrn.
- Při více regionech či letech má každý dostupný region a rok stejnou váhu. Report počítá medián z regionálních ročních mediánů, u měsíčních bodů z měsíčních mediánů. Ekonomické karty jsou prosté průměry. Jde o regionální srovnání, nikoli oficiální národní statistiku.
- HDP v běžných eurech na obyvatele zahrnuje cenové i kurzové vlivy. Čistý disponibilní příjem domácností na obyvatele v PPS přibližuje kupní sílu při použití celostátní parity. Nezachycuje odlišné životní náklady uvnitř ČR. Zaměstnanost je podíl zaměstnaných mezi lidmi ve věku 20–64 let obou pohlaví.
- V lednu až listopadu 2022 připadlo 144 204 ze 144 211 přijatých testů na LAN/Ethernet. Změny technologií, četnost opakovaných testů i chybějící poloha mohou zkreslit trend. LAN nemusí znamenat pevnou přípojku.

## Zdroje a úpravy

- [ČTÚ-NetTest, otevřená data](https://nettest.ctu.gov.cz/cs/Opendata) · Český telekomunikační úřad · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Měsíční CSV v UTC, filtrování, územní přiřazení a agregace vlastní. Vylučujeme příznak implausible, chybějící veličiny, nekladné rychlosti a záporný ping. Vyžadujeme souřadnice a udanou přesnost větší než 0 a nejvýše 1 000 m. Jde o zvolený práh. Blízko hranic může nastat chybná klasifikace.
- [Eurostat GISCO, NUTS 2021](https://gisco-services.ec.europa.eu/distribution/v2/nuts/) · © EuroGeographics pro administrativní hranice · generalizace 1 : 1 000 000, EPSG 4326. Přiřazení bodem uvnitř jednoho z osmi českých polygonů NUTS 2. Hranice se v repozitáři nešíří.
- Eurostat · [HDP](https://ec.europa.eu/eurostat/databrowser/view/nama_10r_2gdp/default/table?lang=en) EUR_HAB · [Příjmy domácností](https://ec.europa.eu/eurostat/databrowser/view/nama_10r_2hhinc/default/table?lang=en) B6N, BAL, PPS_EU27_2020_HAB · [Zaměstnanost](https://ec.europa.eu/eurostat/databrowser/view/lfst_r_lfe2emprt/default/table?lang=en) Y20-64, T, PC. Výpočty autora. Data mohou být zpětně revidována.

## Datový model

Dimenze Region a Rok filtrují tři faktové tabulky Internet, Mesice a Ekonomika šesti relacemi 1 ku více. Volba je odpojený průřez pro míry SELECTEDVALUE. Počítaný sloupec Skupina rozděluje regiony na Prahu a zbytek ČR. V modelu je hierarchie Skupina → Region.

## Reprodukce výpočtů

Pro výpočet korelací použijte Python 3.10 nebo novější. Volitelně rozbalte [Skripty.zip](Skripty.zip) do samostatné složky. Skripty přímo stáhnou veřejné zdroje, vytvoří agregované CSV, znovu sestaví projekt a ověří součty a odkazy polí. Kontrola struktury nenahrazuje test vykreslení v Power BI Desktop.

Z kořenové složky v samostatném prostředí Python 3.12 spusťte následující příkazy. Generování přepíše model a definice vizuálů. Před ručními úpravami uchovejte vlastní kopii. Při změně filtrů nebo revizi dat začněte s novou složkou .cache.

```bash
python -m pip install -r requirements.txt
python scripts/download.py
python scripts/prepare.py
python scripts/report.py
python scripts/check.py
python scripts/vysledky.py
```

Měsíční počty vyřazených měření jsou v generovaném souboru `data/Kontrola.csv`.
