# ✨ mevns — Motion, Animações & Estados de UI

> Parte do [Design System](./design-system.md)  
> Seções 10 e 11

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
|--------|-------------------|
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

*← [05 — Iconografia & Mídias](./05-iconography-media.md) · Próximo: [07 — Acessibilidade →](./07-accessibility.md)*
