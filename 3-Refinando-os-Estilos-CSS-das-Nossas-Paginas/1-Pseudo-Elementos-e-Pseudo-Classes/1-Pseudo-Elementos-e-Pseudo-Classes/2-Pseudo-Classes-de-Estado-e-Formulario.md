# Pseudo-classes de Estado, Interação e Formulário (`:`)

Pseudo-classes selecionam elementos em um **estado específico** (interação do usuário, navegação ou validação de formulário). Usam **um dois-pontos (`:`)**.

## 1. Interação e Navegação
- **`:hover`**: quando o cursor passa sobre o elemento.
- **`:active`**: enquanto o elemento está sendo pressionado/clicado.
- **`:focus`**: quando o elemento recebe foco (teclado ou clique).
- **`:target`**: elemento cujo `id` corresponde ao fragmento `#hash` da URL.
- **`:link`** e **`:visited`**: links não visitados e já visitados.

```css
a:link    { color: #2563eb; }
a:visited { color: #7c3aed; }
a:hover   { text-decoration: underline; }
a:active  { opacity: 0.8; }
a:focus-visible { outline: 2px solid #f59e0b; outline-offset: 2px; }

section:target {
  border-left: 4px solid #14b8a6;
  padding-left: 12px;
}
```

> Ordem recomendada para links (**LVHA**): `:link`, `:visited`, `:hover`, `:active`.

## 2. Estados de Formulário
- **`:enabled` / `:disabled`**: campos habilitados ou desabilitados.
- **`:placeholder-shown`**: enquanto o placeholder estiver visível (campo vazio).
- **`:checked` / `:indeterminate`**: checkboxes/radios marcados ou em estado indeterminado.
- **`:required` / `:optional`**: campos obrigatórios ou opcionais.
- **`:autofill`**: campos preenchidos automaticamente pelo navegador.

```css
input:disabled {
  background: #e2e8f0;
  cursor: not-allowed;
}

input:checked + label {
  font-weight: 700;
  color: #0d9488;
}
```

## 3. Validação de Formulário
- **`:valid` / `:invalid`**: conforme as regras de validação HTML (`required`, `type="email"`, `pattern`, etc.).
- **`:in-range` / `:out-of-range`**: para campos numéricos com `min` e `max`.

```css
input:valid {
  border-color: #22c55e;
}

input:invalid:not(:placeholder-shown) {
  border-color: #ef4444;
}

input[type="number"]:out-of-range {
  background: #fee2e2;
}
```
