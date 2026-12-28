# Pseudo-elementos no CSS (`::`)

Pseudo-elementos permitem estilizar **partes específicas** de um elemento ou inserir conteúdo decorativo via CSS. Pela convenção moderna, usam **dois dois-pontos (`::`)**.

## 1. `::first-letter` e `::first-line`
Estilizam a primeira letra (efeito *drop cap*) ou a primeira linha renderizada de um bloco de texto:

```css
p::first-letter {
  font-size: 2.4rem;
  font-weight: 700;
  color: #3b82f6;
}

p::first-line {
  font-weight: 600;
  letter-spacing: 0.04em;
}
```

## 2. `::backdrop`
Estiliza o fundo atrás de elementos exibidos na camada superior (*top layer*), como `<dialog>` aberto via `showModal()` ou elementos em tela cheia:

```css
dialog::backdrop {
  background: rgba(15, 23, 42, 0.72);
  backdrop-filter: blur(4px);
}
```

## 3. `::marker`
Customiza o marcador de itens de lista (`<li>` e `<summary>`):

```css
li::marker {
  color: #14b8a6;
  font-size: 1.1rem;
}
```

## 4. `::placeholder`
Define cor e estilo do texto de placeholder em `<input>` e `<textarea>`:

```css
input::placeholder {
  color: #94a3b8;
  font-style: italic;
}
```

## 5. `::selection`
Controla o destaque quando o usuário seleciona texto com o mouse ou teclado:

```css
::selection {
  background: #2563eb;
  color: #ffffff;
}
```

## 6. `::file-selector-button`
Estiliza o botão nativo de `<input type="file">`:

```css
input[type="file"]::file-selector-button {
  background: #2563eb;
  color: #fff;
  border: none;
  padding: 8px 14px;
  border-radius: 6px;
  cursor: pointer;
}
```

## 7. `::before` e `::after`
Inserem conteúdo gerado antes ou depois do conteúdo interno de um elemento (sempre exigem a propriedade `content`):

```css
.badge::before {
  content: "★ ";
  color: #f59e0b;
}

.link-externo::after {
  content: " ↗";
  font-size: 0.85em;
}
```

> Use `::before`/`::after` apenas para elementos **decorativos**. Informações essenciais para acessibilidade devem estar no HTML.
