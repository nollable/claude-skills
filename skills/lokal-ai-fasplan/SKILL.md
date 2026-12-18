---
name: "lokal-ai-fasplan"
description: "Skriv en fasplan med tasks (Fxx) för Andreas lokala aider + Ollama-loop: givna filer, TypeScript-testad referenskod och prompter enligt hans mall. Använd när han ber om nästa fas/tasks för en lokal modell."
---

# Fasplaner för lokala AI-modeller (aider + Ollama)

Svara på svenska, kort och rakt, utan tankstreck som stilgrepp. Prompterna till modellen skrivs på engelska, men all synlig UI-text i dem är på svenska.

## Facit: fas 2 i PLAN-frontend.md

Läs **F12–F19 i `frontend/docs/PLAN-frontend.md`** innan du skriver en enda task, och skriv nya tasks likadant: samma rubriker, samma ordning på delarna, samma promptstil och samma storlek. Går något i den här skillen emot fas 2 i filen, följ fas 2 och säg till en gång.

## Arbetsfördelning

- **Claude** planerar, skriver de *givna filerna* (all logik och all backend) och skriver tasks i plan-filen. Claude kör inte aider.
- **Den lokala modellen** (aider + Ollama på Andreas PC) gör en task i taget: frontend-markup och koppling mellan komponenter.
- **Andreas** kör aider, kollar "Klart när" i webbläsaren och committar.

Varför: lokala modeller kopierar korta markup-block bra, men är dåliga på timers, state-maskiner, kantfall och långa filer. I långa filer tappar de tecken. Därför skrivs allt svårt och allt långt i förväg.

## Repo och verktyg (kson-portfolio-api)

- Repo: `C:\dev\kson-portfolio-api`. Frontenden ligger i `frontend/` (React 19 + TypeScript + Vite, TanStack Query, react-router v7). Backenden är Spring Boot 4 / Java 25 med hexagonal arkitektur, Flyway, ArchUnit och Testcontainers.
- Nå repot via enhetsbryggan: `device_request_folder_access` på `C:\dev\kson-portfolio-api` (skrivrätt behövs för att skriva planen), sedan `device_bash` i `$HOME/mnt/kson-portfolio-api`.
- Plan-fil: `frontend/docs/PLAN-frontend.md`. Nya faser läggs till i slutet, efter senaste task.
- Agentregler: `frontend/docs/AGENTS-frontend.md`. aider läser den alltid. Regel 3 listar de givna filerna som modellen inte får ändra.
- aider-config: `frontend/.aider.conf.yml` (auto-test kör `npm run build` efter varje ändring, `subtree-only`, `auto-commits: false`). aider startas från `frontend/`, men sökvägar anges från repo-roten, alltså `frontend/src/...`.
- Modeller: `gemma4:12b` och `qwen3-coder:30b`.
- TypeScript-kontroll från bryggan: `cd frontend && timeout 170 node node_modules/typescript/bin/tsc -p tsconfig.app.json --noEmit` (timeout_ms 180000). Kör inte `npm install` i Linux-VM:n, eftersom node_modules hör till Windows.
- **Java går inte att bygga härifrån.** Både bryggans VM och molnmiljön saknar Java 25, och Maven Central är blockerat. Backend-kod verifieras därför av Andreas, se steg 3.
- Designen kommer från mockup-artefakten för kson.nu (`project/Main.dc.html`). Läs den med `read_file` för markup, CSS och logik.

## Arbetsgång

### 1. Läs läget
- `git branch --show-current`, `git log --oneline -10`, `git status --short`. Säg till en gång om något är ocommittat eller om branchen ser fel ut.
- Läs plan-filen: "Hur du kör", **fas 2 (facit)** och sista tasken. Läs också AGENTS-frontend.md, `src/index.css` och de komponenter och givna filer som fasen bygger på.
- Läs den del av mockupen som fasen ska bygga.
- Sök i tidigare chattar om något är oklart. Fråga inte Andreas om sådant som går att läsa sig till.

### 2. Dela upp: givna filer kontra tasks
**Givna filer** (Claude skriver dem):
- hooks med timers, intervall eller hämtning, state-maskiner, spelloopar och tangentbordslyssnare
- rena funktioner för beräkningar och texter (status, positioner, formatering)
- all CSS (en ny sektion i `src/index.css` med rubrik per task)
- API-klient, typer, `vite.config.ts` och annan konfiguration
- **all backend**: Java-klasser, tester, Flyway-migreringar och `application.yaml`
- varje given fil börjar med kommentaren `// Given fil (fas N): <vad>. Ändra inte i tasks.`
- lägg till filerna i regel 3 i `AGENTS-frontend.md`

**Tasks** (modellen gör dem), alltid i frontend:
- nya komponenter med exakt markup, där all logik kommer från en given hook eller funktion
- små ändringar i befintliga filer: lägga till props, importera, rendera på ett angivet ställe

Tumregler:
- Behöver en komponent mer än ungefär fem rader logik, flytta logiken till en given hook.
- En prompt innehåller aldrig en hel fil med imports, funktion och allt. Den innehåller markup-block och beskriver resten: vilken default export, vilka props, vilka imports.
- Backend skrivs inte som tasks. Vill Andreas öva backend med modellen, fråga först och håll det till en metod i taget, med ett riktat test som test-cmd (`.\mvnw.cmd -q -Dtest=<Klass>Test test`), aldrig hela `verify`.

### 3. Skriv referenskoden och testa den
**Frontend:**
1. Skriv de givna filerna i repot och kör tsc. Det ska bli grönt.
2. Kopiera `frontend/src` och `tsconfig*.json` till en scratch-mapp utanför repot (till exempel `$HOME/scratch/fe`) och symlänka `node_modules`.
3. Skriv där slutresultatet för varje task, exakt så som det ska stå i promptarna. Kör tsc tills det är grönt.
4. Klistra in just den koden i promptarna. Skriv aldrig kod i en prompt som inte har gått igenom tsc.
5. Ta bort scratch-mappen efteråt.
6. Animationer och SVG-geometri: rendera bildrutor med Playwright i molnmiljön (kopiera CSS:en och markupen till en HTML-fil, pausa animationerna med negativ `animation-delay`) och titta på dem innan de går in i planen.

**Backend** (kan inte byggas här):
1. Skriv backend-koden som givna filer, så lite som möjligt per fas och i samma stil som befintlig kod. Läs närliggande klasser och tester först.
2. **Stanna innan tasks skrivs.** Be Andreas köra `.\mvnw.cmd -B verify` och klistra in resultatet. Rätta tills det är BUILD SUCCESS.
3. Skriv frontend-tasks som använder backend först när bygget är grönt. Säg tydligt vad som är overifierat så länge det inte har byggts.

### 4. Dela upp i tasks
- 1–2 filer per task. Vanligt mönster: task A skapar komponenten ("bygget är grönt. Syns i Fxx"), task B kopplar in den (knapp, HomePage, App).
- Bygget ska vara grönt efter varje task, även om inget syns ännu.
- Löpande numrering F12, F13 och så vidare, inga underuppdelningar som F12.1.
- Fasen börjar med `# Fas N: <namn> (Fxx–Fyy)`, mål på två rader och listan **Nya givna filer**.
- Därefter `## Fas N · Förberedelser (du, ingen modell)` med exakta kommandon: branch, committa eventuella stagade rester för sig, sedan en commit för de givna filerna. Ta med om `npm run dev` eller API:t ska startas om och vad som ska kontrolleras (till exempel en URL och vad den ska svara).
- Sista tasken i fasen är `## Fxx · Granskning av fas N (Claude)`: pusha branchen och be Claude granska.

### 5. Skriv tasks exakt så här

`````markdown
---

## F13 · Knappen "Överklocka Pi 5"

**Modell:** `/model ollama_chat/qwen3-coder:30b`

```
/add frontend/src/components/map/MapControls.tsx frontend/src/pages/HomePage.tsx
/read-only frontend/src/fx/overclock.ts frontend/src/components/fx/OverclockFx.tsx
```

**Prompt:**

````
{
1) Edit frontend/src/components/map/MapControls.tsx:
- Add these props to MapControlsProps: overclocking: boolean; overclockDisabled: boolean; onOverclock: () => void
- Destructure them in the function signature
- Add exactly this button as the LAST child of <div className="map-controls">, after targets.map(...):
<button type="button" className="tog" aria-pressed={overclocking} disabled={overclockDisabled} onClick={onOverclock}>
  Överklocka Pi 5
</button>

2) Edit frontend/src/pages/HomePage.tsx:
- Import OverclockFx from '../components/fx/OverclockFx'
- Directly after the toggle function, add:
  const oc = useOverclock()
- Replace <NetworkMap map={map} /> with exactly:
<NetworkMap map={map}>
  <OverclockFx phase={oc.phase} />
</NetworkMap>
Keep everything else.
}
````

**Klart när:** "Överklocka Pi 5" gör pulserna regnbågsfärgade och snabba, Pi 5 ryker och "TERMISK STRYPNING!" blinkar.
**Commit:** `Frontend: överklocka Pi 5`

---
`````

**Modellraden:** alltid hela kommandot, `**Modell:** \`/model ollama_chat/<modell>\``, så att Andreas kan kopiera det rakt in i aider.

**Promptblocket:**
- Omges av fyra backticks (````), så att det går att kopiera som ett block.
- Första raden är `{` och sista raden är `}`. Andreas kopierar hela blocket rakt in i aider.
- **Ingen rad inne i prompten får vara bara `}`.** Det avslutar aiders flerradsläge mitt i prompten. Kolla promptarna med grep innan planen sparas.
- Uppbyggnad som i fas 2: numrerade delar `1) Create ...` och `2) Edit ...:`, punkter med `- Add ...`, `- Import ...` och `- Change ... to ...`. Markup står efter `Markup, exactly:` eller `add exactly:`. Avsluta med `Keep everything else.`
- Ange exakta imports med sökväg, och skriv `import type` för typer.
- Säg exakt var något ska in: "as the LAST child of <div className=\"map-controls\">, after ...", "directly after the line ...".
- Specialtecken (pilar, symboler) skrivs som `\u`-escapes i JSX, till exempel `{'\u2191\u2193'}`, med en rad om att de ska kopieras exakt. Modellerna tappar annars tecknen.
- Ingen inline-stil utom där markupen visar den. Använd bara klasser som finns i `index.css`.

**Modellval:**
- `gemma4:12b`: ren markup-kopiering och små, tydliga ändringar (header-knapp, footer, statisk SVG).
- `qwen3-coder:30b`: komponenter med hooks, ändringar i befintliga komponenter med flera props, HomePage-koppling.

**`/add` och `/read-only`:**
- `/add`: bara filerna som tasken skapar eller ändrar.
- `/read-only`: `frontend/src/index.css` (när markup skrivs), de givna filerna som importeras och komponenterna som tasken använder.
- Alla sökvägar börjar med `frontend/`.

**Klart när:** vad Andreas konkret ser och kan göra i webbläsaren, med siffror och texter. För tasks utan synligt resultat: "bygget är grönt. Syns i Fxx." Lägg till en rad **Efter:** om det finns en känd fälla, till exempel att tecken brukar försvinna.

**Commit:** svenska, i formen `Frontend: <vad>`.

### 6. Efter skrivningen
- Kolla rubrikerna: `grep -n "^## \|^# " frontend/docs/PLAN-frontend.md`.
- Kolla att ingen prompt har en ensam `}` före sin sista rad, och att varje task har en `**Modell:** \`/model ollama_chat/...\``-rad.
- Jämför en av de nya tasken sida vid sida med F13 i fas 2. Ser den annorlunda ut, skriv om den.
- Uppdatera översikten (en kort markdown-tabell per fas) och skicka den som fil om numreringen har ändrats.
- Spara i projektminnet vad som är klart och vad som är nästa fas.
- Svara kort: vad som har lagts till, vilka givna filer, vad Andreas ska göra först, och vad som inte har testats (särskilt backend som inte har byggts).

## När Andreas fastnar på en task
- Han kör `/undo`, klistrar in felet och ber modellen rätta bara det. Fastnar den två gånger kör han `git diff > frontend\docs\stuck.diff` och tar med den till Claude.
- Claude läser filerna direkt via bryggan, rättar dem och kör tsc. Ge sedan exakta kommandon för att bygga och committa.
- Syns inget i webbläsaren fast filen på disken är rätt: Vite har missat att aider sparade. Spara om filen (Ctrl+S) eller starta om `npm run dev`. Claude kan kontrollera vad Vite serverar via den inbyggda webbläsaren (`fetch('/src/...')`).
- Kända fällor:
  - Windows skiljer inte på stora och små bokstäver i filnamn, så `gauge.ts` och `Gauge.tsx` krockar. Undvik det i namnen.
  - aider kan ändra importer för att få bort ett fel.
  - Gammal kontext i aider: `/drop` och `/clear` före varje task.
  - Modellerna tappar specialtecken: använd `\u`-escapes.
  - Att ta bort filer kräver `device_request_delete_permission`.

## Granskning (Fxx · Granskning)
- Jämför mot mockupen, kör tsc, kolla mobilbredd (cirka 375 px), tillgänglighet (aria, fokus, 44 px klickytor, prefers-reduced-motion) och kombinationer av funktioner.
- Testa i den inbyggda webbläsaren mot `http://localhost:5173` när Andreas har dev-servern igång.
- Rätta direkt i repot. Ge sedan commit-kommandot och PR-steget.

## Överlämning till en ny chatt

När en fas är klar, eller när chatten har blivit lång, avslutar du med en färdig överlämningsprompt som Andreas kan klistra in i en ny chatt. Den nya chatten börjar från noll, så prompten svarar på fem frågor:

1. **Metod:** hur den ska jobba. `Använd skillen lokal-ai-fasplan.`
2. **Plats:** var koden och planen finns (repo, mapp, plan-fil).
3. **Mål:** hur det ska se ut, till exempel en länk till mockup-artefakten.
4. **Läge:** vad som är klart, och vad som är gjort men inte committat eller mergat.
5. **Nästa steg:** konkreta tasks med nummer och innehåll, så att den nya chatten inte hittar på planen själv.

Sista raden ber chatten läsa repot och mockupen först och säga till om något inte stämmer med läget, eftersom prompten kan vara inaktuell.

Mall:

```
Använd skillen lokal-ai-fasplan.

Repo: <sökväg> (frontend i frontend/, plan i frontend/docs/PLAN-frontend.md).
Designen ska följa mockup-artefakten: <länk>

Läge: <vilka faser och tasks som är klara, och vad som är mergat>.

Nästa: skriv fas <N> i PLAN-frontend.md, efter F<xx>, enligt fas 2 som facit:
- F<xx> <namn> (<kort innehåll>)
- ...

Läs repot, fas 2 i planen och mockupen först. Säg till om något inte stämmer med läget.
```

Påminn också om att lägga till repomappen via **+ → Add folder** i den nya chatten, hela repot om fasen rör backend. Om Andreas själv frågar hur han ska fortsätta i en ny chatt, ge honom prompten ifylld och gå igenom de fem punkterna kort så att han lär sig rutinen.