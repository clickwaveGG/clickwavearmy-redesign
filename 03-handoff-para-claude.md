---
tags: [handoff, claude-prompt, clickwave]
projeto: Clickwave Army — Redesign
fase: 4 — Handoff pra Claude Code
data: 2026-04-23
uso: Cole este arquivo inteiro (ou os blocos relevantes) no Claude Code dentro do repo do site
---

# 🎯 HANDOFF — Redesign clickwavearmy.com

> **Pra colar no Claude Code:** este documento tem TUDO que ele precisa. Missão, contexto, brand, design system completo, diretrizes de melhoria e critérios de sucesso. Zero ambiguidade.

---

## 🎖️ MISSÃO

Você vai executar um **refinamento visual e estrutural** do site `clickwavearmy.com` (React + Vite + Tailwind).

O site **já está conceitualmente correto** — tema "Marketing é guerra", militar/tático, dark com laranja `#FF3300`, tipografia Playfair Display + JetBrains Mono + Inter. **Não reescreva do zero. Não mude o conceito. Não suavize o tom.**

Sua tarefa é **elevar a execução** aplicando o design system oficial abaixo, corrigindo bugs detectados e polindo a qualidade visual, interativa e de acessibilidade.

---

## 📋 CONTEXTO

- **Cliente:** ClickWave (agência de marketing digital)
- **Fundadores:** Pedro Dourado (General) + Leonardo (Coronel — o usuário que te contratou)
- **Tom obrigatório:** militar, bélico, implacável, decisivo. Léxico: missão, arsenal, artilharia, exército, comandante, dominância, aniquilar, incursão, tática. **Não suavize.**
- **Stack:** React + Vite + TailwindCSS
- **URL de referência (estado atual):** https://clickwavearmy.com/

---

## 🎨 BRAND TOKENS (não inventar, usar exatos)

### Cores
```js
// tailwind.config.js
extend: {
  colors: {
    'brand-black':   '#0A0A0A',
    'brand-gray':    '#1F1F1F',
    'brand-orange':  '#FF3300',       // CTA, urgência, destaque
    'accent-purple': '#7C3AED',       // Web Design
    'accent-cyan':   '#0EA5E9',       // Vídeo
    'accent-green':  '#10B981',       // Status ATIVO
  }
}
```

### Tipografia
```
Display/Headlines:  'Playfair Display', serif    — weight 400, leading 1, tracking -1.5px
UI/Body:            'Inter', sans-serif          — weight 400, leading 1.6
Labels/Mono/CTA:    'JetBrains Mono', monospace  — UPPERCASE, tracking 0.35–1.6px
```

### Regra de tipografia canônica (copia fiel do site)
- **Hero H1:** Playfair, `clamp(2.25rem, 6vw + 0.5rem, 3.75rem)`, line-height 1, letter-spacing -1.5px
- **Labels/subs:** JetBrains Mono, 12–14px, UPPERCASE, letter-spacing 0.35px, opacity 0.6
- **CTA primário:** JetBrains Mono, 16px, UPPERCASE, letter-spacing 1.6px

### Motion (do site, manter)
- `spin` 15s linear infinite
- `pulse` 2s cubic-bezier(0.4,0,0.6,1) infinite
- `infinite-scroll` 40s linear infinite (marquee de logos)
- Hover transitions: 300ms

---

## 🧱 DESIGN SYSTEM OBRIGATÓRIO

**O design system completo está em `02-design-system.md`** (mesmo diretório). Use-o como bíblia. Abaixo, o resumo operacional:

### CTA primário (padrão exato — NÃO inventar variação)
```html
<button class="group relative overflow-hidden bg-brand-orange text-white
               px-5 py-2.5 md:px-8 md:py-4 rounded-full
               text-xs md:text-base font-mono uppercase tracking-widest
               hover:bg-orange-600 transition-all duration-300
               shadow-[0_0_40px_0_rgba(255,87,34,0.2)]
               hover:shadow-[0_0_30px_0_rgba(255,51,0,0.35)]
               focus-visible:outline-2 focus-visible:outline-brand-orange focus-visible:outline-offset-[3px]">
  COMEÇAR AGORA!
</button>
```

### Card glass (padrão)
```html
<article class="backdrop-blur-xl bg-white/5 border border-white/10
                rounded-[2rem] p-6 relative overflow-hidden
                hover:border-white/20 transition-all duration-300">
  <!-- conteúdo -->
</article>
```

### Badge ATIVO (com dot pulse verde)
```html
<span class="inline-flex items-center gap-2 px-3 py-1 rounded-full
             border border-emerald-500/30 bg-emerald-500/10
             font-mono text-[10px] uppercase tracking-wider text-emerald-500">
  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
  ATIVO
</span>
```

### Nav pill
```html
<header class="flex items-center justify-between
               py-2 px-4 md:py-3 md:px-6
               rounded-full backdrop-blur-md
               bg-white/10 border border-white/20 shadow-lg">
  <!-- logo + links + login -->
</header>
```

### Seção padrão
```html
<section class="py-12 md:py-24 px-6 bg-brand-black
                border-t border-white/5 relative z-10">
  <div class="max-w-[1600px] mx-auto">
    <!-- conteúdo -->
  </div>
</section>
```

---

## ✅ ENTREGAS OBRIGATÓRIAS

### 1. Correções críticas (bugs detectados — FIX ANTES DO RESTO)

1. **`<html lang="en">` → `<html lang="pt-BR">`** (index.html)
2. **Links de nav** (`Como Funciona`, `Serviços`, `Metodologia`, `Sobre nós`) vão pra `#` sem destino → adicionar IDs reais nas seções (`#como-funciona`, `#servicos`, `#metodologia`, `#sobre`) + scroll suave (`html { scroll-behavior: smooth }`)
3. **Heading hierarchy:** há múltiplos H3 fora de H2 → revisar outline (H1 única no hero, H2 por seção, H3 dentro)
4. **Quebra forçada no H1** (`Marketing é\n\nguerra.`) → remover `<br>` ou `\n\n`, usar `max-width` no container do H1 e deixar o flow quebrar naturalmente
5. **Sem `<footer>`** → adicionar footer com: logo, links nav, redes sociais (Instagram, WhatsApp), contato, rodapé legal ("© 2026 ClickWave. Marketing é guerra.")
6. **Sem links sociais no DOM** → adicionar ícones + href reais (pedir ao usuário Leonardo os handles se ausentes)
7. **`focus-visible` ausente em muitos elementos** → auditoria com `:focus-visible { outline: 2px solid #FF3300; outline-offset: 3px }` global como fallback

### 2. Polimento visual

1. **Hero:**
   - Usar `<picture>` com `<source media="(max-width: 767px)">` pra bg mobile em vez de toggle `hidden md:block`
   - Overlay gradient atual (`from-black/70 via-black/30 to-transparent` + `from-black/80 via-transparent` + `from-black/40`) — manter
   - H1: testar também uma versão com itálico parcial em "guerra." pra criar tensão Playfair
   - Adicionar um **sub-label mono UPPERCASE** acima do H1 ("// PROTOCOLO CLICKWAVE-01" ou equivalente) pra reforçar HUD militar
   - CTA com **ring de glow animado sutil** em loop lento (respeitar reduced-motion)

2. **Seção "A Missão" + "O Arsenal":**
   - Ótima densidade informacional (HUD cards), manter
   - Adicionar micro-animação de "boot" ao entrar no viewport (fade + slide-up 400ms stagger 80ms por item) — Intersection Observer

3. **Seção "Nosso Exército":**
   - Cards do time com **hover reveal** — rest: foto + nome + posto; hover: overlay com bio curta
   - Adicionar **posto visual** (chevron/estrela) ao lado do nome

4. **Seção "Metodologia — Nosso Arsenal" (4 passos):**
   - Numeração PASSO 01–04 em mono (mantém) — aumentar destaque com **linha conectora vertical** laranja entre os passos no desktop
   - Adicionar ícone militar sutil por passo (alvo, radar, escudo, gráfico ascendente)

5. **Seção "Nossos Serviços":**
   - Card featured (`★ RECOMENDADO`) com **ring laranja animado** e glow ambient
   - Fix do layout mobile dos 3 cards (stack vertical com featured no topo)

6. **Marquee de logos:**
   - Aplicar `mask-image` nas bordas pro fade suave
   - Pausar no hover (já existe? confirmar)
   - Grayscale por padrão, colorido no hover

### 3. Acessibilidade (mandatório — nenhuma regressão)

- Contraste AA em todos os textos
- Focus visible em 100% dos interativos
- `prefers-reduced-motion` respeitado em spin/pulse/infinite-scroll/entrance animations
- Alt descritivo em todas imagens
- Skip link "Pular para conteúdo"
- Touch targets ≥ 44x44px mobile
- Validar com axe DevTools — zero erros críticos

### 4. Performance

- Fonts com `font-display: swap` e preload só das críticas (Playfair 400, Inter 400, JetBrains 400)
- Background hero em WebP (já está) + `<picture>` com srcset responsivo (`sizes="100vw"`)
- Logos clientes e fotos do time: `loading="lazy"` + `decoding="async"`
- Remover CSS não utilizado (PurgeCSS via Tailwind já cuida)
- Target Lighthouse: **Performance ≥ 90, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 95**

---

## 🚫 NÃO FAÇA

- **Não mude o conceito militar.** O tom é a marca. Não suavize léxico.
- **Não invente novas cores** fora da paleta oficial (brand-black, brand-gray, brand-orange, accent-purple, accent-cyan, accent-green).
- **Não troque as fontes.** Playfair + Inter + JetBrains são canônicas.
- **Não adicione bounce/spring animations.** Motion é lento, contido, decisivo.
- **Não adicione emojis** no conteúdo visual do site (só em UI interna de código se ajudar).
- **Não reescreva a copy.** Só ajuste micro-bugs (pontuação, hierarquia).
- **Não altere a arquitetura de rotas.** É SPA single-page com seções ancoradas.

---

## 🎯 CRITÉRIOS DE SUCESSO

O redesign está **pronto** quando:

1. [ ] Todos os 7 bugs críticos da seção "Correções críticas" foram resolvidos
2. [ ] Todo componente usa tokens do design system (sem valores mágicos hardcoded)
3. [ ] Lighthouse mobile: Perf ≥ 90, A11y ≥ 95, Best Practices ≥ 95, SEO ≥ 95
4. [ ] Axe DevTools: zero erros críticos/sérios
5. [ ] Visual consistency: cards, botões, badges, labels seguem padrões canônicos em 100% dos usos
6. [ ] Mobile (390px) e desktop (1440px) testados — nenhum overflow, nenhum texto cortado, hierarquia clara
7. [ ] Teclado-only: pode navegar e usar o site inteiro sem mouse, focus sempre visível
8. [ ] `prefers-reduced-motion` testado: animações suprimidas ou reduzidas
9. [ ] Tom militar/bélico preservado e reforçado (não suavizado)

---

## 📁 ARQUIVOS DE REFERÊNCIA (neste projeto)

- `01-brand-extracted.md` — Brand completo, vocabulário, tokens brutos, bugs detectados
- `02-design-system.md` — Design system formal (tokens CSS + componentes + regras)
- `03-handoff-para-claude.md` — **ESTE arquivo** (briefing operacional)
- `audit/01-desktop-hero.jpeg` — Screenshot hero desktop atual
- `audit/02-desktop-fullpage.jpeg` — Screenshot desktop full page atual
- `audit/03-mobile-fullpage.jpeg` — Screenshot mobile full page atual

---

## 🪖 INSTRUÇÃO FINAL PRO CLAUDE

Comece executando na ordem:

**Etapa 1 — Setup (30 min):**
1. Lê `01-brand-extracted.md` + `02-design-system.md` inteiros
2. Atualiza `tailwind.config.js` com cores, fontes, radii, shadows, animations do design system
3. Adiciona `:root` CSS vars em `src/index.css`
4. Corrige `<html lang="pt-BR">` em `index.html`
5. Adiciona scroll-behavior smooth e focus-visible global

**Etapa 2 — Correções críticas (1h):**
6. IDs nas seções + âncoras reais nos links de nav
7. Fix hierarquia de headings
8. Remove `<br>` forçado do H1
9. Cria `<Footer>` component com redes, contato, legal
10. Adiciona skip link

**Etapa 3 — Componentes canônicos (2–3h):**
11. Extrai componentes: `<Button>` (primary, ghost com variantes), `<CardGlass>`, `<Badge>`, `<NavPill>`, `<SectionShell>`, `<StepCard>`, `<LogoMarquee>`, `<Hero>`
12. Substitui todos os usos ad-hoc no JSX pelos componentes

**Etapa 4 — Polimento (2h):**
13. Entrance animations via Intersection Observer (stagger, respeitando reduced-motion)
14. Hover states em cards do time, cards de serviço, logos marquee
15. Linha conectora nos 4 passos da metodologia
16. `<picture>` no hero bg

**Etapa 5 — Validação (30 min):**
17. Roda Lighthouse mobile + desktop — ajusta até bater metas
18. Roda axe DevTools — zero críticos
19. Testa teclado-only em todas as seções
20. Testa reduced-motion (DevTools → Rendering → Emulate CSS media feature)

**Reporta:** screenshots before/after em desktop e mobile, scores do Lighthouse, checklist marcado.

---

**— Coronel Leonardo**
*"Execução tática. Zero amadorismo. Dominância absoluta."*
