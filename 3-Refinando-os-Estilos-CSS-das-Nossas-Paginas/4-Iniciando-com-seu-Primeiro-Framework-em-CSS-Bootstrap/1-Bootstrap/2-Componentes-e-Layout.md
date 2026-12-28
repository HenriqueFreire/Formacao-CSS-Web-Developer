# Componentes e Construção de Página com Bootstrap

Principais componentes explorados no projeto prático da trilha (landing page de cafeteria/catálogo):

## 1. Navbar (Menu de Navegação)
```html
<nav class="navbar navbar-expand-lg bg-light sticky-top">
  <div class="container">
    <a class="navbar-brand fw-bold" href="#">Marca</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="menu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link active" href="#inicio">Início</a></li>
        <li class="nav-item"><a class="nav-link" href="#catalogo">Catálogo</a></li>
      </ul>
    </div>
  </div>
</nav>
```

## 2. Carousel (Carrossel de Imagens)
Usa `.carousel.slide` com `data-bs-ride="carousel"`, `.carousel-inner`, `.carousel-item` (um deles com `.active`), controles e indicadores.

## 3. Citação (`blockquote`)
```html
<figure class="text-center my-5">
  <blockquote class="blockquote">
    <p>"Café bom é o que transforma a manhã."</p>
  </blockquote>
  <figcaption class="blockquote-footer">Autor</figcaption>
</figure>
```

## 4. Cards e Grade Responsiva
```html
<div class="row row-cols-1 row-cols-md-3 g-4">
  <div class="col">
    <div class="card h-100">
      <div class="card-body">
        <h5 class="card-title">Produto</h5>
        <p class="card-text">Descrição breve do item.</p>
      </div>
    </div>
  </div>
</div>
```

## 5. Abas (`nav-tabs`) para Catálogo
Organiza categorias de produtos sem recarregar a página usando `data-bs-toggle="tab"` e `data-bs-target="#painel-id"`.

## 6. Modal (ex.: Localização)
Abre janelas sobrepostas usando `data-bs-toggle="modal"` e `data-bs-target="#modalId"`.

## 7. Rodapé e Ajustes Finais
Combine classes utilitárias (`bg-dark text-light py-4 text-center`) com uma pequena folha CSS própria para refinar identidade visual, alturas de imagens (`object-fit: cover`) e espaçamentos finos.
