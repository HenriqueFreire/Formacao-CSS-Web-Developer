# Animações e `@keyframes`

Diferente das transições (que vão de um estado A para B), as **animações CSS** definem múltiplos quadros-chave com `@keyframes` e podem rodar automaticamente ou em loop.

## 1. Definindo `@keyframes`
```css
@keyframes flutuar {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
  100% {
    transform: translateY(0);
  }
}
```

## 2. Propriedades de Animação
- **`animation-name`**: nome do `@keyframes`.
- **`animation-duration`**: duração de um ciclo completo (`2s`, `500ms`).
- **`animation-delay`**: atraso antes de começar.
- **`animation-iteration-count`**: número de repetições (`1`, `3`, `infinite`).
- **`animation-direction`**: `normal` | `reverse` | `alternate` | `alternate-reverse`.
- **`animation-timing-function`**: curva de aceleração (`ease`, `linear`, `ease-in-out`, `cubic-bezier(...)`).
- **`animation-fill-mode`**: controla o estilo antes/depois da animação:
  - `none` (padrão)
  - `forwards` (mantém o último quadro)
  - `backwards` (aplica o primeiro quadro durante o `delay`)
  - `both` (combina `forwards` e `backwards`)
- **`animation-play-state`**: `running` ou `paused` (útil em `:hover` ou controle via JS).

## 3. Shorthand `animation`
```css
.elemento {
  animation: flutuar 2.4s ease-in-out 0.2s infinite alternate both;
}

.elemento:hover {
  animation-play-state: paused;
}
```

## 4. Acessibilidade
Respeite sempre usuários que preferem menos movimento:
```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```
