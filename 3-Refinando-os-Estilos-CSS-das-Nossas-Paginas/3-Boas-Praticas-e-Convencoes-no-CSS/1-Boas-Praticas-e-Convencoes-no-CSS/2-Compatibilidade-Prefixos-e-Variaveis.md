# Compatibilidade, Prefixos e Variáveis CSS

## 1. Motores de Renderização
Cada navegador interpreta HTML/CSS com um motor diferente:
- **Blink:** Google Chrome, Microsoft Edge, Opera, Brave.
- **Gecko:** Mozilla Firefox.
- **WebKit:** Safari (macOS/iOS).

Testar em mais de um motor evita surpresas de layout, fonte ou suporte a recursos recentes.

## 2. Navegadores sem Suporte a Recursos Modernos
Estratégias seguras (*progressive enhancement*):
- **Fallbacks:** declare uma propriedade simples antes da moderna.
  ```css
  .banner {
    background: #1d4ed8;
    background: linear-gradient(135deg, #2563eb, #7c3aed);
  }
  ```
- **Feature queries (`@supports`):** aplica estilos apenas se o navegador suportar o recurso.
  ```css
  @supports (display: grid) {
    .grade {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
    }
  }
  ```
- Consulte suporte real no **Can I Use** (`caniuse.com`).

## 3. Prefixos no CSS (*Vendor Prefixes*)
Permitem usar recursos experimentais ou ainda em padronização:
- `-webkit-` (Chrome, Safari, Edge)
- `-moz-` (Firefox)
- `-ms-` (antigo Internet Explorer / Edge legado)
- `-o-` (Opera antigo)

> Em projetos modernos com build (Vite/PostCSS), ferramentas como **Autoprefixer** adicionam prefixos automaticamente quando necessário.

## 4. Variáveis CSS (*Custom Properties*)
Centralizam cores, espaçamentos, fontes e facilitam temas claro/escuro:

```css
:root {
  --cor-primaria: #2563eb;
  --cor-texto: #0f172a;
  --espaco-md: 16px;
}

.botao {
  background: var(--cor-primaria);
  padding: var(--espaco-md);
}

/* Fallback opcional */
.texto {
  color: var(--cor-secundaria, #475569);
}
```
