---
tags: [brand, clickwave, audit]
projeto: Clickwave Army — Redesign
fase: 2 — Brand Extraction
data: 2026-04-23
---

# Brand ClickWave — Extração Real

> **Regra:** branding extraído do site atual (clickwavearmy.com), não inventado. Todos os tokens abaixo foram capturados de `getComputedStyle` e reproduzem fielmente o que já existe e funciona. O redesign deve elevar, não substituir.

## Identidade

| Campo | Valor |
|---|---|
| Nome | Clickwave |
| Produto público | Clickwave Army |
| Tagline | **Marketing é guerra.** |
| Descrição | Estratégia implacável, clareza de marca e execução tática para dominar o seu mercado. |
| Tom | Militar / bélico / tático / implacável |
| Arquétipo | **Herói guerreiro** (Warrior) + **Governante** (Ruler) — domínio e autoridade |
| Audiência | Empresas que querem sair da invisibilidade e dominar nicho |

## Voz e vocabulário de marca

Léxico bélico consistente (já consolidado no site — NÃO mudar, apenas refinar):

- **Missão / Objetivo primário / Operação / Protocolo**
- **Arsenal / Artilharia / Armas**
- **Exército / Comandantes / General / Coronel / Linha de frente**
- **Incursões / Mobilização / Dominância / Aniquilar**
- **Tráfego de elite / Copywriting bélico / Design de impacto / Inteligência de dados**

Proibido no tom: soft talk, "vamos juntos", "jornada", "parceria" sem peso, emoji, caô de growth hacker.

Aceito: direto, seco, decisivo. Frases curtas. UPPERCASE em badges/labels. Números como métricas militares (V.2.5, CAPACIDADE: 100%, 01/03).

## Paleta (extraída)

### Core

| Token | HEX | RGB | Uso |
|---|---|---|---|
| `brand-black` | `#0A0A0A` | rgb(10,10,10) | Background principal |
| `brand-gray` | `#1F1F1F` | rgb(31,31,31) | Background secundário / chips |
| `brand-orange` | `#FF3300` | rgb(255,51,0) | **Cor de ação — CTA, destaque, urgência** |
| `white` | `#FFFFFF` | rgb(255,255,255) | Texto primário |

### Accent (secundárias — usadas em chips/cards por serviço)

| Token | HEX | Uso observado |
|---|---|---|
| `accent-purple` | `#7C3AED` | Secundário — Web Design / variação premium |
| `accent-cyan` | `#0EA5E9` | Secundário — Vídeo & Conteúdo |
| `accent-green` | `#10B981` | Status ATIVO, confirmações |

### Escalas de transparência (whites) — padrão Tailwind

| Token | Valor | Uso |
|---|---|---|
| `white/90` | rgba(255,255,255,0.9) | Nav hover, texto secundário forte |
| `white/70` | rgba(255,255,255,0.7) | Body copy em bg escuro |
| `white/60` | rgba(255,255,255,0.6) | Labels monospace UPPERCASE |
| `white/40` | rgba(255,255,255,0.4) | Dividers, dots decorativos |
| `white/20` | rgba(255,255,255,0.2) | Borders cards sutis |
| `white/10` | rgba(255,255,255,0.1) | Borders padrão cards glass |
| `white/5` | rgba(255,255,255,0.05) | BG cards glass |
| `white/[0.03]` | rgba(255,255,255,0.03) | BG cards ultra-sutil |

### Escalas do orange (destaques)

| Valor | Uso |
|---|---|
| `brand-orange/60` | Texto em hover/dim |
| `brand-orange/35` | Glow sombra ativa |
| `brand-orange/30` | Border botão ghost |
| `brand-orange/12` | Shadow ambient no CTA |
| `brand-orange/10` | BG soft em cards premium |

## Tipografia

### Famílias (exatas — já carregadas)

| Papel | Família | Fallback |
|---|---|---|
| **Display / Headlines** | `Playfair Display` | `ui-serif, Georgia, serif` |
| **UI / Body** | `Inter` | `ui-sans-serif, system-ui, sans-serif` |
| **Labels / Badges / Mono** | `JetBrains Mono` | `ui-monospace, SFMono-Regular, Menlo, monospace` |

### Escala (observada — já em uso)

| Token | Tamanho | Uso |
|---|---|---|
| `text-xs` | 10–12px | Micro labels, breadcrumbs militares (01/03) |
| `text-sm` | 14px | Nav, body pequeno, mono labels |
| `text-base` | 16px | CTA primário, body |
| `text-lg` | 18px | Nome da marca no header |
| `text-xl` | 24px | H3 |
| `text-3xl` | 30px | Sub-headlines |
| `text-4xl` | 36px | H1 mobile |
| `text-6xl` | 60px | H1/H2 desktop — **hero principal** |
| `text-7xl` | 72px | Variações de impacto |

### Estilos canônicos (não alterar — funcionam)

**Hero H1 / H2:**
```css
font-family: "Playfair Display", serif;
font-size: 60px;            /* mobile: 36px */
font-weight: 400;
line-height: 60px;          /* 1.0 — impacto máximo */
letter-spacing: -1.5px;
color: #FFFFFF;
font-style: italic;         /* algumas variações */
```

**Label monospace UPPERCASE (assinatura da marca):**
```css
font-family: "JetBrains Mono", monospace;
font-size: 14px;            /* labels / body mono */
font-weight: 400;
line-height: 1.625;
letter-spacing: 0.35px;     /* ~ tracking-wider */
text-transform: uppercase;
color: rgba(255,255,255,0.6);
```

**CTA primário (texto):**
```css
font-family: "JetBrains Mono", monospace;
font-size: 16px;
font-weight: 400;
letter-spacing: 1.6px;      /* ~ tracking-widest */
text-transform: uppercase;
```

**Body:**
```css
font-family: Inter, sans-serif;
font-size: 14–16px;
line-height: 1.5–1.6;
color: rgba(255,255,255,0.7);
```

## Motion language

Animações atuais (manter + expandir com restrição):

| Nome | Duração | Easing | Loop | Uso |
|---|---|---|---|---|
| `spin` | 15s | linear | infinite | Elementos decorativos rotativos (lento, nunca distrair) |
| `pulse` | 2s | `cubic-bezier(0.4,0,0.6,1)` | infinite | Status ATIVO, pontos vivos |
| `infinite-scroll` | 40s | linear | infinite | Marquee de logos de clientes |
| `hover-transition` | 300ms | default | — | Botões, borders, cores |

Princípios de motion:
- **Lento e deliberado** — nada de bounce festivo. Marca militar = movimento contido.
- **Glow em hover no CTA primário** (`box-shadow: 0 0 30px rgba(255,51,0,0.35)`)
- **Backdrop-blur** é parte da linguagem (`blur(24px)` em cards glass)
- Respeitar `prefers-reduced-motion`

## Clientes atuais (já no site — logos ativos)

Acquaville · D2 Blocos e Pisos · Dr. Maicon Bandeira · Vitallis · Joile Barreto · Real Calçados · RE/MAX · CS Club · Sertão Fire · Vivi Closet

## Time (Exército Clickwave)

| Nome | Posto | Função |
|---|---|---|
| Pedro Dourado | **General** (Fundador) | Estratégia + Tráfego pago |
| Leonardo | **Coronel** (Co-fundador) | Web Design + Estratégia |
| João Victor | Videomaker | Edição de vídeo |
| Kauan Cabral | Automações | n8n + sistemas |

## Bugs detectados no site atual (oportunidade de correção no redesign)

1. `<html lang="en">` com conteúdo em pt-BR → **corrigir para `lang="pt-BR"`** (SEO + a11y)
2. Links de nav (`Como Funciona`, `Serviços`, `Metodologia`, `Sobre nós`) apontam para `#` sem ancoragem real → implementar scroll suave por IDs
3. Sem `<footer>` detectado → adicionar footer completo (contato, redes, rodapé legal)
4. Sem links sociais no DOM → adicionar Instagram/WhatsApp
5. Quebra de linha forçada no H1 `Marketing é\n\nguerra.` → controlar via tipografia/max-width, não via `<br>` duplo
6. Contraste `white/60` em fundo `#0A0A0A` para texto mono → verificar AA (pode estar no limite)
7. Heading order: há múltiplos H3 antes do H2 "Nosso Exército" → ajustar hierarquia
