# Smart Prompt: Architekt oborového slovníku a pojmů

> Online článek a kontext na Vibemaker: [Architekt oborového slovníku](https://vibemaker.cz/clanek/architekt-oboroveho-slovniku/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/architekt-oboroveho-slovniku/">
    <img src="docs/nahled.gif" alt="Architekt oborového slovníku">
  </a>
</p>

[English](README.md)

Prompt pro tvůrce, učitele i laiky, který převádí nejasné laické popisy do přesné oborové terminologie, vytváří anti-slovník častých chyb a generuje osobní kalibrační prompt pro konkrétní AI nástroj.

## Spuštění

1. Otevřete soubor [cs/smart-prompt-architekt-slovniku-a-pojmu.md](cs/smart-prompt-architekt-slovniku-a-pojmu.md) (nebo anglickou verzi [en/smart-domain-vocabulary-architect.md](en/smart-domain-vocabulary-architect.md)).
2. Zkopírujte celý obsah souboru a vložte jej jako systémový prompt nebo první zprávu do svého AI asistenta (ChatGPT, Claude, Gemini či jiného kompatibilního nástroje).
3. Odpovězte na vstupní diagnostické otázky z Fáze 1. Stop-pojistka ve Fázi 6 nejprve položí 4 vstupní otázky (cíl projektu, úroveň zkušeností, zvolený AI nástroj a jazyk promptování).

## Funkce

- Vytvoří profil domény s profesní rolí experta a 1–2 uznávanými mezinárodními standardy.
- Sestaví anti-slovník s minimálně 6–8 typickými laickými frázemi a jejich přesnými odbornými ekvivalenty.
- Zmapuje 5 oborových vrstev po 5–7 klíčových pojmech včetně definice, laického popisu a příkladu použití v konkrétním AI nástroji.
- Vygeneruje samostatný osobní kalibrační prompt v kódovém bloku pro vložení do Custom Instructions nebo systémového promptu.

## Co projekt není

Tento repozitář je specifikace promptu, nikoli slovníková databáze ani API. Výsledný glosář vychází ze znalostí použitého jazykového modelu.

## Jazyky

Anglická verze `en/smart-domain-vocabulary-architect.md` i česká verze `cs/smart-prompt-architekt-slovniku-a-pojmu.md` používají shodnou 4krokovou diagnostiku a 5vrstvý formát glosáře.

## Data a soukromí

Pouze statické Markdown soubory bez telemetrie, účtů a externích volání.

## Soubory

| Soubor | Účel |
|---|---|
| [cs/smart-prompt-architekt-slovniku-a-pojmu.md](cs/smart-prompt-architekt-slovniku-a-pojmu.md) | Česká varianta promptu |
| [en/smart-domain-vocabulary-architect.md](en/smart-domain-vocabulary-architect.md) | Anglická varianta promptu |
| [README.md](README.md) | Anglická dokumentace |
| [README.cs.md](README.cs.md) | Česká dokumentace |
| [CHANGELOG.md](CHANGELOG.md) | Historie verzí |
| [LICENSE](LICENSE) | Veřejné uvolnění CC0 1.0 Universal |

## Licence a autor

Texty promptů i dokumentace jsou uvolněny jako volné dílo pod licencí [CC0 1.0 Universal](LICENSE). Uvedení autora má informační charakter.

### Autor

**Luděk Sušický** — biolog, středoškolský a vysokoškolský učitel informatických předmětů

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — další vzdělávací projekty a otevřené aplikace

[Repozitář na GitHubu](https://github.com/siberius/smart-domain-vocabulary-architect)
