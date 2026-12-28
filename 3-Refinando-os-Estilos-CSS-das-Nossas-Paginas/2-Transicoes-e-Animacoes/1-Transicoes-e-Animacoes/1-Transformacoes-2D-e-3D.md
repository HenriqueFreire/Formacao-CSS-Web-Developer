# Transformações 2D e 3D no CSS (`transform`)

A propriedade `transform` permite mover, girar, escalar e inclinar elementos **sem alterar o fluxo do documento**.

## 1. Transformações 2D
- **`translate(x, y)`** (ou `translateX()`, `translateY()`): move o elemento a partir da posição original.
- **`rotate(deg)`**: gira o elemento no plano 2D (ex.: `45deg`, `-15deg`, `0.5turn`).
- **`scale(x, y)`** (ou `scaleX()`, `scaleY()`): amplia (`> 1`) ou reduz (`< 1`) o tamanho.
- **`skew(x, y)`** (ou `skewX()`, `skewY()`): inclina o elemento nos eixos X e/ou Y.
- **`matrix(a, b, c, d, tx, ty)`**: combina escala, inclinação e translação em uma matriz 2D.

```css
.card:hover {
  transform: translateY(-6px) scale(1.03) rotate(-1deg);
}
```

> A **ordem das funções** importa: `translate(50px) rotate(45deg)` produz resultado diferente de `rotate(45deg) translate(50px)`.

## 2. Transformações 3D e Perspectiva
Para criar profundidade no eixo **Z** (saindo/entrando na tela):

- **`perspective`**: define a distância entre o observador e o plano `z=0` (quanto menor o valor, mais dramático o efeito 3D).
  - No **elemento pai**: `perspective: 800px;` (ponto de fuga compartilhado).
  - Na própria função: `transform: perspective(800px) rotateY(45deg);`.
- **`rotateX()` / `rotateY()` / `rotateZ()`**: rotação em torno de cada eixo.
- **`translateZ()` / `translate3d(x, y, z)`**: deslocamento em profundidade.
- **`scaleZ()` / `scale3d(x, y, z)`**: escala tridimensional.
- **`matrix3d(...)`**: matriz 4×4 completa para transformações 3D.

## 3. Propriedades de Controle
- **`transform-origin`**: ponto pivô da transformação (padrão: `50% 50%` / `center`).
  ```css
  .porta { transform-origin: left center; }
  ```
- **`transform-style: preserve-3d`**: faz filhos herdarem o espaço 3D do pai (essencial para cubos e cards 3D).
- **`backface-visibility: hidden`**: oculta a face traseira de um elemento rotacionado — base do efeito *flip card*.
