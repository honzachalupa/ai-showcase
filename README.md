# AI-Assisted Development - Trendy 2025-2026

Přehled klíčových trendů ve vývoji softwaru s pomocí AI.

**Aktualizováno:** 05.04.2026

## 🔔 Novinky (poslední 2 týdny)

### 1. Gemma 4 (Google, 02.04.2026)

- Nová generace otevřených modelů zaměřená na reasoning a agentic workflow.
- Apache 2.0 licence, vhodné pro komerční i interní nasazení.
- Nativní multimodalita (text + obraz, u menších variant i audio) a dlouhý kontext.
- 📁 Ukázka v repu: `./06-local-models/ollama-basic.js` (lokální modely přes Ollama)

### 2. Microsoft Agent Framework 1.0 (03.04.2026)

- Production-ready verze s dlouhodobě stabilním API.
- Multi-agent orchestrace, MCP integrace a workflow engine pro enterprise scénáře.
- Silnější propojení agentů, nástrojů a memory providerů.
- 📁 Ukázky v repu: `./01-ai-agents/multi-agent-system.js`, `./01-ai-agents/anthropic-tool-calling.js`

### 3. Copilot Cloud Agent: plánování, research a branch-first flow (01.-03.04.2026)

- Agent umí nejprve vytvořit plán, potom implementovat změny.
- Nově může pracovat na branchi bez okamžitého vytvoření PR.
- Přibyly organizační guardrails (runner controls, signed commits, firewall rules).
- 📁 Ukázky v repu: `./04-code-review/ai-code-review.js`, `./05-context-management/semantic-code-search.js`

### 4. GitHub Copilot SDK (public preview, 02.04.2026)

- SDK ve více jazycích (TypeScript, Python, Go, .NET, Java).
- Přináší připravený agent runtime: tool calling, streaming, file ops, multi-turn sessions.
- Umožňuje BYOK i enterprise integrace bez stavby orchestrace od nuly.
- 📁 Ukázka v repu: `./07-ai-frameworks/vercel-ai-sdk.js` (analogický pattern pro streaming + tools)

## 🚀 Hlavní oblasti v repozitáři

### 1) AI Agents a orchestrace

- `./01-ai-agents/`
- Tool calling, multi-agent spolupráce, structured outputs, reasoning.

### 2) React AI aplikace

- `./02-react-ai-apps/`
- Integrace AI funkcí do frontend workflow.

### 3) Prompt patterns

- `./03-prompt-patterns/`
- Chain of Thought, ReAct, few-shot dynamické prompty.

### 4) AI code review a kvalita

- `./04-code-review/`
- Automatizované review scénáře, chyby, návrhy oprav.

### 5) Context management a semantic search

- `./05-context-management/`
- Kontextové vyhledávání nad kódem a RAG-like přístup.

### 6) Lokální modely

- `./06-local-models/`
- Ollama workflow pro private/local inference.

### 7) AI frameworky

- `./07-ai-frameworks/`
- SDK přístupy, tool orchestrace, provider abstraction.

### 8) Open-source modely a praktické dovednosti

- `./08-open-source-models/`, `./09-ai-skills/`, `./10-ai-devops/`
- Přehled modelů, skill patterns, provozní use-cases.

## ⚡ Rychlé spuštění ukázek

```bash
npm install

# Agenti
npm run demo:agents

# Prompt patterns
npm run demo:cot
npm run demo:react

# Code review
npm run demo:code-review

# Semantic search
npm run demo:semantic-search

# Lokální modely (Ollama)
npm run demo:ollama
```

## 📚 Další dokumentace

- `TRENDS.md` - chronologické update trendů
- `MODEL-RECOMMENDATIONS.md` - doporučení modelů podle use-case
- `QUICKSTART.md` - krok za krokem průvodce
- `CHANGELOG.md` - historie změn