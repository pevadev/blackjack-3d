# Blackjack 3D

Blackjacková hra v 3D napsaná čistým CSS — bez JavaScriptových knihoven,
bez build kroku, funguje offline. Stačí otevřít `index.html` v prohlížeči.

## Spuštění

```bash
# jednoduše otevřít soubor v prohlížeči, nebo:
python3 -m http.server 8080
# → http://localhost:8080/index.html
```

## Pravidla

- Hrajete proti krupiérovi, který táhne do 17.
- **Blackjack platí 4 : 1.**
- Počáteční kredit je 100 (bez měnových symbolů — jen „Kredity: 100“).
- Když hráč přetáhne, krupiér už dál netáhne.
- Při bankru (kredity < 10) se objeví tlačítko **Restartovat hru**.

## Ovládání

| Akce | Myš | Klávesa |
|---|---|---|
| Sázka 10 / 25 / 50 / 100 | tlačítka | `1` `2` `3` `4` |
| Poloviční sázka | `1/2` | `H` (na obrazovce sázek) |
| All-in | `All-in` | `A` |
| Stejná sázka | `Stejná sázka (X)` | — |
| Kartou (hit) | `Kartu` | `H` (ve hře) |
| Stand | `Stojím` | `S` |
| Double | `Double` | `D` |
| Restart hry | `Restartovat hru` | `R` |
| Zvuk zap/vyp | `🔊 Zvuk` | — |

## Funkce

- **3D stůl** — perspektiva, plátno, dřevěný lem, tisknuté texty
- **3D karty** — skutečná flip animace, let z krupiérovy boty
  s plynulým dosednutím přesně do slotu v ruce
- **Odhalení skrývané karty** — zvednutí → otočení → spuštění
- **Zvuky** — Web Audio efekty generované za běhu (žádné soubory),
  přepínač 🔊/🔇 uložený v `localStorage`
- **Statistiky** — výhry · prohry · remízy (reset při restartu)
- **Feedback** — zbarvení kreditů, svítící badge vítěze,
  zatřesení karet při přetažení
- **Responzivní** — měřítko scény přizpůsobené šířce i výšce okna,
  touch targets pro mobil

## Technické detaily

- Jeden samostatný soubor `index.html` (~32 kB), zero dependencies
- CSS 3D transforms (`preserve-3d`, `perspective`, `rotateX`) pro stůl a karty
- Animace rozání/dosedání pomocí `@keyframes` s CSS proměnnými
  (`--dx`, `--dy`, `--dz`, `--rot`) dopočítanými v JS z geometrie boty
- Stavení karet: 4 balíčky (208 karet), automatické promíchání
  když < 60 karet zbývá

## Licence

Osobní projekt — volně k vyzkoušení.
