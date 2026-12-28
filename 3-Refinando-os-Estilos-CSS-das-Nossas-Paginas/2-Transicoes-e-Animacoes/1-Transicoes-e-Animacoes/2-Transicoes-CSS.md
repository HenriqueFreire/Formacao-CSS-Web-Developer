# Transições no CSS (`transition`)

Transições suavizam a mudança de propriedades CSS entre dois estados (ex.: normal → `:hover`, `:focus` ou classe alternada).

## 1. Subpropriedades
- **`transition-property`**: propriedade(s) que serão animadas (`transform`, `background-color`, `opacity`, `all`).
- **`transition-duration`**: duração da transição (`200ms`, `0.3s`).
- **`transition-timing-function`**: curva de velocidade (`ease`, `linear`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier(...)`).
- **`transition-delay`**: atraso antes de iniciar.

## 2. Shorthand `transition`
```css
/* property | duration | timing-function | delay */
.botao {
  background: #2563eb;
  transform: translateY(0);
  transition: transform 0.2s ease-out, background-color 0.25s ease;
}

.botao:hover {
  background: #1d4ed8;
  transform: translateY(-3px);
}
```

> Dica de performance: prefira transicionar **`transform`** e **`opacity`**, pois rodam na GPU sem recalcular o layout inteiro da página.

## 3. Transições com Pseudo-elementos
Muito usadas para criar sublinhados animados e efeitos de preenchimento:

```css
.link {
  position: relative;
}

.link::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -2px;
  width: 100%;
  height: 2px;
  background: #38bdf8;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.25s ease;
}

.link:hover::after {
  transform: scaleX(1);
}
```
