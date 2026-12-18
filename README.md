<a id="readme-top"></a>

<div align="center">

# Claude-skills

**Skills och plugins jag har byggt för att automatisera mitt eget utvecklingsarbete med Claude**

![Claude](https://img.shields.io/badge/Claude-skills-D97757?logo=anthropic&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-instruktioner-000000?logo=markdown&logoColor=white)
![Språk](https://img.shields.io/badge/språk-svenska-006AA7)

[Vad är en skill](#vad-är-en-skill) · [Skills](#skills) · [Plugins](#plugins) · [Installera](#installera)

</div>

Här samlar jag det jag byggt för att få Claude att jobba på mitt sätt: README:er enligt en fast mall och planer som lokala modeller klarar av att följa. Allt är skrivet på svenska.

## Vad är en skill

En skill är en mapp med en `SKILL.md`: instruktioner som Claude läser in när uppgiften passar, plus eventuella mallar och exempel. Det gör att samma arbetsflöde blir likadant varje gång, utan att jag behöver förklara det på nytt.

## Skills

| Skill | Vad den gör |
|---|---|
| [readme-repo-polish](skills/readme-repo-polish) | Går igenom ett repo och skriver en README enligt en fast mall: header, badges, navigering, Mermaid-diagram och alerts. Tre steg med godkännande emellan: förslag, utkast, ersätt. Letar efter hemligheter i konfigurationen och tar aldrig med dem. |
| [lokal-ai-fasplan](skills/lokal-ai-fasplan) | Skriver fasplaner med små tasks som en lokal modell (aider + Ollama) kan genomföra. Claude skriver de svåra "givna filerna" och typkontrollerar all kod innan den hamnar i en prompt. Skräddarsydd för mitt portfolio-repo, men visar metoden. |

### readme-repo-polish

```mermaid
flowchart LR
    R[Repo eller GitHub-länk] --> A[1. Analys och förslag]
    A -- godkänt --> U[2. Utkast utanför repot]
    U -- justera --> U
    U -- accepterat --> E[3. Ersätt README.md]
```

Mallen finns i [references/template.md](skills/readme-repo-polish/references/template.md) och ett färdigt resultat i [examples/example-README.md](skills/readme-repo-polish/examples/example-README.md). Den här README:n och den i [lokal-ai-kodning](../lokal-ai-kodning) följer samma stil.

### lokal-ai-fasplan

Bygger på erfarenheterna i mitt repo om lokal AI-kodning: lokala modeller kopierar korta block bra men är dåliga på logik med kantfall och långa filer. Därför skriver Claude allt svårt i förväg och lämnar små, exakta luckor till den lokala modellen.

> [!NOTE]
> Den här skillen innehåller sökvägar och regler för just mitt projekt. Vill du använda den själv behöver avsnitten om repo och verktyg skrivas om.

## Plugins

| Plugin | Vad den gör |
|---|---|
| [gated-flow](https://github.com/nollable/github-kit) | Claude Code-plugin som ställer in ett GitHub-repo för flödet feature → develop → main: develop-branch, rulesets och rätt merge-inställningar. Visar alltid en plan och väntar på ok, och rör aldrig koden i repot. Ligger i ett eget repo, [nollable/github-kit](https://github.com/nollable/github-kit). |

## Installera

**Claude-appen:** zippa en skill-mapp och ladda upp den som skill under inställningarna.

**Claude Code:** kopiera mappen till `~/.claude/skills/`:

```bash
cp -r skills/readme-repo-polish ~/.claude/skills/
```

<div align="right"><a href="#readme-top">Till toppen</a></div>
