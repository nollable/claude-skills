# Mallen

## Innehåll

Ta med de sektioner projektet har underlag för, i den här ordningen:

1. **Titel och intro**: vad projektet gör i en eller två meningar, och om det är en skoluppgift eller ett eget projekt. Finns äldre versioner som taggar, länka till dem med `https://github.com/<user>/<repo>/tree/<tagg>`.
2. **Demo**: livelänk och skärmdumpar, om användaren har gett sådana. Bilder läggs i `docs/images/` och länkas relativt. Ett större galleri läggs i en `<details>`. Finns inga bilder än, skriv en `<!-- TODO: skärmdump -->` i stället för en trasig bildlänk.
3. **Teknik**: tabell med ramverk, databas, bibliotek och testverktyg med versioner från projektfilerna.
4. **Kom igång**: krav, klona, installera, databas och migrationer, seeddata, starta, connection string eller miljövariabler (bara namn och platshållare, aldrig riktiga värden). Finns `docker-compose.yml`, visa det sättet först.
5. **Datamodell**: Mermaid-`erDiagram` och en tabell över relationerna.
6. **Endpoints**: en tabell per controller (metod, route, beskrivning), plus query-parametrar och paginering om de finns.
7. **Exempel**: request-kroppar från DTO:erna eller `.http`-filer.
8. **Validering och statuskoder**: från DTO-attribut (`[Required]`, `@NotBlank` och liknande), exceptions och middleware eller `@ControllerAdvice`.
9. **Affärsregler**, om sådana finns.
10. **Frontend**: för en React-del, sidorna eller routes, hur den pratar med backend (bas-URL, miljövariabel) och eventuell state-hantering.
11. **Tester**: vad som testas och hur de körs.
12. **Arkitektur**: Mermaid-flowchart över projekten och deras beroenden, plus sekvensdiagrammet nedan.
13. **Projektstruktur**: mappträd med en kort kommentar per viktig mapp.
14. **Designval**: bara det användaren har berättat eller som redan står i den gamla README:n. Hitta aldrig på skäl.

Längst ner, om användaren sagt ja: `README skriven med hjälp av AI utifrån projektets kod, granskad av mig.`

## Text och språk

- Rätta stavfel och grammatik i text som tas med från den gamla README:n. Nämn det i sammanfattningen.
- Tonen ska vara mänsklig och mindre akademisk: kortare meningar, aktiv form, vardagliga ord och gärna lite personlighet. Lätt och kul att läsa men korrekt.
- Engelska facktermer som även sägs på engelska när man pratar svenska förblir engelska: repository, controller, service, middleware, endpoint, branch, merge, pull request, commit, build, deploy, DTO, mapping med flera. Översätt dem aldrig ("förvar", "sammanslagning" och liknande är fel).
- Kod, klassnamn, metodnamn, routes och kommandon skrivs exakt som i koden.

## Header

- `<a id="readme-top"></a>` först i filen.
- `<div align="center">` med titel, en fetstilt undertitel och en rad badges från shields.io. Versioner hämtas ur projektfilerna, gissa aldrig. Exempel:
  - `https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white`
  - `https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white`
  - `https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black`
- Finns en workflow i `.github/workflows/`, lägg dess status-badge först: `https://github.com/<user>/<repo>/actions/workflows/<fil>.yml/badge.svg`. Den visar standardbranchens status. Finns ingen workflow blir det ingen CI-badge.
- Finns en livelänk, lägg den som en egen badge eller tydlig länk direkt under badgesen.
- En rad snabblänkar till de viktigaste sektionerna, separerade med ` · `.

## Navigering

- Hopfällbar innehållsförteckning (`<details><summary><b>Innehåll</b></summary>`) efter introt. GitHub-ankare: gemener, mellanslag blir `-`, skiljetecken tas bort, å/ä/ö behålls.
- `<p align="right"><a href="#readme-top">Till toppen ↑</a></p>` i slutet av varje `##`-sektion.

## Hopfällbart (`<details>`)

För det som är långt men inte behövs vid första läsningen:
- ER-diagram: ett kompakt `erDiagram` med bara relationerna syns, det fullständiga med alla fält ligger i en `<details>`.
- Bilder på diagram, skärmdumpsgallerier och långa mappträd.
- Request-exempel: `<details><summary><b>Titel</b> <code>POST /api/x</code></summary>`, utan att upprepa routen i brödtexten.
- Alltid en tom rad efter `</summary>` så att markdown och Mermaid renderas.

## Sekvensdiagram för ett typiskt anrop

Mermaid `sequenceDiagram` med `autonumber`.
- Riktiga klass- och metodnamn från koden.
- Anropet ner till databasen ligger utanför `alt`. Bara vägen tillbaka delar sig.
- En `alt`/`else`-gren per utfall, var och en i en färgad `rect`: grön `rgba(46, 160, 67, 0.2)` för 2xx, orange `rgba(219, 109, 40, 0.2)` för 4xx, röd `rgba(218, 54, 51, 0.2)` för 5xx.
- Bara grenar som finns på riktigt i koden (kolla middleware, `@ControllerAdvice` och exception-hantering).
- Lyckade svar går tillbaka genom middleware om den omsluter anropet. Exceptions ritas med `--)` och en `Note` om vilken `catch` eller handler som fångar.
- Under diagrammet en förklaringstabell: heldragen pil = anrop, streckad = svar, öppen spets = exception, färgerna, och att `alt` fungerar som if/else där bara en ruta händer.

## GitHub-alerts

Där de gör nytta, inte överallt:
- `> [!NOTE]` bra att veta, `> [!TIP]` underlättar, `> [!IMPORTANT]` måste vetas, `> [!WARNING]` risk för problem, `> [!CAUTION]` dataförlust (till exempel kommandon som raderar databasen).
