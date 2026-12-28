# Metodologias CSS: BEM, SMACSS e OOCSS

Convenções de nomenclatura e arquitetura ajudam a manter o CSS escalável, legível e livre de conflitos em equipes maiores.

## 1. BEM (Block, Element, Modifier)
- **Block (`.card`)**: componente independente.
- **Element (`.card__title`)**: parte interna do bloco (`__`).
- **Modifier (`.card--featured`)**: variação visual ou de estado (`--`).

```css
.card { background: #fff; }
.card__title { font-size: 1.25rem; }
.card__button { padding: 8px 16px; }
.card--featured { border: 2px solid #2563eb; }
```

## 2. SMACSS (Scalable and Modular Architecture for CSS)
Organiza os arquivos CSS em 5 categorias:
1. **Base:** estilos padrão de tags (`body`, `h1`, `a`, resets).
2. **Layout:** estrutura principal da página (ex.: `.l-header`, `.l-sidebar`).
3. **Module:** componentes reutilizáveis (`.card`, `.modal`, `.btn`).
4. **State:** estados visuais (`.is-active`, `.is-hidden`, `.is-open`).
5. **Theme:** cores/tipografia para temas (ex.: tema escuro).

## 3. OOCSS (Object Oriented CSS)
Dois princípios principais:
1. **Separar estrutura de aparência (*skin*):**
   ```css
   .btn { padding: 10px 18px; border-radius: 6px; } /* estrutura */
   .btn-primary { background: #2563eb; color: #fff; } /* aparência */
   ```
2. **Separar container de conteúdo:** evite estilos que dependem de onde o elemento está (`.sidebar h2`) — use classes reutilizáveis no próprio componente (`.titulo-card`).
