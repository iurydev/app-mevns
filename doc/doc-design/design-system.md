# 🌿 mevns — Design System

> Documentação oficial de design do aplicativo mevns.  
> Clínica da Dra. Milena Carvalho — Saúde integrativa: Nutrição, Estética e Psicologia.

**Versão:** 1.0 — Abril 2026  
**Cobertura:** Desktop (LG/XL) · Tablet (MD) · Mobile (SM) · Dark Mode

---

## 📂 Documentos do Design System

> Este é o índice mestre. Cada seção tem seu próprio documento para facilitar a leitura.

### 🏗️ Fundamentos

| Documento | Seções | Conteúdo |
|-----------|--------|----------|
| [01 — Filosofia & Cores](./01-philosophy-colors.md) | 1, 2 | Pilares do design, voz visual, paleta completa, regra 60-30-10 |
| [02 — Tipografia](./02-typography.md) | 3 | Família Inter, escala tipográfica, regras de aplicação, escala por breakpoint |
| [03 — Espaçamento, Bordas & Sombras](./03-spacing-shadows.md) | 4, 5, 6 | Sistema 8pt, grid, breakpoints, strategy mobile-first, raios, elevação |

### 🧩 Componentes & Assets

| Documento | Seções | Conteúdo |
|-----------|--------|----------|
| [04 — Componentes de UI](./04-components.md) | 7 | Botões, cards, badges, navbar, stats, hero, CTA final |
| [05 — Iconografia & Mídias](./05-iconography-media.md) | 8, 9 | Estilo Lucide, mapa de ícones, diretrizes de imagem, containers |

### ⚙️ Comportamento & Qualidade

| Documento | Seções | Conteúdo |
|-----------|--------|----------|
| [06 — Motion & Estados](./06-motion-states.md) | 10, 11 | Tokens de duração, easing, animações, skeleton loading |
| [07 — Acessibilidade](./07-accessibility.md) | 12 | WCAG 2.1 AA, contraste light e dark, regras gerais |
| [08 — Layouts por Seção](./08-layouts.md) | 13 | Wireframes textuais: navbar, hero, serviços, AFINE-SE, footer |

### 🔧 Implementação

| Documento | Seções | Conteúdo |
|-----------|--------|----------|
| [09 — Tokens & Checklist](./09-tokens-checklist.md) | 14, 15, 16 | `:root` CSS completo, tokens semânticos, anti-padrões, checklist |
| [10 — Dark Mode](./10-dark-mode.md) | 17 | Paleta escura, override `[data-theme='dark']`, componentes, toggle JS |
| [11 — Responsivo](./11-responsive.md) | 18, 19 | Tablet MD (768–1023px), Mobile SM (< 768px), hamburger, layouts |

---

## 1. Filosofia de Design

O mevns é uma plataforma de saúde holística que precisa transmitir **confiança, acolhimento e vitalidade** — sem jamais parecer clínico ou frio. Cada decisão visual deve evocar a ideia de crescimento natural, bem-estar e cuidado humano genuíno.

### Pilares

| Pilar | Tradução Visual |
|-------|-----------------|
| **Confiança** | Paleta terrosa e vegetal, tipografia limpa, espaçamentos generosos |
| **Acolhimento** | Cantos suavizados, ícones orgânicos, hierarquia amigável |
| **Vitalidade** | Acentos em verde-sálvia, CTAs destacados, imagens com natureza e luz |
| **Clareza** | Layouts com respiração, 1 CTA dominante por seção, sem poluição visual |

### Voz Visual

> "Natural, mas sofisticado. Acessível, mas premium."

O design foge do estereótipo "saúde genérica" (azul hospital + branco estéril) e abraça uma identidade **botânica e contemporânea**, inspirada em spas de alto padrão e wellness lifestyle.

---

## 2. Paleta de Cores

### Cores Base (Design Tokens)

```
--color-primary:     #7CB77F   /* Sage Green — identidade principal */
--color-secondary:   #A8D5BA   /* Mint — suporte, backgrounds de cards */
--color-neutral:     #FAFAF7   /* Warm White — background global */
--color-forest:      #2D5A3D   /* Forest — headings, textos escuros, CTAs */
```

### Paleta Expandida (Derivações)

```
/* Variantes de Sage Green */
--color-primary-50:   #F0F7F0   /* Background leve de seções */
--color-primary-100:  #D6ECD8   /* Hover de itens secundários */
--color-primary-200:  #B8DCBb   /* Estados ativos */
--color-primary-400:  #7CB77F   /* Base (CTA secundário, icons) */
--color-primary-600:  #5A9D5D   /* Hover do CTA primário */
--color-primary-800:  #3D7040   /* Pressed / Active state */

/* Variantes de Forest */
--color-forest-50:   #E8F0EA   /* Background de badge/tag */
--color-forest-700:  #2D5A3D   /* Base (headings, texto escuro) */
--color-forest-900:  #1A3825   /* Texto mais escuro, footer text */

/* Neutros */
--color-neutral-50:   #FAFAF7   /* Background global */
--color-neutral-100:  #F2F2EE   /* Background alternado de seção */
--color-neutral-200:  #E8E8E3   /* Bordas sutis, dividers */
--color-neutral-400:  #9C9C94   /* Texto placeholder, legendas */
--color-neutral-700:  #4A4A44   /* Corpo de texto */
--color-neutral-900:  #1E1E1A   /* Texto de alta legibilidade */

/* Semânticas */
--color-error:       #D94F4F   /* Alertas, validações */
--color-success:     #5A9D5D   /* Confirmações */
--color-warning:     #E8A838   /* Avisos, expiração de receitas */
--color-info:        #4A8BB5   /* Informações gerais */
```

### Regra 60-30-10

```
60% → Warm White (#FAFAF7) — fundos, espaços, áreas de respiro  
30% → Mint/Sage Light — backgrounds de cards, seções alternadas  
10% → Forest + Sage Green — CTAs, highlights, textos de heading  
```

### Uso por Contexto

| Elemento | Cor | Motivo |
|----------|-----|--------|
| Background global | `#FAFAF7` | Quente, não brutal, reduz fadiga visual |
| Seções alternadas | `#F0F7F0` | Leve separação sem linha dura |
| Headings H1/H2 | `#2D5A3D` | Forest — autoridade e presença |
| Corpo de texto | `#4A4A44` | Neutral-700 — legível, não cansativo |
| CTA Primário (bg) | `#2D5A3D` | Forest — contraste WCAG AA ✅ |
| CTA Primário (text) | `#FAFAF7` | Warm White — contraste WCAG AA ✅ |
| CTA Secundário (border) | `#2D5A3D` | Outline com Forest |
| Badge/Tag | Forest-50 bg + Forest-700 text | Discreta e legível |
| Icon container | Mint bg + Sage Green icon | Suave e coerente com paleta |
| Ícones de suporte | `#7CB77F` | Sage Green — reconhecível na marca |
| Links | `#5A9D5D` | Variante escura do primário |
| Erro | `#D94F4F` | Vermelho — universal, claro |
| Aviso | `#E8A838` | Âmbar — atenção sem alarme |

---

## 3. Tipografia

### Família Principal: Inter

```
font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
```

> Inter foi escolhida por sua excelente legibilidade em múltiplos tamanhos, amplo suporte de peso (100–900), e aparência contemporânea sem frieza excessiva.

**Google Fonts import:**
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
```

### Escala Tipográfica (Ratio 1.25 — "Major Third")

| Token | Tamanho | Peso | Line-height | Uso |
|-------|---------|------|-------------|-----|
| `--text-xs` | 12px | 400 | 1.5 | Captions, labels, timestamps |
| `--text-sm` | 14px | 400–500 | 1.5 | Texto de suporte, badges |
| `--text-base` | 16px | 400 | 1.6 | Corpo de texto — padrão web |
| `--text-lg` | 18px | 400–500 | 1.5 | Introduções, lead paragraphs |
| `--text-xl` | 20px | 600 | 1.4 | H4, subtítulos de card |
| `--text-2xl` | 24px | 700 | 1.3 | H3 |
| `--text-3xl` | 30px | 700 | 1.25 | H2 |
| `--text-4xl` | 38px | 800 | 1.15 | H1 desktop |
| `--text-hero` | 52–64px | 800 | 1.05 | Hero display text |

### Regras de Aplicação

- **Headings (H1–H3):** `font-weight: 700–800`, cor `--color-forest`
- **Subtítulos/H4:** `font-weight: 600`, cor `--color-neutral-700`
- **Corpo:** `font-weight: 400`, tamanho `16px`, cor `--color-neutral-700`
- **Labels e badges:** `font-weight: 500–600`, uppercase + letter-spacing: 0.08em
- **CTAs:** `font-weight: 600`, tamanho `15–16px`
- **Largura de leitura:** Máximo de 65–70 caracteres para parágrafos longas

### Exemplos de Uso (Prototipados)

```
"Cuide do seu corpo e mente de onde você estiver"
→ H1 Hero: 52–64px / weight 800 / Forest (#2D5A3D) / accent word: Sage Green

"Tudo que você precisa em um só lugar"
→ H2 Section: 30–38px / weight 700 / Forest (#2D5A3D)

"Nutrição, estética e psicologia integradas para cuidar de você por completo."
→ Lead text: 17–18px / weight 400 / Neutral-700 / max-width 60ch
```

---

## 4. Espaçamento e Grid

### Sistema de 8 pontos

```
--space-1:   4px   /* micro — separações internas mínimas */
--space-2:   8px   /* xs */
--space-3:   12px  /* sm */
--space-4:   16px  /* base */
--space-5:   20px  /* md */
--space-6:   24px  /* lg */
--space-8:   32px  /* xl */
--space-10:  40px  /* 2xl */
--space-12:  48px  /* 3xl */
--space-16:  64px  /* section padding vertical */
--space-20:  80px  /* hero padding */
--space-24:  96px  /* large section gaps */
```

### Grid Layout

```
Container max-width:  1200px
Padding lateral:      clamp(16px, 5vw, 80px)
Column grid:          12 colunas
Gutter:               24px
```

### Breakpoints

```css
--bp-sm:   480px   /* Mobile — até 480px */
--bp-md:   768px   /* Tablet — 481px a 1023px */
--bp-lg:   1024px  /* Laptop — 1024px a 1279px */
--bp-xl:   1280px  /* Desktop — 1280px+ */
--bp-2xl:  1536px  /* Wide — 1536px+ */
```

### Estratégia Responsiva (Mobile-First)

> Escrevemos os estilos base para **SM (mobile)** e adicionamos complexidade progressivamente com `min-width`.

```css
/* Exemplo de escrita mobile-first */
.services-grid {
  display: grid;
  grid-template-columns: 1fr;           /* SM: 1 coluna */
}

@media (min-width: 768px) {              /* MD: Tablet */
  .services-grid { grid-template-columns: 1fr 1fr; }
}

@media (min-width: 1024px) {             /* LG: Desktop */
  .services-grid { grid-template-columns: repeat(3, 1fr); }
}
```

### Mapa de Layout por Breakpoint

| Componente | SM (< 480px) | MD (768px) | LG (1024px+) |
|------------|-------------|-----------|-------------|
| Grid de serviços | 1 coluna | 2 colunas | 3 colunas |
| Hero layout | Stack (coluna) | Stack + imagem menor | 2 colunas 55/45 |
| AFINE-SE | Stack (imagem em cima) | Stack | 2 colunas 50/50 |
| Stats | 1 por linha | 3 em linha | 3 em linha |
| Navbar | Hamburger menu | Hamburger menu | Full nav links |
| Footer | Stack em coluna | 2 colunas | 3 colunas |

---

## 5. Bordas e Raios

```
--radius-sm:   6px    /* Inputs, tags */
--radius-md:   10px   /* Cards pequeños */
--radius-lg:   16px   /* Cards padrão */
--radius-xl:   24px   /* Seções destacadas, imagens */
--radius-full: 9999px /* Badges, avatars, botões pill */
```

### Regras de Arredondamento

| Elemento | Raio |
|----------|------|
| Botão primário (pill) | `--radius-full` |
| Botão secundário (outline) | `--radius-full` |
| Cards de serviço | `--radius-lg` (16px) |
| Input fields | `--radius-sm` (6px) |
| Icon containers | `--radius-lg` (16px) |
| Imagens hero | `--radius-xl` (24px) |
| Badges/tags | `--radius-full` |
| Avatar | `--radius-full` |

---

## 6. Sombras e Elevação

```css
--shadow-xs:  0 1px 2px rgba(45, 90, 61, 0.05);
--shadow-sm:  0 2px 8px rgba(45, 90, 61, 0.08);
--shadow-md:  0 4px 16px rgba(45, 90, 61, 0.10);
--shadow-lg:  0 8px 32px rgba(45, 90, 61, 0.12);
--shadow-xl:  0 16px 48px rgba(45, 90, 61, 0.15);
```

> As sombras usam o Forest como cor base (não preto puro), criando sombras com tonalidade verde-escura — mais orgânicas e coerentes com a paleta.

### Hierarquia de Elevação

| Nível | Sombra | Uso |
|-------|--------|-----|
| 0 | Nenhuma | BG, seções planas |
| 1 | `--shadow-xs` | Inputs, dividers |
| 2 | `--shadow-sm` | Cards em repouso |
| 3 | `--shadow-md` | Cards em hover |
| 4 | `--shadow-lg` | Modais, dropdowns |
| 5 | `--shadow-xl` | Overlays, tooltips |

---

## 7. Componentes de UI

### 7.1 Botões

```css
/* CTA Primário */
.btn-primary {
  background: #2D5A3D;
  color: #FAFAF7;
  border-radius: 9999px;
  padding: 12px 28px;
  font-weight: 600;
  font-size: 15px;
  transition: background 0.2s ease, transform 0.15s ease;
}
.btn-primary:hover {
  background: #5A9D5D;
  transform: translateY(-1px);
}

/* CTA Secundário (outline) */
.btn-secondary {
  border: 1.5px solid #2D5A3D;
  color: #2D5A3D;
  border-radius: 9999px;
  padding: 11px 26px;
  font-weight: 600;
  background: transparent;
  transition: background 0.2s ease, color 0.2s ease;
}
.btn-secondary:hover {
  background: #2D5A3D;
  color: #FAFAF7;
}

/* CTA com ícone de seta */
.btn-primary .icon-arrow {
  margin-left: 8px;
  transition: transform 0.2s ease;
}
.btn-primary:hover .icon-arrow {
  transform: translateX(4px);
}
```

**Variantes:**
- `btn-primary` — Forest background, Warm White text (CTA principal de cada seção)
- `btn-secondary` — Forest outline (ação alternativa)
- `btn-ghost` — Sem borda, texto Forest (ações discretas)
- `btn-sage` — Sage Green background (CTAs de menor urgência)

### 7.2 Cards de Serviço

Baseado nos protótipos (seção "Serviços"):
- Background: `#FFFFFF` com `--shadow-sm`
- Borda: nenhuma (sombra cria separação)
- Radius: `--radius-lg` (16px)
- Padding interno: `32px 28px`
- Icon container: `48px × 48px`, background `#D6ECD8`, radius `--radius-lg`, ícone `#7CB77F`
- Título: `--text-xl` / `700` / Forest
- Descrição: `--text-sm` / `400` / Neutral-700
- Hover: `--shadow-md` + `translateY(-4px)` suave

### 7.3 Badge / Tag

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 12px;
  background: #E8F0EA;   /* forest-50 */
  color: #2D5A3D;         /* forest */
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  border-radius: 9999px;
}
```

Uso: "SERVIÇOS", "SOBRE", "Programa Premium" — identificadores de seção acima dos headings H2.

### 7.4 Navbar

- Background: `#FAFAF7` com leve `border-bottom: 1px solid #E8E8E3`
- Padding: `0 clamp(16px, 5vw, 80px)`, altura `64–72px`
- Logo: Ícone quadrado rounded `8px`, Forest bg + Warm White "m"
- Links: `--text-sm` / `500` / Neutral-700 → hover: Forest
- CTA "Entrar": ghost text
- CTA "Começar agora": `btn-primary` compacto (padding `10px 20px`)
- Sticky + backdrop blur leve em scroll

### 7.5 Métricas / Stats

```css
.stat-item {
  text-align: center;
}
.stat-icon-bg {
  width: 56px; height: 56px;
  background: #D6ECD8;
  border-radius: 16px;
  display: flex; align-items: center; justify-content: center;
  margin: 0 auto 12px;
}
.stat-number {
  font-size: 28px;
  font-weight: 700;
  color: #2D5A3D;
  line-height: 1;
}
.stat-label {
  font-size: 13px;
  color: #9C9C94;
  margin-top: 4px;
}
```

### 7.6 Seção Hero

Baseado no protótipo:
- Layout: 2 colunas (texto esquerda 55%, imagem direita 45%)
- Background: `#FAFAF7` 
- Label acima do H1: pill badge com ícone de folha + texto
- H1: `52–64px` / `800` / Forest, com palavra-chave em Sage Green
- Subtexto: `17px` / `400` / Neutral-700 / max `55ch`
- CTAs: primário + secundário lado a lado
- Social proof: avatars circulares + "+500 pacientes já transformaram suas vidas"
- Imagem: colagem com `border-radius: 24px`, leve sombra
- Card flutuante: glassmorphism leve — `backdrop-filter: blur(8px)`, bg semi-transparente

### 7.7 Seção CTA Final

Baseado no protótipo (seção verde):
- Background: gradient `linear-gradient(135deg, #3D7040, #2D5A3D)`
- Heading: Warm White / `700`
- Subtexto: Mint `opacity 0.85`
- 2 botões: primário (Warm White bg + Forest text) e secundário (outline Warm White)

---

## 8. Iconografia

### Estilo

- **Tipo:** Line icons (stroke) com cantos arredondados — estilo Lucide / Feather
- **Peso do traço:** `1.5px–2px`
- **Tamanho:** `20–24px` em interfaces, `28–32px` em cards de serviço
- **Cor:** `#7CB77F` (Sage Green) sobre containers `#D6ECD8` (Mint claro)

### Ícones por Funcionalidade

| Seção / Função | Ícone sugerido (Lucide) |
|----------------|------------------------|
| Agendamento inteligente | `calendar-check` |
| Teleconsultas | `video` |
| Suplementação | `pill` / `link` |
| Dashboard de evolução | `trending-up` / `bar-chart-2` |
| Alertas e lembretes | `bell` |
| Loja integrada | `shopping-bag` |
| Pacientes atendidos | `users` |
| Anos de experiência | `award` |
| Especialidades | `heart` |
| Acompanhamento nutricional | `leaf` |
| Psicologia | `brain` |
| Estética | `sparkles` |

---

## 9. Imagens e Mídias

### Diretrizes de Imagem

- **Estilo:** Fotografia natural, natural lighting, tons verdes e terrosos, sujeitos em ambientes de bem-estar
- **Subjects:** Mulheres em postura de saúde (yoga, alimentação saudável, consulta), natureza (folhas, plantas), clínica aconchegante
- **Evitar:** Stock photos genéricos de exames, fundo branco hospitalar, poses excessivamente posadas
- **Tratamento:** Leve warm tone overlay para coesão com a paleta

### Containers de Imagem

```css
.img-container {
  border-radius: 24px;
  overflow: hidden;
  box-shadow: var(--shadow-lg);
}

/* Colagem Hero (multi-imagem) */
.img-collage {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  border-radius: 24px;
  overflow: hidden;
}
```

### Before/After 

Seção AFINE-SE usa contraste silhueta preta sobre fundo claro — mantém foco no resultado sem expor pacientes.

---

## 10. Motion e Animações

### Princípios

- **Propósito:** Toda animação deve ter função (feedback, orientação, prazer)
- **Sutileza:** Saúde = serenidade. Evitar animações agressivas ou excessivamente rápidas
- **Performance:** Apenas `transform` e `opacity`. Nunca `width`, `height`, `top`, `left`

### Tokens de Duração

```css
--duration-fast:    150ms   /* Micro-interações (hover states) */
--duration-base:    250ms   /* Transições padrão */
--duration-slow:    400ms   /* Entradas de elemento */
--duration-reveal:  600ms   /* Reveal de seção no scroll */
```

### Easing

```css
--ease-out:       cubic-bezier(0.0, 0.0, 0.2, 1)   /* Entradas — desacelera ao chegar */
--ease-in:        cubic-bezier(0.4, 0.0, 1.0, 1)   /* Saídas — acelera ao sair */
--ease-in-out:    cubic-bezier(0.4, 0.0, 0.2, 1)   /* Ênfase — suave e deliberada */
--ease-spring:    cubic-bezier(0.34, 1.56, 0.64, 1) /* Micro spring — botões, cards */
```

### Padrões de Animação

```css
/* Hover em cards */
.card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-md);
  transition: transform 250ms var(--ease-out), 
              box-shadow 250ms var(--ease-out);
}

/* Reveal de seção (Intersection Observer) */
.section-reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 600ms var(--ease-out), 
              transform 600ms var(--ease-out);
}
.section-reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Botão CTA micro-spring */
.btn-primary:active {
  transform: scale(0.97);
  transition: transform 150ms var(--ease-in);
}
```

### Acessibilidade Motion

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 11. Estados de UI

### Estados Interativos

| Estado | Modificação visual |
|--------|--------------------|
| `default` | Estilo base |
| `hover` | Elevação + cor levemente mais escura |
| `focus` | Outline `2px solid #7CB77F` + offset `3px` |
| `active/pressed` | `scale(0.97)` ou escurecimento |
| `disabled` | `opacity: 0.4`, `cursor: not-allowed` |
| `loading` | Skeleton com shimmer ou spinner Sage Green |
| `error` | Borda `--color-error`, ícone de erro, mensagem |
| `success` | Ícone de check, mensagem, borda `--color-success` |

### Skeleton Loading

```css
.skeleton {
  background: linear-gradient(
    90deg,
    #E8E8E3 25%,
    #F2F2EE 50%,
    #E8E8E3 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
  border-radius: var(--radius-sm);
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

---

## 12. Acessibilidade

### Requisitos Mínimos (WCAG 2.1 AA)

| Par de Cores | Ratio | Status |
|--------------|-------|--------|
| Forest (#2D5A3D) sobre Warm White (#FAFAF7) | ~8.9:1 | ✅ AAA |
| Neutral-700 (#4A4A44) sobre Warm White | ~8.1:1 | ✅ AAA |
| Warm White (#FAFAF7) sobre Forest (#2D5A3D) | ~8.9:1 | ✅ AAA (CTA) |
| Sage Green (#7CB77F) sobre Warm White | ~3.5:1 | ✅ AA (Large text) |
| Neutral-400 (#9C9C94) sobre Warm White | ~2.8:1 | ⚠️ Apenas decorativo |

### Regras de Acessibilidade

- **Focus visible:** nunca remover `outline` — personalizar com `--color-primary`
- **Alt text:** obrigatório em todas as imagens
- **Contraste:** textos de corpo sempre ≥ 4.5:1
- **Touch targets:** mínimo `44px × 44px` para mobile
- **Formulários:** todos os inputs com `<label>` associado
- **Semântica:** usar `<nav>`, `<main>`, `<section>`, `<article>` corretamente

---

## 13. Padrões de Layout por Seção

### 13.1 Navbar
```
[Logo] [Nav links] [Entrar] [Começar agora →]
Height: 64–72px | Sticky | blur on scroll
```

### 13.2 Hero
```
[Badge/label]
[H1 display — palavra em destaque]
[Lead text — 2 linhas]
[CTA primário] [CTA secundário]
[Social proof avatars]          [Imagem collage grande + card flutuante]
```

### 13.3 Serviços (Grid 3 colunas)
```
[Badge SERVIÇOS]
[H2]
[Lead text]
[Card] [Card] [Card]
[Card] [Card] [Card]
```

### 13.4 Programa AFINE-SE
```
[Imagem Before/After + badge de resultado]    [Badge "Programa Premium"]
                                              [H2 AFINE-SE]
                                              [Descrição]
                                              [Checklist 2 colunas]
                                              [CTA com seta]
```

### 13.5 Sobre (Dra. Milena)
```
[Badge SOBRE]
[H2 Nome completo]
[Descrição biográfica — centrada]
[Stat] [Stat] [Stat]
```

### 13.6 CTA Final (Seção verde)
```
Background gradient Forest
[H2 — Warm White]
[Subtexto — Mint]
[CTA branco primário] [CTA outline branco]
```

### 13.7 Footer
```
[Logo] [Links úteis (Termos, Privacidade, Contato)]    [Copyright]
Background: Neutral-100 | Padding: 24px 0
```

---

## 14. Design Tokens — Variáveis CSS Globais

> Arquivo sugerido: `styles/tokens.css` ou `:root` em `globals.css`

### Estratégia de Tokens Semânticos

Usamos dois níveis:
1. **Tokens primitivos** — valores brutos da paleta (ex: `--color-forest: #2D5A3D`)
2. **Tokens semânticos** — aliases com significado de uso (ex: `--bg-page`, `--text-body`)

Os tokens semânticos são os que **mudam no dark mode** — os primitivos nunca mudam.

```css
/* ================================================
   LIGHT MODE (padrão — :root)
   ================================================ */
:root {
  /* ── Cores Primitivas ── */
  --color-primary:       #7CB77F;
  --color-primary-50:    #F0F7F0;
  --color-primary-100:   #D6ECD8;
  --color-primary-200:   #B8DCBB;
  --color-primary-400:   #7CB77F;
  --color-primary-600:   #5A9D5D;
  --color-primary-800:   #3D7040;
  --color-secondary:     #A8D5BA;
  --color-neutral-50:    #FAFAF7;
  --color-neutral-100:   #F2F2EE;
  --color-neutral-200:   #E8E8E3;
  --color-neutral-400:   #9C9C94;
  --color-neutral-600:   #6B6B65;
  --color-neutral-700:   #4A4A44;
  --color-neutral-900:   #1E1E1A;
  --color-forest-50:     #E8F0EA;
  --color-forest-300:    #6BAF7A;
  --color-forest-700:    #2D5A3D;
  --color-forest-800:    #234830;
  --color-forest-900:    #1A3825;
  --color-error:         #D94F4F;
  --color-success:       #5A9D5D;
  --color-warning:       #E8A838;
  --color-info:          #4A8BB5;

  /* ── Tokens Semânticos (LIGHT) ── */
  --bg-page:             var(--color-neutral-50);    /* Background global */
  --bg-surface:          #FFFFFF;                    /* Cards, modais */
  --bg-surface-alt:      var(--color-primary-50);    /* Seções alternadas */
  --bg-surface-subtle:   var(--color-neutral-100);   /* Inputs, footer */
  --bg-icon:             var(--color-primary-100);   /* Container de ícones */
  --bg-badge:            var(--color-forest-50);     /* Tags e badges */

  --text-heading:        var(--color-forest-700);    /* H1, H2, H3 */
  --text-body:           var(--color-neutral-700);   /* Corpo de texto */
  --text-muted:          var(--color-neutral-400);   /* Placeholders, legendas */
  --text-inverted:       var(--color-neutral-50);    /* Texto sobre Forest */
  --text-accent:         var(--color-primary-400);   /* Palavra destacada no hero */
  --text-badge:          var(--color-forest-700);    /* Texto de badge */
  --text-link:           var(--color-primary-600);   /* Links */

  --border-default:      var(--color-neutral-200);   /* Bordas sutis */
  --border-focus:        var(--color-primary-400);   /* Focus ring */
  --border-strong:       var(--color-forest-700);    /* Borda de destaque */

  --btn-primary-bg:      var(--color-forest-700);    /* CTA bg */
  --btn-primary-text:    var(--color-neutral-50);    /* CTA text */
  --btn-primary-hover:   var(--color-primary-600);   /* CTA hover */
  --btn-secondary-border: var(--color-forest-700);   /* Outline btn borda */
  --btn-secondary-text:  var(--color-forest-700);    /* Outline btn texto */

  --shadow-card:         0 2px 8px rgba(45, 90, 61, 0.08);
  --shadow-card-hover:   0 4px 16px rgba(45, 90, 61, 0.12);
  --shadow-modal:        0 8px 32px rgba(45, 90, 61, 0.14);

  --navbar-bg:           rgba(250, 250, 247, 0.92);  /* Navbar com blur */
  --navbar-blur:         8px;

  /* ── Tipografia ── */
  --font-sans:     'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --text-xs:       0.75rem;
  --text-sm:       0.875rem;
  --text-base:     1rem;
  --text-lg:       1.125rem;
  --text-xl:       1.25rem;
  --text-2xl:      1.5rem;
  --text-3xl:      1.875rem;
  --text-4xl:      2.375rem;
  --text-hero:     clamp(2rem, 5vw, 4rem);

  /* ── Espaçamento ── */
  --space-1:  0.25rem;
  --space-2:  0.5rem;
  --space-3:  0.75rem;
  --space-4:  1rem;
  --space-5:  1.25rem;
  --space-6:  1.5rem;
  --space-8:  2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --space-20: 5rem;
  --space-24: 6rem;

  /* ── Bordas ── */
  --radius-sm:   6px;
  --radius-md:   10px;
  --radius-lg:   16px;
  --radius-xl:   24px;
  --radius-full: 9999px;

  /* ── Motion ── */
  --duration-fast:   150ms;
  --duration-base:   250ms;
  --duration-slow:   400ms;
  --duration-reveal: 600ms;
  --ease-out:    cubic-bezier(0.0, 0.0, 0.2, 1);
  --ease-in:     cubic-bezier(0.4, 0.0, 1.0, 1);
  --ease-in-out: cubic-bezier(0.4, 0.0, 0.2, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

> Os tokens semânticos do Dark Mode estão na seção 17.

---

## 15. Design Anti-Padrões (O que evitar)

| ❌ Evitar | ✅ Preferir |
|-----------|------------|
| Fundo branco puro `#FFFFFF` | Warm White `#FAFAF7` |
| Azul hospitalar / ciano | Sage Green + Forest |
| Sombras em preto puro | Sombras com tonalidade Forest |
| Cards com bordas coloridas visíveis | Cards com sombra sutil |
| Muitos tamanhos de fonte distintos | Escala tipográfica consistente |
| CTAs em múltiplas cores | Hierarquia clara: Forest = primário |
| Ícones coloridos variados | Ícones Sage Green sobre Mint bg |
| Animações durante todo o scroll | Reveal suave apenas na entrada |
| Textos longos sem respiração | Max-width + line-height adequados |
| Layout 100% full-width sem container | Container com max-width e padding |

---

## 16. Checklist de Implementação

Antes de marcar uma tela como concluída:

### ✅ Base
- [ ] Usa tokens semânticos CSS (`--bg-page`, `--text-body`, etc.) — não hex hardcoded
- [ ] Hierarquia tipográfica coerente (1 H1 por página)
- [ ] Paleta restrita às cores definidas neste documento
- [ ] Fonte Inter carregada via Google Fonts com `display=swap`

### ✅ Acessibilidade
- [ ] Contraste de texto ≥ 4.5:1 (WCAG AA) — verificado no light E dark mode
- [ ] Todos os botões têm `focus-visible` estilizado
- [ ] Imagens têm `alt` text descritivo
- [ ] Semântica HTML correta (`<nav>`, `<main>`, `<section>`, `<h1>`...)

### ✅ Responsivo
- [ ] Layout testado em **375px** (iPhone SE / mobile SM)
- [ ] Layout testado em **768px** (tablet MD)
- [ ] Layout testado em **1280px** (desktop LG/XL)
- [ ] Touch targets ≥ 44px × 44px em mobile
- [ ] Navbar mobile com menu hamburguer funcional
- [ ] Grids colapsam corretamente nos breakpoints definidos
- [ ] Fontes usam `clamp()` ou redução via media query
- [ ] Imagens hero e colagens se adaptam (aspect-ratio preservado)

### ✅ Dark Mode
- [ ] Todos os tokens semânticos sobrescritos em `[data-theme='dark']`
- [ ] Sem usar `#fff` ou `#000` hardcoded — sempre tokens
- [ ] Contraste verificado **também** no dark mode
- [ ] Sombras ajustadas (mais opacas no escuro)
- [ ] Skeleton shimmer com cores dark
- [ ] Imagens com `opacity: 0.9` no dark mode
- [ ] Toggle de tema funcionando e salvo em `localStorage`

### ✅ Motion
- [ ] Animações respeitam `prefers-reduced-motion`

---

## 17. 🌙 Dark Mode

### Filosofia do Dark Mode mevns

O dark mode **não é simplesmente inverter as cores**. Para um app de saúde, o dark mode deve transmitir:
- **Serenidade noturna** — tons escuros orgânicos, não cinza técnico
- **Conforto visual** — baixo brilho, alto contraste nos textos principais
- **Coerência com a marca** — o verde ainda deve estar presente, reinventado

> A estratégia é: fundos escuros com **tonalidade levemente esverdeada** (não cinza puro), mantendo o Sage Green como acento vital.

### Paleta Dark Mode

```
Base escura:   #12201A   /* Verde-floresta profundo — fundo global */
Superfície:    #1C2E22   /* Cards, modais */
Superfície alt: #243B2C  /* Seções alternadas */
Superfície+:   #2D4A37   /* Hover de cards, itens ativos */
Borda:         #3A5C45   /* Bordas e dividers */
Borda forte:   #4D7A5C   /* Destaque de borda */

Sage (accent): #7CB77F   /* Mantido — reconhecimento da marca */
Sage claro:    #96C999   /* Texto de acento, links */
Mint escuro:   #3D6B52   /* Icon containers no dark */

Texto heading: #E8F2EA   /* Off-white esverdeado — H1, H2 */
Texto body:    #B8CCBE   /* Verde-cinza suave — corpo */
Texto muted:   #6B8A74   /* Labels, placeholders */
Texto inverted: #12201A  /* Texto sobre Sage Green */
```

### Tokens Semânticos — Override Dark

```css
/* ================================================
   DARK MODE — via atributo HTML
   Implementação: <html data-theme="dark">
   ================================================ */
[data-theme='dark'] {
  /* Backgrounds */
  --bg-page:           #12201A;
  --bg-surface:        #1C2E22;
  --bg-surface-alt:    #243B2C;
  --bg-surface-subtle: #1A2820;
  --bg-icon:           #2D4A37;
  --bg-badge:          #1C2E22;

  /* Textos */
  --text-heading:      #E8F2EA;
  --text-body:         #B8CCBE;
  --text-muted:        #6B8A74;
  --text-inverted:     #12201A;
  --text-accent:       #96C999;
  --text-badge:        #96C999;
  --text-link:         #96C999;

  /* Bordas */
  --border-default:    #3A5C45;
  --border-focus:      #7CB77F;
  --border-strong:     #4D7A5C;

  /* Botões */
  --btn-primary-bg:    #7CB77F;
  --btn-primary-text:  #12201A;
  --btn-primary-hover: #96C999;
  --btn-secondary-border: #7CB77F;
  --btn-secondary-text:   #7CB77F;

  /* Sombras (mais visíveis no escuro) */
  --shadow-card:       0 2px 8px rgba(0, 0, 0, 0.30);
  --shadow-card-hover: 0 4px 20px rgba(0, 0, 0, 0.40);
  --shadow-modal:      0 8px 40px rgba(0, 0, 0, 0.50);

  /* Navbar */
  --navbar-bg:         rgba(18, 32, 26, 0.92);
  --navbar-blur:       8px;
}
```

### Componentes no Dark Mode

#### Navbar Dark
```css
[data-theme='dark'] .navbar {
  background: var(--navbar-bg);
  backdrop-filter: blur(var(--navbar-blur));
  border-bottom: 1px solid var(--border-default);
}
/* Logo: bg Sage Green, texto var(--bg-page) */
/* Links: var(--text-body) → hover: var(--text-heading) */
/* CTA "Começar agora": --btn-primary-bg (Sage) + --btn-primary-text (escuro) */
```

#### Cards Dark
```css
[data-theme='dark'] .card {
  background: var(--bg-surface);
  border: 1px solid var(--border-default);
  box-shadow: var(--shadow-card);
}
[data-theme='dark'] .card:hover {
  background: var(--bg-surface-alt);
  border-color: var(--border-strong);
  box-shadow: var(--shadow-card-hover);
}
/* Icon container: --bg-icon + cor icon: --color-primary-400 (Sage) */
```

#### Seção CTA Final Dark
```css
/* Muda de gradient Forest para gradient mais escuro */
[data-theme='dark'] .section-cta {
  background: linear-gradient(135deg, #1A3825, #0E1F15);
  border: 1px solid var(--border-default);
}
/* CTA primário: Sage bg + texto escuro */
/* CTA secundário: outline Sage */
```

#### Seções Alternadas Dark
```css
[data-theme='dark'] .section-alt {
  background: var(--bg-surface-alt); /* #243B2C */
}
```

#### Imagens Dark
```css
[data-theme='dark'] img {
  opacity: 0.90;          /* Suaviza imagens brilhantes */
  filter: brightness(0.92);
}
```

#### Skeleton Dark
```css
[data-theme='dark'] .skeleton {
  background: linear-gradient(
    90deg,
    #1C2E22 25%,
    #2D4A37 50%,
    #1C2E22 75%
  );
  background-size: 200% 100%;
  animation: shimmer 1.5s ease-in-out infinite;
}
```

### Toggle de Tema

```javascript
// Implementação recomendada (JS)
const toggleTheme = () => {
  const current = document.documentElement.getAttribute('data-theme');
  const next = current === 'dark' ? 'light' : 'dark';
  document.documentElement.setAttribute('data-theme', next);
  localStorage.setItem('mevns-theme', next);
};

// Na inicialização
const saved = localStorage.getItem('mevns-theme');
const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
const theme = saved ?? (prefersDark ? 'dark' : 'light');
document.documentElement.setAttribute('data-theme', theme);
```

### Contraste Dark Mode (WCAG)

| Par de Cores | Ratio | Status |
|--------------|-------|--------|
| `#E8F2EA` sobre `#12201A` | ~12.1:1 | ✅ AAA |
| `#B8CCBE` sobre `#12201A` | ~7.8:1 | ✅ AAA |
| `#7CB77F` sobre `#12201A` | ~5.2:1 | ✅ AA |
| `#96C999` sobre `#1C2E22` | ~6.1:1 | ✅ AA |
| `#6B8A74` sobre `#12201A` | ~3.1:1 | ⚠️ Apenas decorativo/muted |
| `#12201A` sobre `#7CB77F` (CTA) | ~5.2:1 | ✅ AA |

---

## 18. 📱 Responsivo — Tablet (MD: 768px – 1023px)

### Filosofia Tablet

No tablet, o layout **mantém a sensação de espaço mas comprime o grid**. Não é uma versão degradada — é um layout próprio que prioriza legibilidade e aproveitamento de tela.

### Grid Tablet

```css
@media (min-width: 768px) and (max-width: 1023px) {
  .container {
    max-width: 100%;
    padding: 0 32px;         /* Mais respiro que mobile, menos que desktop */
  }

  /* Espaçamentos de seção reduzidos */
  .section { padding: 56px 0; }
  .section-hero { padding: 48px 0; }
}
```

### Navbar — Tablet

No tablet, a navbar usa **hamburger menu** (igual ao mobile):

```css
@media (max-width: 1023px) {
  .nav-links { display: none; }           /* Esconde links da navbar */
  .nav-links.open { display: flex; }      /* Exibe ao abrir o menu */
  .hamburger-btn { display: flex; }       /* Mostra botão hamburguer */

  /* Menu expandido — full width dropdown */
  .nav-menu-open {
    position: fixed;
    top: 64px;
    left: 0; right: 0;
    background: var(--bg-page);
    padding: 24px 32px;
    display: flex;
    flex-direction: column;
    gap: 16px;
    border-bottom: 1px solid var(--border-default);
    box-shadow: var(--shadow-md);
  }

  /* CTA "Começar agora" permanece visível */
  .navbar .btn-primary { display: flex; }
}
```

### Hero — Tablet

```
Layout: Stack vertical (coluna única centrada)

[Badge/label]                    ← centrado
[H1 — 36–44px]                  ← centrado, max-width: 580px
[Lead text]                      ← centrado, max-width: 52ch
[CTA primário] [CTA secundário]  ← row, centralizados
[Social proof]                   ← centralizado
[Imagem — 100% width, max 480px, centrada]
```

```css
@media (min-width: 768px) and (max-width: 1023px) {
  .hero { flex-direction: column; align-items: center; text-align: center; }
  .hero-content { max-width: 580px; }
  .hero-image { width: 100%; max-width: 480px; margin-top: 40px; }
  .hero h1 { font-size: clamp(2rem, 5vw, 2.75rem); }
  .hero-ctas { justify-content: center; }
  .social-proof { justify-content: center; }
}
```

### Serviços Grid — Tablet

```css
@media (min-width: 768px) and (max-width: 1023px) {
  .services-grid {
    grid-template-columns: 1fr 1fr;      /* 2 colunas */
    gap: 20px;
  }
  /* 6 cards → 3 linhas de 2 */
}
```

### AFINE-SE — Tablet

```
Layout: Stack vertical (imagem em cima, texto abaixo)

[Imagem Before/After]       ← 100% width, max 480px, centrada
[Badge "Programa Premium"]  ← centrado
[H2 AFINE-SE]
[Descrição]
[Checklist — 1 coluna]      ← simplifica para 1 col
[CTA]
```

```css
@media (min-width: 768px) and (max-width: 1023px) {
  .afine-se { flex-direction: column; align-items: center; }
  .afine-se-image { width: 100%; max-width: 480px; }
  .afine-se-checklist { grid-template-columns: 1fr 1fr; } /* 2 col. ainda cabe */
}
```

### Stats — Tablet

```css
@media (min-width: 768px) and (max-width: 1023px) {
  .stats-row {
    display: flex;
    gap: 32px;
    justify-content: center;   /* 3 stats em linha — ainda cabe no tablet */
  }
}
```

### Footer — Tablet

```
[Logo + tagline]         [Links: Termos · Privacidade · Contato]
[Copyright — full width, centralizado abaixo]
```

```css
@media (min-width: 768px) and (max-width: 1023px) {
  .footer-inner {
    display: grid;
    grid-template-columns: 1fr auto;
    gap: 24px;
    align-items: center;
  }
  .footer-copyright { grid-column: 1 / -1; text-align: center; }
}
```

### Tipografia — Tablet

| Token | Desktop | Tablet |
|-------|---------|--------|
| `--text-hero` | `clamp(2.5rem, 5vw, 4rem)` | `clamp(2rem, 4.5vw, 2.75rem)` |
| H2 section | `1.875rem (30px)` | `1.625rem (26px)` |
| H3 card | `1.25rem (20px)` | `1.125rem (18px)` |
| Body | `1rem (16px)` | `1rem (16px)` — mantém |

---

## 19. 📲 Responsivo — Mobile (SM: < 768px)

### Filosofia Mobile

No mobile, **cada pixel conta**. A prioridade é:
1. **Conteúdo primeiro** — texto e CTA acima da dobra
2. **Tap-friendly** — elementos tocáveis grandes o suficiente
3. **Velocidade percebida** — layout simples carrega e processa mais rápido
4. **Single-column** — raramente dois elementos side-by-side

### Grid Mobile

```css
/* Base (mobile-first — sem media query) */
.container {
  max-width: 100%;
  padding: 0 16px;           /* 16px de respiro lateral mínimo */
}

.section {
  padding: 48px 0;           /* Menos que desktop (80px), mas ainda generoso */
}

.section-hero {
  padding: 32px 0 40px;      /* Hero mais compacto no mobile */
}
```

### Navbar — Mobile

```
Layout:
[Logo]                     [☰ Hamburguer]

Menu aberto (full-screen overlay ou dropdown):
  Início
  Serviços
  AFINE-SE
  Sobre
  Contato
  ─────────────────
  [Entrar]  [Começar agora]
```

```css
/* Hamburger button */
.hamburger-btn {
  width: 44px; height: 44px;        /* Touch target mínimo */
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 5px;
  background: transparent;
  border: none;
  cursor: pointer;
  padding: 8px;
}
.hamburger-btn span {
  display: block;
  width: 22px; height: 2px;
  background: var(--text-heading);
  border-radius: 2px;
  transition: transform 250ms var(--ease-in-out),
              opacity 200ms ease;
}
/* Animação X ao abrir */
.hamburger-btn.open span:nth-child(1) { transform: rotate(45deg) translate(5px, 5px); }
.hamburger-btn.open span:nth-child(2) { opacity: 0; }
.hamburger-btn.open span:nth-child(3) { transform: rotate(-45deg) translate(5px, -5px); }

/* Menu mobile overlay */
.nav-mobile-menu {
  position: fixed;
  inset: 64px 0 0 0;              /* Abaixo da navbar */
  background: var(--bg-page);
  padding: 24px 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  overflow-y: auto;
  z-index: 100;
  transform: translateX(100%);     /* Desliza da direita */
  transition: transform 300ms var(--ease-out);
}
.nav-mobile-menu.open {
  transform: translateX(0);
}

.nav-mobile-link {
  padding: 14px 16px;
  font-size: 1.0625rem;
  font-weight: 500;
  color: var(--text-body);
  border-radius: var(--radius-md);
  min-height: 48px;              /* Touch-friendly */
  display: flex;
  align-items: center;
}
.nav-mobile-link:hover,
.nav-mobile-link:focus {
  background: var(--bg-surface-alt);
  color: var(--text-heading);
}

.nav-mobile-footer {
  margin-top: auto;
  padding-top: 16px;
  border-top: 1px solid var(--border-default);
  display: flex;
  flex-direction: column;
  gap: 12px;
}
```

### Hero — Mobile

```
Layout: Coluna única, centrado

[Badge/label — centrado]
[H1 — 28–36px, centrado, 2–3 linhas]
[Lead text — centrado, max-width: 38ch]
[CTA primário — full width]          ← 100% largura
[CTA secundário — full width]        ← 100% largura
[Social proof — row, centrado]
[Imagem — 100% width, aspect-ratio: 4/3]
```

```css
/* Hero mobile */
.hero {
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 24px;
}

.hero h1 {
  font-size: clamp(1.75rem, 7vw, 2.25rem);  /* 28–36px */
  font-weight: 800;
  color: var(--text-heading);
  max-width: 18ch;
}

.hero-lead {
  font-size: 1rem;
  max-width: 38ch;
  color: var(--text-body);
}

.hero-ctas {
  flex-direction: column;
  width: 100%;
  gap: 12px;
}

.btn-primary,
.btn-secondary {
  width: 100%;                        /* Full width no mobile */
  justify-content: center;
  padding: 14px 24px;                 /* Maior tap target */
  font-size: 1rem;
}

.hero-image {
  width: 100%;
  border-radius: var(--radius-lg);
  aspect-ratio: 4 / 3;
  object-fit: cover;
}

/* Card flutuante — desaparece ou se posiciona abaixo da imagem */
.hero-floating-card {
  position: static;                   /* Não flutua — vai abaixo da imagem */
  width: 100%;
  margin-top: 8px;
}
```

### Serviços Grid — Mobile

```css
/* SM: 1 coluna */
.services-grid {
  grid-template-columns: 1fr;
  gap: 16px;
}

.service-card {
  padding: 24px 20px;            /* Padding reduzido vs desktop (32px 28px) */
}

/* Ícone menor */
.service-card .icon-container {
  width: 44px; height: 44px;     /* vs 48px no desktop */
}
```

### AFINE-SE — Mobile

```
Layout: Stack, imagem em cima

[Imagem Before/After — 100% width]
[Badge resultado — centralizado]
[Badge "Programa Premium"]
[H2]
[Descrição]
[Checklist — 1 coluna]
[CTA — full width]
```

```css
.afine-se {
  flex-direction: column;
}
.afine-se-image {
  width: 100%;
  border-radius: var(--radius-lg);
}
.afine-se-checklist {
  grid-template-columns: 1fr;    /* 1 coluna vs 2 no desktop */
  gap: 8px;
}
.afine-se .btn-primary {
  width: 100%;                   /* Full width */
}
```

### Stats — Mobile

```
Layout: 1 por linha (coluna)

[Ícone + Número + Label]
[Ícone + Número + Label]
[Ícone + Número + Label]
```

```css
.stats-row {
  flex-direction: column;
  gap: 24px;
  align-items: center;
}

/* Ou manter 3 em linha compacto com fonte menor */
.stats-row-compact {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  gap: 8px;
}
.stats-row-compact .stat-number { font-size: 1.5rem; }
.stats-row-compact .stat-label  { font-size: 0.6875rem; }
```

### Seção CTA Final — Mobile

```css
.section-cta {
  padding: 48px 16px;
  text-align: center;
}
.section-cta h2 {
  font-size: clamp(1.5rem, 5vw, 1.875rem);
}
.section-cta .cta-buttons {
  flex-direction: column;
  gap: 12px;
}
.section-cta .btn-primary,
.section-cta .btn-secondary {
  width: 100%;
  justify-content: center;
}
```

### Footer — Mobile

```
Layout: Stack em coluna, centrado

[Logo]
[Links: Termos · Privacidade · Contato] ← em linha, centrado
[Copyright]
```

```css
.footer-inner {
  flex-direction: column;
  align-items: center;
  gap: 16px;
  text-align: center;
}
.footer-links {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center;
}
```

### Tipografia — Mobile

| Elemento | Desktop | Tablet | Mobile |
|----------|---------|--------|--------|
| H1 Hero | 52–64px | 36–44px | 28–36px |
| H2 Seção | 30px | 26px | 22–24px |
| H3 Card | 20px | 18px | 17px |
| Lead text | 17–18px | 17px | 16px |
| Corpo | 16px | 16px | 16px |
| Captions | 12px | 12px | 11px |

```css
/* Uso recomendado com clamp() — adaptação automática */
h1 { font-size: clamp(1.75rem, 7vw, 4rem); }
h2 { font-size: clamp(1.375rem, 4vw, 1.875rem); }
.lead { font-size: clamp(1rem, 2.5vw, 1.125rem); }
```

### Espaçamento — Mobile

| Token | Desktop | Mobile |
|-------|---------|--------|
| `--space-section` | `80px` | `48px` |
| `--space-card` | `32px 28px` | `24px 20px` |
| Container padding | `clamp(16px, 5vw, 80px)` | `16px fixo` |
| Gap de grid | `24px` | `16px` |

### Ordem Visual Mobile (Hero)

No desktop, o texto está à esquerda e a imagem à direita. No mobile, a ordem do DOM deve ser:

```html
<!-- Recomendado: texto antes da imagem no DOM -->
<section class="hero">
  <div class="hero-content">  <!-- Badge, H1, CTA -->
  <div class="hero-image">    <!-- Imagem vem depois -->
</section>
```

Isso garante que o conteúdo principal (headline + CTA) seja visto **primeiro** antes do scroll, tanto visualmente quanto para leitores de tela.

---

*Documento mantido pelo time de produto do mevns.*  
*Versão 2.0 — Abril 2026*
