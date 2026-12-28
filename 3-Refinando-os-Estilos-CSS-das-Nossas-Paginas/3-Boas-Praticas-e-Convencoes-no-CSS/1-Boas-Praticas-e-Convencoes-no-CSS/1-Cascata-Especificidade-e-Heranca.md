# Cascata, Especificidade, `!important` e Herança

## 1. Hierarquia do Efeito em Cascata
Quando duas ou mais regras disputam a mesma propriedade de um elemento, o navegador resolve o conflito nesta ordem:

1. **Origem e importância** (estilos do navegador → usuário → autor; `!important` inverte a prioridade).
2. **Especificidade** do seletor.
3. **Ordem de aparição** no código (a última declaração vence).

## 2. Especificidade
Cada seletor tem um peso `(ID, Classe/Atributo/Pseudo-classe, Elemento/Pseudo-elemento)`:

| Seletor | Peso |
| :--- | :--- |
| Estilo inline (`style="..."`) | `(1, 0, 0, 0)` |
| ID (`#header`) | `(0, 1, 0, 0)` |
| Classe (`.btn`), atributo (`[type]`), pseudo-classe (`:hover`) | `(0, 0, 1, 0)` |
| Elemento (`p`, `div`), pseudo-elemento (`::before`) | `(0, 0, 0, 1)` |
| Seletor universal (`*`), combinadores (`>`, `+`, `~`), `:where()` | `(0, 0, 0, 0)` |

> Prefira estilizar com **classes simples** em vez de IDs ou cadeias longas de seletores. Isso mantém a especificidade baixa e previsível.

## 3. `!important`
Força uma declaração a sobrescrever qualquer outra regra normal da cascata:

```css
.alerta {
  color: #dc2626 !important;
}
```

Use com extrema moderação (apenas em casos pontuais como utilitários de acessibilidade ou sobrescrita de biblioteca de terceiros), pois dificulta a manutenção.

## 4. Herança
Algumas propriedades são herdadas automaticamente dos elementos pais para os filhos:

- **Herdadas (comuns):** `color`, `font-family`, `font-size`, `line-height`, `text-align`, `visibility`.
- **Não herdadas (comuns):** `margin`, `padding`, `border`, `background`, `width`, `height`, `display`.

Palavras-chave úteis de controle:
- `inherit`: força herdar do pai.
- `initial`: volta ao valor inicial da especificação.
- `unset`: age como `inherit` se a propriedade for herdável, senão como `initial`.
- `revert`: volta ao padrão da folha de estilo do navegador/usuário.
