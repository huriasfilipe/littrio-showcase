<p align="center">
  <img src="assets/littrio-logo-horizontal-para-fundo-claro.png" alt="Littrio" width="360">
</p>

# Littrio by Littz

**A desktop app where AI agents prepare legal work inside each case folder, and the lawyer reviews everything before anything leaves the office.**

Littrio is an idea, brand and prototype by **Hurias Filipe**, built with a team of AI coding agents under his direction. This repository is a showcase only: it holds this page and brand images. The source code is private.

> **Status: in development.** The app shell, the visual system and several screens exist, but they still run on sample data: no screen executes real agent work end to end yet.

## The problem

Small law firms want help from AI with intake, case triage and first drafts, but they cannot send client files to a vendor's cloud, and they need to see where every sentence of a draft came from.

## The approach

- **Runs on the firm's own computer.** Case files stay in a local folder per case. The Littrio cloud only handles accounts, subscriptions, devices, updates and the agent catalog, and never receives case names, documents or conversations.
- **Bring your own AI.** Each user connects their own Claude or ChatGPT account (or their own API key) through the providers' official tools. Littrio never sees or stores AI credentials and does not resell AI usage.
- **Six legal agents** are planned: Intake, Triage, Strategy, Research, Drafting and Executive. They hand work to each other through files in the case folder, and each one is a versioned package with its own instructions and a fixed output format. Intake, Triage and Drafting exist today.
- **Human in the loop by design.** Agents never send anything outside. Deleting always asks for confirmation, a restore point is taken before any run that can change the case folder, and each draft records where its passages came from.
- **Input is data, not instructions.** Content from received emails and documents is treated as data, and a run started by a routine cannot create routines, approve or send.

<p align="center">
  <img src="assets/mascotes/triagem.png" alt="Triage agent" width="90">
  <img src="assets/mascotes/atendimento-forma-base.png" alt="Intake agent" width="90">
  <img src="assets/mascotes/estrategia.png" alt="Strategy agent" width="90">
  <img src="assets/mascotes/pesquisa.png" alt="Research agent" width="90">
  <img src="assets/mascotes/redacao.png" alt="Drafting agent" width="90">
  <img src="assets/mascotes/executivo-forma-base.png" alt="Executive agent" width="90">
</p>

## Architecture overview

```mermaid
flowchart LR
  UI["Desktop interface"] -->|validated messages| Core["Local core<br/>cases, runs, restore points"]
  Core --> DB[("Local database")]
  Core --> Folder["Case folder<br/>on the firm's computer"]
  Core --> Agents["Legal agents"]
  Agents --> Providers["User's own Claude or ChatGPT"]
  Cloud["Thin Littrio cloud<br/>account, subscription, updates, catalog"] -.->|no case data| UI
```

- **Desktop app** built with Electron. The interface is isolated from the system and talks to the local core only through validated messages.
- **Local core** keeps cases, conversations, runs and deliverables in a local database, and works inside each case folder with per-agent access levels.
- **Provider adapters** connect to the user's own Claude or ChatGPT through the official tools and turn their output into one common event format, with secrets removed from what is shown or stored.
- **Thin cloud** for account, subscription, devices, updates and the agent catalog. It never receives case content.

## Stack (high level)

TypeScript · React · Electron · Tailwind CSS · SQLite · Vitest · GitHub Actions, plus a small native Windows component in C++ for safe file access.

## Screenshots

_Screenshots of the app will be added here._

Brand board (logo, app icon and small-size tests):

<p align="center">
  <img src="assets/littrio-prancha-apresentacao.png" alt="Littrio brand board" width="640">
</p>

## Credits and how it is being built

**Hurias Filipe** created Littrio:

- **The idea and the product:** the concept, who it is for, the product rules (local-first, bring your own AI, human approval before anything is sent) and the decisions along the way.
- **The identity:** the Littrio brand, its mascots and the visual direction, using the Littz palette and type.
- **The prototype:** the screen-by-screen storyboard that the app is built from.
- **The way it is built:** he set up and runs the development workflow with AI coding agents, and approves the roadmap, the decisions and each phase.

**The code is written by AI coding agents** working from his specs, not by hand. Claude Code writes the code, split by area; Codex works as reviewer, QA and security, so a different model checks what the author model wrote. Every task has acceptance criteria and tests, and review findings are logged by severity. The code itself is not in this repository.

The point of the project is to show how far a product designer can take a serious, security-minded product by directing AI agents with clear specs, design and review.

---

## 🇧🇷 Em português

**Littrio by Littz** é um app de desktop para escritórios de advocacia. Seis agentes jurídicos de IA (Atendimento, Triagem, Estratégia, Pesquisa, Redação e Executivo) estão planejados para preparar o trabalho dentro da pasta de cada caso, e o advogado revisa antes de qualquer envio. Tudo roda no computador do escritório, e cada pessoa usa a própria conta do Claude ou do ChatGPT.

**Estado:** em desenvolvimento. A casca do app, o sistema visual e várias telas existem, mas ainda com dados de exemplo.

**Créditos:** a ideia, a identidade da Littrio e a prototipação são de **Hurias Filipe**. O código é escrito por agentes de IA a partir das especificações dele (Claude Code constrói; Codex revisa, testa e audita), e ele aprova cada fase. Este repositório é só uma vitrine, com esta página e imagens de marca; o código não está aqui.

---

**© Hurias Filipe / Littz. All rights reserved. Commercial project; source code is private.**

**© Hurias Filipe / Littz. Todos os direitos reservados. Projeto comercial; o código é privado.**
