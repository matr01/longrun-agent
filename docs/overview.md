# Iterativní agent pro dlouhodobou postupnou průběžnou tvorbu výsledků na základě vstupů: cíl a dílčí problémy

*Stav: předběžný přehled ze 6. 12. 2026. Všechny návrhy jsou předběžné, nic zatím není
ověřeno v provozu.*

## Cíl

Vybudovat opakovaně spouštěného agenta na GitHub Actions, jehož běhy postupně
vytvářejí výsledky pro více lidsky definovaných dlouhodobých vstupů (nejdřív
dokumenty v Markdownu, později případně i kód). Běhy nejsou nezávislé: stav,
plány a výsledky se verzují v repozitáři po dobu jednotek měsíců s lidským
zásahem v řádu minut týdně.

Kritéria úspěchu:
- nejvýše zhruba 15 min lidské práce týdně;
- běh bez zásahu minimálně 1–2 týdny;
- výsledek lze zkontrolovat ze stručné verze za několik minut.

Prvním příkladem může být komplexní socialistický program pro dobu nástupu AI
a polykrize včetně konkrétních kroků změny v rámci systému. V budoucnu má systém
podporovat i další cíle najednou.

## Zadání

### Požadavky zadavatele

- Hlavní cíle definuje člověk a přidává doplňující či korektivní prompty jako
  commity do adresáře lidských vstupů.
- Podcíle nižších úrovní a plán tvoří a aktualizuje agent.
- Nový cíl může být nejprve soubor bez čísla; workflow může číslování doplnit
  automaticky. Potvrzená číslování se nemění.
- Stav a výsledky se na konci každého běhu ukládají do veřejného GitHub repa.
  Tímto nelze pracovat s tajnými ani citlivými informacemi.
- GitHub issues nejsou primární mechanismus řízení. Mohou sloužit jako upozornění,
  diskuse nebo doplňkový kanál.
- Role člověk / planner / worker / reviewer.
- Výstup ve více úrovních podrobnosti (podrobný a stručný).
- Zabránit pokusu vyřešit vše najednou.
- Free tier, 1–2 běhy denně nebo podle dostupné kvóty, možnost více providerů
  (Gemini, Mistral…).
- Nejdřív dokumenty (md), kód později, případně v jiném repu.
- Primárně GitHub Actions. Výběr harnessu je oddělený: DSH může být výchozí
  volba, jiný harness nebo vlastní runner je možný. Důležitá je schopnost sledovat
  a limitovat volání API.
- Výchozí bezplatná možnost je Gemini. Čísla free tieru je nutné ověřovat přímo
  u poskytovatele.

### Omezení prostředí

- Podle zkoušky v AI Studiu má uživatel u lepších modelů do 20 požadavků denně
  a u modelu Flash Lite do 500. Konkrétní modely, limity a reset období se mají
  ověřit před implementací.
- GitHub Actions má pro veřejná repa free tier; naplánovaný cron je best-effort.
- Agent nemá mezi běhy paměť, jen soubory v repu.
- Logy a běhové záznamy se ukládají do repa nebo jako artefakty po kontrolě
  citlivého obsahu.

## Přehled dílčích problémů

Stupnice stavu: nezpracováno → návrh → rozhodnuto → implementováno → ověřeno v provozu.

| ID | Dílčí problém | Stav |
|----|---------------|------|
| P1 | Rozklad na malé úkoly, prevence „vše najednou" | návrh |
| P2 | Reprezentace více cílů, plánů a stavu | návrh |
| P3 | Role člověk/worker/planner/reviewer a jejich rotace | návrh |
| P4 | Lidské korekce a doplňkové prompty | návrh |
| P5 | Kontrola kvality a kumulace chyb | návrh |
| P6 | Kapacita, kvóty, více providerů | návrh (čísla neověřena) |
| P7 | Integrita repa, souběh, validace změn | návrh |
| P8 | Víceúrovňový výstup | návrh |
| P9 | První případ: osnova, kritéria hotového, rubrika | nezpracováno |
| P10 | Ukončení, rozpočet, ochrana proti nekonečnému leštění | nezpracováno |
| P11 | Platforma a harness (GH Actions, DSH, vlastní runner) | návrh |

## Detail dílčích problémů

### P1 Rozklad a prevence „vše najednou"

**Problém:** LLM má tendenci vyrobit celý výstup najednou a povrchně.

**Předběžný návrh:**
- Úkol vybírá deterministický runner, agentovi se předá jen úkol a potřebný kontext.
- Jeden úkol odpovídá jednomu výstupnímu souboru nebo malé částce s kritérii
  hotového a limitem rozsahu.
- Dokument se skládá ze sekcí nebo skriptovaného spojení, ne generováním celku.
- Zpřesňování po vrstvách: osnova → poznámky → koncept → revize.
- Úkol uzavírá jen reviewer, worker ho nastaví na `review`.

**Otevřené:** velikost úkolu vzhledem ke kvótě a zpracovatelnému kontextu.

### P2 Plán a stav

**Předběžný návrh:** soubory v repu.
- `human-inputs/NNN-slug/goal.md` pro původní zadání člověka;
- `human-inputs/NNN-slug/corrections/` pro postupné korektivní prompty;
- `plans/NNN-slug/overview.md` pro plán nejvyšší úrovně;
- `plans/NNN-slug/lower/` pro aktualizované nižší podcíle;
- `tasks/NNN-slug/T-nnnn.md` pro konkrétní úkoly;
- `output/NNN-slug/` pro podrobné i odvozené výstupy;
- `runs/` pro záznam o jednotlivých bězích.

Plán po vlnách: detailně jen nejbližší úkoly, zpravidla 2–3 úrovně.
Podrobnou návrhovou kostru obsahuje
[directory-layout.md](directory-layout.md).

**Otevřené:** kdo mění statusy (runner, nebo agent).

### P3 Role a rotace

**Předběžný návrh:** tatáž smyčka s různými prompty. Rotaci řídí runner:
- reviewer, pokud existují úkoly ve `review`;
- planner, pokud existují nové lidské vstupy nebo uplynulo N běhů;
- jinak worker.

Člověk stanovuje cíle a přidává korekce. Worker vytváří dílčí výstupy, planner
aktualizuje hierarchii plánů a reviewer kontroluje výsledky. Planner a reviewer
probíhají na silnějším modelu a méně často.

**Otevřené:** hodnota N a základy priority více cílů.

### P4 Lidské vstupy a korekce

**Předběžný návrh:** lidské zásahy jsou primárně Markdown soubory commitované do
`human-inputs/`.
- Nový cíl přidá nový očíslovaný adresář nebo soubor.
- Korektura konkrétního cíle přibude do jeho složky `corrections/`.
- Workflow při běhu přečte nové a dosud nevyhodnocené korekce a předá jejich
  relevantní část plannerovi.
- Po běhu se změny zaznamenají do `runs/`.
- GitHub issues mohou poskytovat upozornění nebo diskuzi, ale nejsou nutným vstupem
  a nemohou bez výslovného commitu měnit lidská zadání.
- Bezpečný kill-switch může být vypnutý workflow, GitHub release variable nebo
  commitovaný stav `hold`.

**Otevřené:** formát korektivního promptu a automatické označení, zda byl zpracován.

### P5 Kvalita a kumulace chyb

**Předběžný návrh:**
- Reviewer s rubrikou: tvrzení odkazují na zdroje uložené v `research/`, rozlišení
  fakt / hodnota / prognóza a vnitřní konzistence. U kódu testy a lint.
- U sporných témat (první případ) povinná sekce nejsilnějších námitek oponentů;
  výstup má být argumentace pro daný směr, ne neutrální fakt. Jinak hrozí, že agent
  potvrzuje vlastní předpoklady.
- Reviewer může mít variantu „kritik".

**Otevřené:** jak měřit kvalitu bez čtení všeho, případně vzorkování zadavatelem.

### P6 Kapacita a providery

**Předběžný návrh:**
- Podle dosud pozorovaného free tieru Gemini počítat s 1–2 běhy denně, pokud
  každý běh spotřebuje více požadavků lepšímu modelu.
- Flash Lite lze využít pro levnější pomocné kroky jen tehdy, když jeho kvalita
  k úloze stačí.
- Role rozdělit mezi providery (levnější model na worker, silnější na
  planner/reviewer).
- Fallback při HTTP 429.
- Spotřebu API požadavků měřit v `runs/` a agregovat podle typu role i modelu.

**Otevřené:** aktuální limity Gemini a Mistralu, reálný počet požadavků na úkol.

### P7 Integrita repa

**Předběžný návrh:**
- `concurrency` group, `git pull --rebase` před pushem.
- Validace diffu po běhu: povolené cesty, limit počtu a velikosti souborů, jinak
  revert a status `failed`.
- Agent píše jen do cesty svého úkolu.
- Commit po každém běhu.

**Otevřené:** řešení konfliktů s ručními commity zadavatele.

### P8 Víceúrovňový výstup

**Předběžný návrh:** podrobná verze je zdroj pravdy. `SUMMARY.md` a jiné souhrny
vznikají samostatným úkolem, ne inkrementálně.

**Otevřené:** potřeba mezistupňů, například souhrnů po kapitolách.

### P9 První případ

**Stav:** nezpracováno. Chybí osnova dokumentu, kritéria hotového, hranice rozsahu
a rubrika (viz P5).

### P10 Ukončení a rozpočet

**Předběžný návrh:**
- Limit počtu běhů a úkolů.
- Konec, když jsou všechny úkoly cíle `done` a reviewer je schválil.
- Kill-switch (stav `hold` nebo vypnutí cronu).
- Limit revizních kol na úkol proti nekonečnému leštění.

**Otevřené:** konkrétní hodnoty limitů.

### P11 Platforma a harness

**Stav:** návrh.
- GH Actions je hlavní platforma, zejména kvůli bezplatným běhům ve veřejném repu.
  Cron je best-effort a pravidla aktivace repa se mají ověřit.
- Harness: DSH z dsh-monitoru je předběžná reference. Alternativou je vlastní
  runner, který může přesně počítat API požadavky, zastavovat se před kvótou a
  psát deterministický stav.
- Vlastní runner má cenu implementace, ale lépe oddělí GitHub Actions od volby
  modelu a harnessu.
- Alternativní CI platformy se doplňují jen pokud GH Actions neplní požadavky.

## Další krok

1. Rozhodnout P9 (osnova prvního dokumentu a rubrika).
2. Změřit spotřebu LLM volání na úkol (P6).
3. Připravit kostru workflow, formát `human-inputs/`, `tasks/*.md` a
   `runs/*.md` a role prompty (P1–P4, P7).
