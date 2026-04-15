# 📐 mevns — Espaçamento, Bordas & Sombras

> Parte do [Design System](./design-system.md)  
> Seções 4, 5 e 6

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

*← [02 — Tipografia](./02-typography.md) · Próximo: [04 — Componentes de UI →](./04-components.md)*
