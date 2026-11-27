# Smart Prompt: Domain Vocabulary and Terminology Architect

> Article and context on Vibemaker: [Domain Vocabulary Architect](https://vibemaker.cz/clanek/architekt-oboroveho-slovniku/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/architekt-oboroveho-slovniku/">
    <img src="docs/nahled.gif" alt="Domain Vocabulary Architect">
  </a>
</p>

[Česky](README.cs.md)

A prompt for builders, educators and non-specialists that translates everyday lay descriptions into exact industry terminology, an anti-glossary and a reusable calibration prompt tailored to a specific AI tool.

## Run

1. Open [en/smart-domain-vocabulary-architect.md](en/smart-domain-vocabulary-architect.md) (or the Czech edition [cs/smart-prompt-architekt-slovniku-a-pojmu.md](cs/smart-prompt-architekt-slovniku-a-pojmu.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. Phase 6 stop-guard asks 4 diagnostic questions (goal, experience level, target AI tool, prompt language) before generating the glossary.

## Features

- Defines a tailored Domain Profile with expert role and 1–2 recognized international standards.
- Builds an Anti-Glossary table of at least 6–8 vague amateur phrasings paired with exact technical replacements.
- Maps 5 project-specific layers with 5–7 key terms each, including definition, lay equivalent and tool-calibrated prompt example.
- Outputs a ready-to-paste Personal Calibration Prompt in a standalone code block for Custom Instructions or system prompts.

## What it is not

This repository is a prompt specification, not a dictionary database or terminology lookup API. Generated glossaries reflect the host LLM's domain knowledge.

## Languages

Both `en/smart-domain-vocabulary-architect.md` and `cs/smart-prompt-architekt-slovniku-a-pojmu.md` share the same 4-question diagnostic and 5-layer glossary format.

## Data and privacy

Static Markdown files only. No telemetry, accounts or external calls.

## Files

| File | Purpose |
|---|---|
| [en/smart-domain-vocabulary-architect.md](en/smart-domain-vocabulary-architect.md) | English prompt edition |
| [cs/smart-prompt-architekt-slovniku-a-pojmu.md](cs/smart-prompt-architekt-slovniku-a-pojmu.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/smart-domain-vocabulary-architect)
