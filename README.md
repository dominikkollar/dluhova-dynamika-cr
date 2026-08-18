# Dluhová dynamika ČR — kalkulačka

Interaktivní jednostránková kalkulačka, která ukazuje, kdy růst ekonomiky dokáže **snižovat** poměr veřejného dluhu k HDP a kdy naopak dluh k HDP roste — i beze změny primárního salda.

**Živá verze:** https://dominikkollar.github.io/dluhova-dynamika-cr/

![Model](https://img.shields.io/badge/model-dluhov%C3%A1%20rekurze-1d3a5f) ![Stack](https://img.shields.io/badge/stack-vanilla%20JS%20%2B%20Chart.js-4d5a68) ![Licence](https://img.shields.io/badge/licence-MIT-8b96a1)

## Co to dělá

Nástroj implementuje standardní rekurzi veřejných financí:

```
d_t = d_{t-1} · (1 + i) / (1 + g) + ps
```

kde `d` je dluh jako podíl HDP, `i` implicitní úroková sazba z dluhu, `g` nominální tempo růstu HDP a `ps` primární saldo (% HDP). Pěti posuvníky (úrok, primární deficit, reálný růst, inflace, výchozí dluh) a jedním odhadem nominálního HDP v Kč se v reálném čase přepočítává:

- **verdikt** — dluh klesá / roste / je stabilní, podle srovnání nominálního růstu s "bodem zlomu" `g*`
- **15letá projekce** dluhu k HDP (čárový graf s plochou pod křivkou)
- **rozklad meziroční změny** na dva nezávislé motory — *sněhový efekt* (rozdíl úroku a růstu) vs. *primární saldo* (skládaný sloupcový graf s čárou čisté změny)
- **absolutní čísla** v mld. Kč (dluh dnes, dluh za 15 let, kumulativní primární saldo za 15 let) — vedle poměrových procent, po zadání odhadu nominálního HDP
- vestavěná **teorie** (rozbalovací sekce): odvození rovnice, sněhová koule vs. primární saldo, bod zlomu a debata r−g (Blanchard, AEA 2019), meze modelu
- panel **Rozpočet 2026 a výhled 2027–2028** se sourcovanými čísly MF ČR: schválený schodek státního rozpočtu (310 mld. Kč), střednědobý výhled na 2027–2028, maastrichtský deficit sektoru veřejných institucí a strukturální cíle podle zákona o rozpočtové odpovědnosti, dluh k HDP a úrokové výdaje — plus preset „Rozpočet 2026 (schváleno)", který tato reálná čísla rovnou nahraje do kalkulačky

Čtyři přednastavené scénáře (dnešní stav, přeceněný dluh, vyrovnané primární saldo, inflační oddlužení) demonstrují typické debaty o fiskálním prostoru na jedno kliknutí.

## Meze modelu

Jde o zjednodušenou rekurzi s konstantními parametry po celou projekci, ne o prognózu. Nepočítá se stock-flow adjustmentem (státní záruky, kapitálové injekce, kurzové vlivy u cizoměnového dluhu) ani s endogenní konsolidací (primární saldo v realitě reaguje na výši dluhu). Absolutní částky v Kč závisí na editovatelném odhadu nominálního HDP, ne na oficiálním čísle za konkrétní rok.

Výchozí hodnoty (implicitní úrok 2,9 %, primární deficit 1,0 % HDP, reálný růst 2,0 %, inflace 2,5 %, dluh 44 % HDP, nominální HDP ~8 400 mld. Kč) jsou hrubé odhady stavu ČR pro rok 2026 podle veřejně dostupných dat ČSÚ a MF ČR — pro přesnou analýzu je nahraď aktuálními čísly.

## Spuštění lokálně

Žádný build krok, žádné závislosti mimo CDN (Google Fonts, Chart.js 4.4.1 z cdnjs).

```bash
git clone https://github.com/dominikkollar/dluhova-dynamika-cr.git
cd dluhova-dynamika-cr
python3 -m http.server 8000
# otevři http://localhost:8000
```

Nebo jednoduše otevři `index.html` přímo v prohlížeči.

## Struktura

Celý projekt je jeden statický HTML soubor (`index.html`) — vanilla JS, žádný framework, žádný build. Vizualizace přes [Chart.js](https://www.chartjs.org/) (line + mixed bar/line chart).

## Licence

MIT — viz [LICENSE](LICENSE).
