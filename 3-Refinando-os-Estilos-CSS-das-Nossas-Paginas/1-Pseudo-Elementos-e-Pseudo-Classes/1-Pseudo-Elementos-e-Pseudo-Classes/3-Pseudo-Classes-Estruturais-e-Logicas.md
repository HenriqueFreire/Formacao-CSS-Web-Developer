# Pseudo-classes Estruturais e Lógicas

## 1. `:root`
Seleciona o elemento raiz do documento (`<html>` em HTML), com especificidade maior que o seletor `html`. É o local padrão para declarar **variáveis CSS**:

```css
:root {
  --cor-primaria: #2563eb;
  --cor-fundo: #0f172a;
}
```

## 2. Pseudo-classes Estruturais
Permitem selecionar filhos com base na posição na árvore DOM:

| Seletor | Descrição |
| :--- | :--- |
| `:nth-child(n)` | Seleciona o filho na posição `n` (`odd`, `even`, `2n+1`, etc.) |
| `:nth-of-type(n)` | Igual ao anterior, mas conta apenas elementos da mesma tag |
| `:first-of-type` / `:last-of-type` | Primeiro ou último elemento de um determinado tipo no pai |
| `:nth-last-child(n)` / `:nth-last-of-type(n)` | Conta a partir do **final** |
| `:only-child` | Elemento que é o único filho do pai |
| `:only-of-type` | Único elemento daquela tag dentro do pai |
| `:empty` | Elemento sem filhos nem texto |

```css
tbody tr:nth-child(even) {
  background: #f8fafc;
}

.aviso:empty {
  display: none;
}
```

## 3. Pseudo-classes Lógicas e Funcionais
Simplificam seletores complexos e controlam a especificidade:

- **`:is(...)`**: agrupa seletores; assume a **maior especificidade** da lista.
  ```css
  :is(h1, h2, h3) a {
    text-decoration: none;
  }
  ```
- **`:where(...)`**: igual ao `:is()`, mas com **especificidade zero (`0,0,0`)** — ótimo para resets e estilos base fáceis de sobrescrever.
  ```css
  :where(ul, ol) {
    padding-left: 1.25rem;
  }
  ```
- **`:not(...)`**: nega um seletor (seleciona tudo exceto o que corresponder).
  ```css
  button:not(:disabled):hover {
    transform: translateY(-1px);
  }
  ```
- **`:has(...)`**: seletor "pai/relacional" — aplica estilo a um elemento com base no que ele **contém** ou precede.
  ```css
  .card:has(img) {
    padding-top: 0;
  }
  ```
