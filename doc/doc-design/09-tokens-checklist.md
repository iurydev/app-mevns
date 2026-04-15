# 🔧 mevns — Design Tokens, Anti-Padrões & Checklist

> Parte do [Design System](./design-system.md)  
> Seções 14, 15 e 16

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

> Os tokens semânticos do Dark Mode estão em [10 — Dark Mode](./10-dark-mode.md).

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

*← [08 — Layouts por Seção](./08-layouts.md) · Próximo: [10 — Dark Mode →](./10-dark-mode.md)*
