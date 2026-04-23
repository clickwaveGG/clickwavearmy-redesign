---
tags: [projeto, clickwave, redesign]
status: ready-for-claude
data-inicio: 2026-04-23
---

# ClickWave Army — Redesign

Projeto de refinamento visual e estrutural do site `clickwavearmy.com`.

## Estrutura

| Arquivo | Propósito |
|---|---|
| `01-brand-extracted.md` | Brand real extraído do site atual (paleta, tipos, tom, bugs) |
| `02-design-system.md` | Design System v1.0 completo (tokens + componentes + regras) |
| `03-handoff-para-claude.md` | **Doc principal** — briefing pronto pra colar no Claude Code |
| `audit/` | Screenshots do estado atual (desktop + mobile + hero) |

## Como usar

1. Abre o Claude Code no repo do site (o projeto React/Vite do clickwavearmy)
2. Cola o conteúdo de `03-handoff-para-claude.md` como primeira mensagem
3. O Claude segue as 5 etapas do briefing e reporta before/after + Lighthouse

## Status

- [x] Fase 1 — Audit
- [x] Fase 2 — Brand extraction
- [x] Fase 3 — Design System
- [x] Fase 4 — Handoff doc
- [ ] Fase 5 — Execução pelo Claude (no repo)
- [ ] Fase 6 — QA + deploy
