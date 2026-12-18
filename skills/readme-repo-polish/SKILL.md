---
name: readme-repo-polish
description: Ta ett repo, gå igenom koden och föreslå en AI-genererad README enligt en fast mall (header, badges, navigering, Mermaid-diagram, alerts, ledig ton). Efter godkännande skapas ett utkast som visas, och först när det accepteras ersätts den befintliga README:n.
---

# README från repo

Användaren ger en sökväg till ett lokalt repo (eller en GitHub-länk). Skillen gör en sak: bygger en ny README.md utifrån koden och mallen i `references/template.md`. Den rör ingen kod, lägger inte till CI och ändrar inget annat i repot.

Flödet har tre steg, och varje steg väntar på användarens godkännande innan nästa börjar. Hoppa aldrig över steg 1, även om uppgiften verkar självklar:

1. **Analys och förslag.** Läs repot och presentera en plan.
2. **Utkast.** Efter godkännande skrivs utkastet till en mapp utanför repot och visas.
3. **Ersätt.** Först när utkastet är accepterat ersätts `README.md` i repot.

Skriv allt till användaren på svenska. Inga tankstreck som stilgrepp. Var konkret och kort, och förklara nya begrepp med en mening första gången de dyker upp (badge, alert, Mermaid).

Läs `references/template.md` innan steg 1 är klart. `examples/example-README.md` visar hur ett färdigt resultat ser ut.

## Steg 1: Analys och förslag

Bara läsning i det här steget. Ingenting skrivs.

### Hitta repot

- En lokal sökväg, eller en öppen mapp i editorn: använd den och säg hela sökvägen. Be om åtkomst om mappen inte är ansluten.
- En GitHub-länk: **länkläge**. Leta inte efter repot på datorn och fråga inte var det ligger. Klona det grunt (`git clone --depth 1`) till en ny tillfällig mapp under systemets temp-mapp (`%TEMP%` på Windows, `/tmp` annars), till exempel `%TEMP%\readme-repo-polish\<reponamn>`, och säg sökvägen. Klonen är bara till för att läsa koden.
- Ingen sökväg, ingen länk och ingen öppen mapp: fråga efter GitHub-länken.

### Avgör stacken

Ett repo kan ha flera delar (till exempel backend och frontend i samma repo). Avgör varje del för sig och läs det som hör till den:

| Stack | Känns igen på | Läs |
|---|---|---|
| .NET | `.csproj`, `.sln`, `.slnx` | entiteter, DTO:er, controllers eller minimal API, middleware, `appsettings*.json`, migrationer |
| Spring Boot | `pom.xml`, `build.gradle` med `spring-boot` | `@Entity`, DTO:er/records, `@RestController`, `@ControllerAdvice`, `application.properties`/`.yml`, Flyway/Liquibase |
| Node/React | `package.json` | `scripts`, ramverk (Vite, Next, Express), routes eller router-konfiguration, komponentstruktur, `.env.example` |
| Övrigt | annat | det som motsvarar projektfiler, startpunkt och konfiguration |

För alla stackar: befintlig README, `docs/`, tester, `.http`-filer och Postman-samlingar, `Dockerfile`, `docker-compose.yml` och `.github/workflows/`.

En ren frontend har inga endpoints och ingen datamodell. Hoppa över de sektionerna i stället för att fylla dem.

### Leta efter hemligheter

Läs konfigurationsfiler (`appsettings*.json`, `application.properties`, `.env`, `docker-compose.yml`) och leta efter lösenord, API-nycklar, tokens och connection strings med riktiga uppgifter. Hittas något:
- Säg vilken fil och rad det gäller, men skriv aldrig ut själva värdet.
- Ta aldrig med värdet i utkastet. README:n visar variabelnamnet och ett platshållarvärde.
- Påminn om att en hemlighet som redan är pushad ligger kvar i git-historiken och bör bytas ut.

### Git

Kolla `git remote -v` för användarnamn och reponamn till länkar och badges (GitHub-användarnamnet kan ha ändrats, så använd det aktuella), `git tag` för äldre versioner, standardbranchen (`git remote show origin | grep HEAD`, kan heta `master`) och `git status` för ocommittade ändringar i README:n.

### Läge

**Ny** om README saknas eller bara är en titel, mall eller några rader, annars **ombyggnad** av den befintliga.

### Förslaget

Presentera ett kort förslag:

- **Läge**: ny eller ombyggnad, och vad som är bra i den nuvarande om den finns.
- **Stack**: vilka delar repot har och vad som lästs.
- **Språk**: svenska som standard, engelska om koden, kommentarerna och commits är på engelska.
- **Sektioner** som kommer med, utifrån vad koden ger underlag för (se mallen), och vilka som hoppas över och varför.
- **Visuellt**: vilka badges, vilka Mermaid-diagram, var alerts hamnar och om det finns en livelänk eller skärmdumpar.
- **Innehåll från den gamla README:n** som tas med, och större stycken du vill skriva om (visa före och efter, och låt användaren välja).
- **Hemligheter**, om några hittades.
- **Frågor**: det som inte går att läsa ut ur koden, till exempel livelänk, skärmdumpar, designval, reflektion, om det är en skoluppgift och om AI-raden längst ner ska vara med.

Använd AskUserQuestion för val och godkännande när verktyget finns. Vänta på svar.

## Steg 2: Utkast

- Skriv utkastet till användarens mapp Hämtade filer (`%USERPROFILE%\Downloads` på Windows, `~/Downloads` annars), eller till en annan mapp om användaren har sagt det, med namnet `<reponamn>-README.new.md`. Repot rörs inte i det här steget.
- Skriv ut hela sökvägen till utkastet i svaret. Kan filen skickas i chatten, gör det också.
- Allt som skrivs ska gå att belägga i koden eller i det användaren har sagt. Gissa aldrig. Det som är oklart markeras med `<!-- TODO: ... -->`.
- Kontrollera utkastet innan det visas: alla ankare i innehållsförteckningen matchar en rubrik, varje `<details>` är stängd och har en tom rad efter `</summary>`, klass- och metodnamn i diagrammen finns i koden, och inga hemliga värden finns med.
- Visa utkastet och säg att badges, alerts och Mermaid bara syns renderade: på GitHub efter push, eller i en markdown-förhandsvisning (i VS Code Ctrl+Shift+V, där Mermaid kräver tillägget Markdown Preview Mermaid Support). I en vanlig texteditor syns bara koden.
- Sammanfatta kort vad som är nytt, vilka stavfel som rättats och vilka TODO:s som finns kvar.
- Fråga: acceptera, justera eller avbryt. Vid justering, ändra i utkastet och visa igen.

## Steg 3: Ersätt

**I länkläge finns inget att ersätta.** Utkastet är slutresultatet, och användaren jämför det själv mot README:n på GitHub. När användaren är nöjd, eller avbryter:
- Radera den tillfälliga klonen helt och kontrollera att mappen är borta. Inga kopior av repot får finnas kvar på datorn.
- Säg att klonen är raderad och ge sökvägen till utkastet en sista gång.
- Ge inga git-kommandon.

Raderingen gäller även om flödet avbryts mitt i, och om något går fel. Går det inte att radera, säg exakt vilken mapp användaren behöver ta bort själv.

**I lokalt läge** (en sökväg eller öppen mapp), bara efter att användaren uttryckligen accepterat utkastet:

- Ta en backup av nuvarande `README.md` utanför repot. Har den ocommittade ändringar, säg det innan du ersätter den.
- Kopiera innehållet i utkastet till `README.md` i repot och säg hela sökvägen till den uppdaterade filen.
- Utkastet får ligga kvar. Säg att det kan tas bort när som helst.
- Avbryter användaren i stället: låt `README.md` vara. Utkastet ligger kvar.
- Avsluta med git-kommandona för att committa och pusha README:n, ett per kodblock, och säg att användaren kör dem själv, ett i taget. Committa eller pusha aldrig själv. Varningar om LF/CRLF är ofarliga. Påminn om att GitHub visar standardbranchen, så ligger ändringen på en annan branch måste man växla branch för att se den.
