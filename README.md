# longrun-agent

Opakovaně spouštěný agent na GitHub Actions, jehož běhy na sebe navazují
a postupně vytváří výsledky pro jeden nebo více lidsky definovaných cílů
(nejdřív dokumenty v Markdownu, později i kód). Stav, plán a výsledky se ukládají
do repozitáře.

## Stav projektu

Fáze návrhu, zatím nic není implementováno.
Cíle, dílčí problémy a předběžná řešení: [docs/overview.md](docs/overview.md).
Navržené umístění souborů: [docs/directory-layout.md](docs/directory-layout.md).

## Základní principy

- běh v GitHub Actions, bezplatně pro veřejné repozitáře;
- oddělitelný harness; DSH z projektu
  [dsh-monitor](https://github.com/matr01/dsh-monitor) je jedna možnost, vlastní
  runner by mohl lépe řídit počet požadavků do API;
- volání bezplatného API Gemini; jiné poskytovatele lze později přidat;
- více dlouhodobých lidských vstupů se ukládá do adresáře repozitáře;
- každý vstup má číselný identifikátor a výsledek se vytváří po malých plánech
  a úkolech;
- role člověk / planner / worker / reviewer;
- vše relevantní je v gitu, tedy kontrolovatelné přes diff a běhové záznamy;
- zásahy zvenčí přes GitHub issues nejsou základním kanálem; hlavní soubory a
  korektivní prompty přicházejí jako commity.

## Lidské vstupy

Člověk stanovuje cíle a případně přidává korektivní prompty, když se výsledek
odchyluje od záměru. Cíl a jeho doplnění se verzují jako Markdown soubory.
Workflow může při přijetí nového cíle automaticky doplnit číselný prefix.

Nemělo by být nutné používat GitHub issues pro běžné řízení. Issues mohou sloužit
například jako upozornění, diskuse nebo nadstavba nad commity.
