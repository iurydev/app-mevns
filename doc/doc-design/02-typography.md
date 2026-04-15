# 🔤 mevns — Tipografia

> Parte do [Design System](./design-system.md)  
> Seção 3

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

### Escala por Breakpoint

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

---

*← [01 — Filosofia & Cores](./01-philosophy-colors.md) · Próximo: [03 — Espaçamento, Bordas & Sombras →](./03-spacing-shadows.md)*
