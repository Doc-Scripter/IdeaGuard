***

# PromptSafe Studio

Private‑first brainstorming web application that lets you ideate with LLMs **without exposing your real IP, clients, or internal architecture**.

PromptSafe Studio sits between your local ideas and external LLM APIs. It redacts and abstracts sensitive details on your machine, sends only anonymized prompts to upstream models, then compiles the results back into structured feature ideas, risks, and next steps.

***

## Why PromptSafe Studio

Founders, PMs, and engineers increasingly rely on LLMs to brainstorm products, features, and architectures—but raw prompts often contain: internal project codenames, client names, URLs, repo paths, metrics, experiments, and other IP you do not want to hand to third‑party APIs.

PromptSafe Studio gives you a **safe “IP brain” on your device** plus an **anonymized “pattern generator” lane** that talks to external LLMs.

***

## Key Features

### 1. Local IP Workspace

- Local‑only projects that store your real product names, clients, metrics, and architecture.  
- Entity map editor to define mappings like:  
  - `[PRODUCT_A] → WAKATI analytics dashboard`  
  - `[CLIENT_SEGMENT_1] → Kenyan agri‑research orgs`  
  - `[KPI_RETENTION] → 30‑day active cohort metric`  
- All raw ideas and mappings stay on your machine.

### 2. Redaction & Abstraction Engine

- Deterministic rules and regex for: emails, URLs, repo paths, IDs, internal domains, API keys.  
- Dictionary lists for custom entities (product codenames, partners, services, tables).  
- Optional lightweight NER model for people/orgs on CPU‑only machines.  
- Optional paraphrasing step to rewrite prompts around placeholders so they are natural but non‑reversible.

### 3. Dual‑Tab Brainstorming

- **Local tab (“True idea”)**  
  - You write and refine the real idea with full IP context.  
  - The app decides what can be shared externally and what must stay local.

- **API tab (“Anonymized brainstorm”)**  
  - Sends only abstracted prompts with tokens like `[PRODUCT_A]`, `[MODULE_RETENTION]`, `[USER_SEGMENT_2]`.  
  - Connects to your chosen LLM providers (OpenRouter, OpenAI, Anthropic, etc.).  
  - Receives ideas and patterns that never contain your raw identifiers.

### 4. Structured Output Composer

- Takes LLM responses and automatically organizes them into sections such as:  
  - **Features**: 1, 2, 3  
  - **Issues / Risks to watch**: 1, 2, 3  
  - **Experiments / Next steps**: 1, 2, 3  
- Stores outputs as JSON or Markdown for easy editing, diffing, and export.

### 5. Integrations & Export (Planned)

- Export brainstorm outputs directly into:  
  - Jira / Linear tickets  
  - Notion / Confluence pages  
  - GitHub issues / project boards  
- CLI and editor extensions (VS Code etc.) so every prompt from your dev tools can pass through PromptSafe Studio first.

***

## Architecture Overview

- **Frontend**: Web application (Express React) providing the dual‑pane brainstorming UI.  
- **Local Brain Service**:  
  - Stores projects, mappings, and local notes.  
  - Runs redaction and optional small models on CPU (no GPU required).  
- **API Gateway Layer**:  
  - Handles connections to external LLM providers with your own API keys.  
  - Enforces that only anonymized prompts ever leave the local brain.  

The design targets low‑end machines: the redactor is primarily rule‑based with optional lightweight models so it can run comfortably on CPU.

***

## Project Status

This is an early‑stage concept and reference implementation. Roadmap ideas:

- [ ] Core local project + mapping editor  
- [ ] Redaction engine (rules + dictionaries + NER)  
- [ ] Minimal external LLM API connector  
- [ ] Basic “Features / Issues / Experiments” composer  
- [ ] Export to Markdown / JSON  
- [ ] Integrations (Jira, Notion, GitHub)  
- [ ] VS Code / CLI integration  

***
