# 🎨 mevns — Iconografia & Imagens

> Parte do [Design System](./design-system.md)  
> Seções 8 e 9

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

*← [04 — Componentes de UI](./04-components.md) · Próximo: [06 — Motion & Estados →](./06-motion-states.md)*
