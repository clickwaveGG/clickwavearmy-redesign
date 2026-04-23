---
tags: [design-system, clickwave, tokens]
projeto: Clickwave Army — Redesign
fase: 3 — Design System Formal
data: 2026-04-23
---

# ClickWave Army — Design System v1.0

> Sistema completo de design tokens, componentes, layout e acessibilidade. Baseado 100% em extração real do site atual + refinamento estratégico.

---

## 0. Princípios de Design

1. **Dark-first, militar, contido.** Preto absoluto, acentos precisos, nunca festivo.
2. **Tipografia é arma.** Serif romântico (Playfair) + mono técnico (JetBrains) criam tensão "arte × operação".
3. **Glass + glow.** Cards translúcidos com `backdrop-blur` sobre BG escuro; glow laranja em ações.
4. **Motion lento e decisivo.** Nada de bounce, nada de feliz. Movimento é peso, não alegria.
5. **Densidade informacional alta.** Labels mono UPPERCASE criam HUD militar.
6. **Autoridade sem arrogância.** Design limpo faz o discurso parecer factual, não agressivo.

---

## 1. Design Tokens

### 1.1 Cores (CSS Variables + Tailwind Config)

```css
:root {
  /* Core */
  --color-brand-black:    #0A0A0A;
  --color-brand-gray:     #1F1F1F;
  --color-brand-orange:   #FF3300;
  --color-white:          #FFFFFF;

  /* Accents */
  --color-accent-purple:  #7C3AED;
  --color-accent-cyan:    #0EA5E9;
  --color-accent-green:   #10B981;

  /* Semantic */
  --color-bg:             var(--color-brand-black);
  --color-bg-elevated:    var(--color-brand-gray);
  --color-text:           var(--color-white);
  --color-text-muted:     rgba(255,255,255,0.7);
  --color-text-subtle:    rgba(255,255,255,0.6);
  --color-text-faint:     rgba(255,255,255,0.4);

  --color-border-subtle:  rgba(255,255,255,0.05);
  --color-border-default: rgba(255,255,255,0.1);
  --color-border-strong:  rgba(255,255,255,0.2);

  --color-surface-1:      rgba(255,255,255,0.03);
  --color-surface-2:      rgba(255,255,255,0.05);
  --color-surface-3:      rgba(255,255,255,0.08);

  /* Brand action */
  --color-action:         var(--color-brand-orange);
  --color-action-hover:   #FF5722; /* orange-600 aproximado */
  --color-action-glow:    rgba(255,51,0,0.35);
  --color-action-ambient: rgba(255,51,0,0.12);

  /* Status */
  --color-status-active:  var(--color-accent-green);
  --color-status-warn:    #F59E0B;
  --color-status-danger:  #EF4444;
}
```

```js
// tailwind.config.js — extend
theme: {
  extend: {
    colors: {
      'brand-black':  '#0A0A0A',
      'brand-gray':   '#1F1F1F',
      'brand-orange': '#FF3300',
      'accent-purple':'#7C3AED',
      'accent-cyan':  '#0EA5E9',
      'accent-green': '#10B981',
    }
  }
}
```

### 1.2 Tipografia

```css
/* Fontes — carregar via @font-face ou Google Fonts preconnect */
/* preconnect: https://fonts.googleapis.com, https://fonts.gstatic.com */

--font-display: 'Playfair Display', ui-serif, Georgia, serif;
--font-sans:    'Inter', ui-sans-serif, system-ui, sans-serif;
--font-mono:    'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, monospace;

/* Escala type — mobile-first */
--text-2xs:  0.625rem;  /* 10px */
--text-xs:   0.75rem;   /* 12px */
--text-sm:   0.875rem;  /* 14px */
--text-base: 1rem;      /* 16px */
--text-lg:   1.125rem;  /* 18px */
--text-xl:   1.5rem;    /* 24px */
--text-2xl:  1.875rem;  /* 30px */
--text-3xl:  2.25rem;   /* 36px */
--text-4xl:  3rem;      /* 48px */
--text-5xl:  3.75rem;   /* 60px — hero desktop */
--text-6xl:  4.5rem;    /* 72px — impacto extra */
```

**Pares tipográficos canônicos:**

```css
/* T1 — Hero Display */
.type-hero {
  font-family: var(--font-display);
  font-size: clamp(2.25rem, 6vw + 0.5rem, 3.75rem); /* 36→60px */
  line-height: 1;
  letter-spacing: -1.5px;
  font-weight: 400;
  color: var(--color-text);
}

/* T2 — Section Heading */
.type-h2 {
  font-family: var(--font-display);
  font-size: clamp(1.875rem, 4vw, 3rem); /* 30→48px */
  line-height: 1.05;
  letter-spacing: -1px;
  font-weight: 400;
}

/* T3 — Card Heading */
.type-h3 {
  font-family: var(--font-display);
  font-size: 1.5rem; /* 24px */
  line-height: 1.33;
  font-weight: 400;
}

/* T-label — Assinatura monospace da marca */
.type-label {
  font-family: var(--font-mono);
  font-size: 0.75rem; /* 12px */
  line-height: 1.625;
  letter-spacing: 0.35px;
  text-transform: uppercase;
  color: var(--color-text-subtle);
}

/* T-body */
.type-body {
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.6;
  color: var(--color-text-muted);
}

/* T-cta */
.type-cta {
  font-family: var(--font-mono);
  font-size: 1rem;
  font-weight: 400;
  letter-spacing: 1.6px;
  text-transform: uppercase;
}
```

### 1.3 Spacing (4px base grid)

```css
--space-0:  0;
--space-1:  0.25rem; /* 4px */
--space-2:  0.5rem;  /* 8px */
--space-3:  0.75rem; /* 12px */
--space-4:  1rem;    /* 16px */
--space-5:  1.25rem; /* 20px */
--space-6:  1.5rem;  /* 24px */
--space-8:  2rem;    /* 32px */
--space-10: 2.5rem;  /* 40px */
--space-12: 3rem;    /* 48px */
--space-16: 4rem;    /* 64px */
--space-20: 5rem;    /* 80px */
--space-24: 6rem;    /* 96px */
--space-32: 8rem;    /* 128px */
--space-40: 10rem;   /* 160px */
--space-48: 12rem;   /* 192px */

/* Section padding canônica */
--section-py-mobile:  var(--space-12); /* 48px */
--section-py-desktop: var(--space-24); /* 96px */
--section-px:         var(--space-6);  /* 24px */
```

### 1.4 Radii (cantos)

```css
--radius-xs:   0.25rem;  /* 4px — micro elementos */
--radius-sm:   0.5rem;   /* 8px */
--radius-md:   1rem;     /* 16px — botões secundários */
--radius-lg:   1.5rem;   /* 24px */
--radius-xl:   2rem;     /* 32px — cards glass */
--radius-full: 9999px;   /* pill — CTAs, nav, chips */
```

### 1.5 Shadows

```css
/* Elevação */
--shadow-card:     0 10px 15px -3px rgba(0,0,0,0.1), 0 4px 6px -4px rgba(0,0,0,0.1);
--shadow-deep:     0 0 20px 0 rgba(0,0,0,0.5);

/* Brand glows */
--shadow-cta-rest:   0 0 40px 0 rgba(255,87,34,0.2);
--shadow-cta-hover:  0 0 30px 0 rgba(255,51,0,0.35);
--shadow-cta-ambient:0 0 60px 0 rgba(255,51,0,0.12);
--shadow-cta-inset:  inset 0 1px 0 0 rgba(255,51,0,0.2);

/* Accent glows */
--shadow-purple:     0 0 0 1px rgba(124,58,237,0.3) inset;
--shadow-cyan:       0 0 0 1px rgba(14,165,233,0.3) inset;

/* Pulse ring (atividade) */
--shadow-pulse:      0 0 12px 4px rgba(255,51,0,0.5);
```

### 1.6 Blur / Backdrop

```css
--blur-card:   blur(24px); /* cards glass principais */
--blur-nav:    blur(12px); /* nav pill */
--blur-subtle: blur(8px);
```

### 1.7 Motion

```css
/* Durações */
--duration-fast:   150ms;
--duration-base:   300ms;
--duration-slow:   500ms;
--duration-epic:   800ms;

/* Easings */
--ease-out:       cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-out:    cubic-bezier(0.4, 0, 0.6, 1);
--ease-decisive:  cubic-bezier(0.7, 0, 0.3, 1); /* militar — corte seco */

/* Animações nomeadas */
@keyframes pulse        { 0%, 100% { opacity: 1 } 50% { opacity: 0.5 } }
@keyframes spin         { to { transform: rotate(360deg) } }
@keyframes infinite-scroll {
  from { transform: translateX(0) }
  to   { transform: translateX(-50%) }
}
@keyframes glow-pulse {
  0%, 100% { box-shadow: 0 0 20px rgba(255,51,0,0.3) }
  50%      { box-shadow: 0 0 40px rgba(255,51,0,0.6) }
}

/* Durations dos loops (do site atual — manter) */
--anim-spin:            15s;
--anim-pulse:           2s;
--anim-infinite-scroll: 40s;

/* reduced-motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 1.8 Breakpoints (Tailwind default — mantidos)

```
sm:  640px
md:  768px    /* quebra mobile → desktop principal */
lg:  1024px
xl:  1280px
2xl: 1536px
```

**Container max-width:** `1600px` centralizado com padding horizontal `24px` mobile / `32px+` desktop.

---

## 2. Componentes

### 2.1 Button

#### Primary (CTA principal)

```html
<button class="btn-primary">COMEÇAR AGORA</button>
```

```css
.btn-primary {
  display: inline-flex; align-items: center; gap: var(--space-2);
  background: var(--color-brand-orange);
  color: var(--color-white);
  padding: var(--space-4) var(--space-8);      /* 16px 32px */
  border-radius: var(--radius-full);
  font: var(--type-cta);                       /* mono uppercase */
  letter-spacing: 1.6px;
  box-shadow: var(--shadow-cta-rest);
  transition: all var(--duration-base) var(--ease-out);
  position: relative; overflow: hidden;
}
.btn-primary:hover {
  background: var(--color-action-hover);
  box-shadow: var(--shadow-cta-hover);
  transform: translateY(-1px);
}
.btn-primary:active { transform: translateY(0) }
.btn-primary:focus-visible {
  outline: 2px solid var(--color-brand-orange);
  outline-offset: 3px;
}
.btn-primary:disabled {
  opacity: 0.5; cursor: not-allowed; box-shadow: none;
}
```

#### Secondary Ghost (por cor de serviço)

```css
/* padrão base */
.btn-ghost {
  width: 100%;
  padding: var(--space-4) 0;
  border-radius: var(--radius-md);         /* 16px */
  border: 1px solid transparent;
  background: transparent;
  font: var(--type-cta);
  font-size: 0.6875rem; /* 11px */
  letter-spacing: 1.1px;
  transition: all var(--duration-base) var(--ease-out);
}

/* variantes por cor */
.btn-ghost--purple {
  color: var(--color-accent-purple);
  background: rgba(124,58,237,0.08);
  border-color: rgba(124,58,237,0.3);
}
.btn-ghost--purple:hover { background: rgba(124,58,237,0.15); border-color: rgba(124,58,237,0.5) }

.btn-ghost--cyan {
  color: var(--color-accent-cyan);
  background: rgba(14,165,233,0.08);
  border-color: rgba(14,165,233,0.3);
}
.btn-ghost--cyan:hover { background: rgba(14,165,233,0.15); border-color: rgba(14,165,233,0.5) }
```

### 2.2 Card (Glass)

```html
<article class="card-glass">
  <span class="badge">ATIVO</span>
  <h3 class="type-h3">Título</h3>
  <p class="type-body">Descrição…</p>
</article>
```

```css
.card-glass {
  background: var(--color-surface-2);          /* rgba(255,255,255,0.05) */
  backdrop-filter: var(--blur-card);
  -webkit-backdrop-filter: var(--blur-card);
  border: 1px solid var(--color-border-default);
  border-radius: var(--radius-xl);             /* 32px */
  padding: var(--space-6);
  position: relative; overflow: hidden;
  transition: border-color var(--duration-base), transform var(--duration-base);
}
.card-glass:hover {
  border-color: rgba(255,255,255,0.2);
  transform: translateY(-2px);
}

/* Variante premium (serviço recomendado) */
.card-glass--featured {
  border-color: rgba(255,51,0,0.3);
  box-shadow: var(--shadow-cta-ambient), inset 0 1px 0 rgba(255,51,0,0.2);
}
```

### 2.3 Badge (Status / Mono label)

```css
.badge {
  display: inline-flex; align-items: center; gap: var(--space-2);
  padding: var(--space-1) var(--space-3);
  font: var(--type-label);
  border-radius: var(--radius-full);
  border: 1px solid var(--color-border-default);
  background: var(--color-surface-1);
}
.badge--active {
  color: var(--color-accent-green);
  border-color: rgba(16,185,129,0.3);
  background: rgba(16,185,129,0.1);
}
.badge--active::before {
  content: ''; width: 6px; height: 6px; border-radius: 50%;
  background: var(--color-accent-green);
  animation: pulse 2s var(--ease-in-out) infinite;
}
```

### 2.4 Nav Pill (header)

```css
.nav-pill {
  display: flex; align-items: center; justify-content: space-between;
  padding: var(--space-2) var(--space-4);           /* mobile */
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: var(--radius-full);
  backdrop-filter: var(--blur-nav);
  box-shadow: var(--shadow-card);
}
@media (min-width: 768px) {
  .nav-pill { padding: var(--space-3) var(--space-6) }
}
.nav-link {
  font-family: var(--font-sans);
  font-size: 0.875rem;
  color: rgba(255,255,255,0.9);
  transition: color var(--duration-base);
}
.nav-link:hover { color: var(--color-white) }
```

### 2.5 Section / Layout shell

```css
.section {
  position: relative; z-index: 10;
  padding: var(--section-py-mobile) var(--section-px);
  background: var(--color-brand-black);
  border-top: 1px solid var(--color-border-subtle);
}
@media (min-width: 768px) {
  .section { padding: var(--section-py-desktop) var(--section-px) }
}
.container {
  max-width: 1600px;
  margin-inline: auto;
}
```

### 2.6 Step Card (Metodologia — 4 passos)

```
PASSO 01
A Oferta Irresistível
------------------------
Aumentamos tanto o valor percebido...
```

```css
.step-card {
  padding: var(--space-10);
  border-radius: var(--radius-md);
  background: var(--color-surface-1);
  border: 1px solid rgba(255,255,255,0.08);
  backdrop-filter: var(--blur-card);
  transition: all var(--duration-base);
}
.step-card:hover {
  border-color: rgba(255,51,0,0.3);
  background: var(--color-surface-2);
}
.step-number {
  font: var(--type-label);
  color: rgba(255,51,0,0.6);
  margin-bottom: var(--space-4);
}
```

### 2.7 Logo Marquee (clientes)

```css
.logo-marquee {
  overflow: hidden; mask-image: linear-gradient(90deg, transparent, #000 10%, #000 90%, transparent);
}
.logo-track {
  display: flex; gap: var(--space-16);
  animation: infinite-scroll 40s linear infinite;
  width: max-content;
}
.logo-track:hover { animation-play-state: paused }
.logo-item { height: 60px; opacity: 0.6; filter: grayscale(1); transition: all var(--duration-base) }
.logo-item:hover { opacity: 1; filter: grayscale(0) }
```

### 2.8 Hero Layout

```
[Bg desktop image | Bg mobile image]  — absolute inset-0, opacity 0.9
[Gradient overlays]                   — from-black/70 left → transparent right
[Content]                             — z-10
  [Nav pill]
  [H1 Marketing é guerra.]            — Playfair 60px, leading-1
  [Sub mono UPPERCASE]                — JetBrains 14px, tracking 0.35px
  [CTA primary]
```

Regras:
- Usar `<picture>` com `<source media>` pro bg desktop/mobile em vez de toggle CSS `hidden md:block`
- H1 controlado por `max-width: 42rem` e `word-wrap`, **sem `<br>` forçado**
- Gradient overlay essencial pra legibilidade (`from-black/70 via-black/30 to-transparent`)

---

## 3. Grid & Layout

- **Grid base:** 12 colunas desktop, 4 colunas mobile (implícito via Tailwind)
- **Gutter:** `24px` mobile, `32px` desktop
- **Container max:** `1600px`
- **Vertical rhythm:** `96px` entre seções desktop, `48px` mobile

---

## 4. Acessibilidade (mandatório)

- [ ] `<html lang="pt-BR">` — **corrigir bug atual (lang=en)**
- [ ] Contraste AA em todo texto (mínimo 4.5:1 body, 3:1 large text)
  - Alerta: `white/60` sobre `#0A0A0A` = ~9.5:1 OK; `white/40` sobre `#0A0A0A` = ~5.8:1 OK
- [ ] Focus visible em 100% dos elementos interativos (outline 2px laranja, offset 3px)
- [ ] `prefers-reduced-motion` respeitado em todas as animações loop
- [ ] Hierarquia de heading: H1 único, H2 por seção, H3 dentro de H2 (corrigir bug atual)
- [ ] Alt text descritivo em todas imagens (logos clientes, time, backgrounds)
- [ ] `<button>` para ações, `<a>` para navegação — nunca inverter
- [ ] Nav keyboard-accessible (tab order, skip links)
- [ ] Touch targets ≥ 44x44px

---

## 5. Estados (state machine dos componentes)

| Componente | rest | hover | focus-visible | active | disabled |
|---|---|---|---|---|---|
| `btn-primary` | orange solid | orange-hover + glow + translateY(-1) | outline laranja | translateY(0) | opacity 0.5 |
| `btn-ghost` | border 0.3 + bg 0.08 | border 0.5 + bg 0.15 | outline cor do ghost | scale(0.98) | opacity 0.5 |
| `card-glass` | border 0.1 | border 0.2 + translateY(-2) | ring orange | — | — |
| `nav-link` | white/90 | white | underline/orange | — | — |

---

## 6. Responsive principles

1. **Mobile-first.** Escreve pra 390px, escala pra cima.
2. **Breakpoint chave: `md: 768px`** — troca layout 1 col → multicol, mostra nav desktop.
3. **Hero H1:** `clamp(2.25rem, 6vw + 0.5rem, 3.75rem)` — escala fluida.
4. **Imagens `<picture>`:** variantes desktop/mobile com `media` (evita hidden/block Tailwind).
5. **Touch-first:** CTA primário full-width até md, depois inline.

---

## 7. Checklist de implementação

### Tokens
- [ ] `:root` vars definidas
- [ ] Tailwind config extendido com cores brand
- [ ] Google Fonts preconnect + fontes carregadas
- [ ] `reduce-motion` media query ativa

### Componentes
- [ ] btn-primary, btn-ghost (3 variantes)
- [ ] card-glass (default + featured)
- [ ] badge (neutral + active)
- [ ] nav-pill
- [ ] step-card
- [ ] logo-marquee
- [ ] hero com `<picture>`

### Layout
- [ ] `<html lang="pt-BR">` corrigido
- [ ] Anchor IDs reais nos links de nav
- [ ] Hierarquia H1/H2/H3 correta
- [ ] Footer completo (contato, redes, legal)
- [ ] Links sociais (Instagram, WhatsApp)
- [ ] Scroll suave entre seções

### Acessibilidade
- [ ] Focus-visible em tudo
- [ ] Alt text completo
- [ ] Keyboard nav testado
- [ ] Contraste validado (axe/Lighthouse)
- [ ] Reduced motion testado

### Performance
- [ ] Imagens `<picture>` com srcset responsivo
- [ ] Background hero em WebP (já é)
- [ ] Lazy loading em logos/time abaixo da dobra
- [ ] Font-display: swap
