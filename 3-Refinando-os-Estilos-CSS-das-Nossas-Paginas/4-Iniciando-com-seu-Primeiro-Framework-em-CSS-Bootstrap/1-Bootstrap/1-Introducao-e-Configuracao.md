# Introdução a Frameworks CSS e Bootstrap

## 1. O que é um Framework CSS
Um **framework CSS** é um conjunto pronto de estilos, classes utilitárias, sistema de grid e componentes de interface (botões, menus, modais, carrosséis) que acelera o desenvolvimento e padroniza a responsividade.

Exemplos populares:
- **Bootstrap** (baseado em componentes prontos e grid de 12 colunas).
- **Tailwind CSS** (baseado em *utility classes*).
- **Bulma**, **Foundation**, **Materialize**.

## 2. Configurando o Bootstrap 5 no Projeto
A forma mais rápida para estudos e protótipos é incluir via **CDN** no HTML:

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Projeto Bootstrap</title>
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css"
    rel="stylesheet"
  >
</head>
<body>
  <!-- Conteúdo -->

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

> O `bootstrap.bundle.min.js` inclui o **Popper.js**, necessário para componentes interativos como *dropdowns*, *tooltips*, *popovers*, *tabs* e *modals*.

## 3. Conceitos Base do Bootstrap
- **Containers:** `.container` (largura fixa por breakpoint) e `.container-fluid` (`100%`).
- **Grid de 12 colunas:** `.row` + `.col-*` (`sm`, `md`, `lg`, `xl`, `xxl`).
- **Espaçamentos utilitários:** `{m|p}{t|b|s|e|x|y}-{0..5}` (ex.: `mt-4`, `py-5`, `px-3`).
- **Cores semânticas:** `primary`, `secondary`, `success`, `danger`, `warning`, `info`, `light`, `dark`.
