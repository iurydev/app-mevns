# 🌿 mevns — Filosofia & Paleta de Cores

> Parte do [Design System](./design-system.md)  
> Seções 1 e 2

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

*← [Design System](./design-system.md) · Próximo: [02 — Tipografia →](./02-typography.md)*
