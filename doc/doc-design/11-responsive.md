# 📱 mevns — Design Responsivo (Tablet & Mobile)

> Parte do [Design System](./design-system.md)  
> Seções 18 e 19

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

*← [10 — Dark Mode](./10-dark-mode.md) · [↑ Design System (Índice)](./design-system.md)*
