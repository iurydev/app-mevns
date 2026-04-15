# 🧩 mevns — Componentes de UI

> Parte do [Design System](./design-system.md)  
> Seção 7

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

---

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

---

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

---

### 7.4 Navbar

- Background: `#FAFAF7` com leve `border-bottom: 1px solid #E8E8E3`
- Padding: `0 clamp(16px, 5vw, 80px)`, altura `64–72px`
- Logo: Ícone quadrado rounded `8px`, Forest bg + Warm White "m"
- Links: `--text-sm` / `500` / Neutral-700 → hover: Forest
- CTA "Entrar": ghost text
- CTA "Começar agora": `btn-primary` compacto (padding `10px 20px`)
- Sticky + backdrop blur leve em scroll

---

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

---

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

---

### 7.7 Seção CTA Final

Baseado no protótipo (seção verde):
- Background: gradient `linear-gradient(135deg, #3D7040, #2D5A3D)`
- Heading: Warm White / `700`
- Subtexto: Mint `opacity 0.85`
- 2 botões: primário (Warm White bg + Forest text) e secundário (outline Warm White)

---

*← [03 — Espaçamento, Bordas & Sombras](./03-spacing-shadows.md) · Próximo: [05 — Iconografia & Mídias →](./05-iconography-media.md)*
