# 🌙 mevns — Dark Mode

> Parte do [Design System](./design-system.md)  
> Seção 17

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

*← [09 — Tokens & Checklist](./09-tokens-checklist.md) · Próximo: [11 — Responsivo →](./11-responsive.md)*
