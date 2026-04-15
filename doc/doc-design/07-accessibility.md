# ♿ mevns — Acessibilidade

> Parte do [Design System](./design-system.md)  
> Seção 12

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

### Contraste Dark Mode (WCAG)

> Ver tabela completa em [10 — Dark Mode](./10-dark-mode.md).

| Par de Cores | Ratio | Status |
|--------------|-------|--------|
| `#E8F2EA` sobre `#12201A` | ~12.1:1 | ✅ AAA |
| `#B8CCBE` sobre `#12201A` | ~7.8:1 | ✅ AAA |
| `#7CB77F` sobre `#12201A` | ~5.2:1 | ✅ AA |
| `#96C999` sobre `#1C2E22` | ~6.1:1 | ✅ AA |
| `#6B8A74` sobre `#12201A` | ~3.1:1 | ⚠️ Apenas decorativo/muted |
| `#12201A` sobre `#7CB77F` (CTA) | ~5.2:1 | ✅ AA |

---

*← [06 — Motion & Estados](./06-motion-states.md) · Próximo: [08 — Layouts por Seção →](./08-layouts.md)*
