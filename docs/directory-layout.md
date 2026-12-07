# Návrh adresářové struktury

Tento návrh je orientační. Markdown soubory jsou zdroj stavu i kontextu pro další
agentní běhy.

```text
human-inputs/
  01-nazev-cile/
    goal.md
    corrections/
      001.md
plans/
  01-nazev-cile/
    overview.md
    lower/
      01.md
tasks/
  01-nazev-cile/
    T-0001.md
output/
  01-nazev-cile/
    detailed/
    summary/
research/
  01-nazev-cile/
runs/
  2026-12-06/
    001-worker.md
    002-planner.md
```

## `human-inputs/`

- jeden adresář na jeden dlouhodobý cíl;
- číslo je stabilní identifikátor, název je lidsky čitelný;
- `goal.md` obsahuje původní zadání, kritéria hotového a případně hranice;
- `corrections/` obsahuje korektivní nebo doplňující prompty přidané v čase;
- číslování a automatickou úpravu názvu může workflow doplnit pro nové commity,
  ale potvrzená číslování se pak nemění.

## `plans/`

- `overview.md` je plán nejvyšší úrovně pro jeden cíl;
- `lower/` obsahuje menší a aktualizovanější podcíle;
- plán by neměl obsahovat celý budoucí výsledek ani příliš detailní seznam odložených
  úkolů.

## `tasks/`

- jeden soubor pro jeden worker úkol;
- soubor obsahuje stav, nadřazený podcíl, závislosti, kritéria hotového, omezující
  rozsah a výstupní cestu;
- worker může zapisovat jen do přidělené části výsledku a task souboru.

## `output/`

- výsledky vytvářené agentem;
- podrobná verze je zdroj pravdy;
- souhrny a jiné odvozené úrovně vznikají samostatnými úkoly.

## `research/`

- zdroje, poznámky a případná rozhodnutí používaná při tvorbě výstupu;
- u veřejného repa se ukládají jen informace, které je bezpečné zveřejnit.

## `runs/`

- záznam každého relevantního běhu: datum a čas, typ role, použitý model, vybraný
  úkol, provedené změny, výsledky kontroly a počet API požadavků;
- běhový záznam je append-only nebo organizačně oddělený podle data;
- workflow nesmí vytvářet veřejný běhový záznam bez kontroly
  tajných hodnot a nástrojů.
