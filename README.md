# Compêndio Interativo de D&D 5ª Edição

Uma aplicação web simples e elegante que serve como um guia de referência rápida para as raças e classes básicas de Dungeons & Dragons 5ª Edição. O projeto foi desenvolvido para demonstrar a manipulação do DOM com JavaScript puro e estilização com CSS moderno.

![Prévia do Projeto](assets/preview.webp)

## 🚀 Deploy

Repositório estático; se houver publicação ativa no GitHub Pages, adicione o link aqui.

---

## 🎯 Funcionalidades

- **Visualização em Cards**: Todas as raças e classes são apresentadas em cards individuais, organizados em seções.
- **Busca Dinâmica**: Filtre os cards em tempo real digitando o nome de uma raça ou classe no campo de busca.
- **Design Temático**: Interface com fontes e ícones que remetem ao universo de D&D.
- **Responsividade**: O layout se adapta a diferentes tamanhos de tela, de desktops a dispositivos móveis.
- **Links Externos**: Cada card contém um link para a respectiva página no D&D Beyond para informações mais detalhadas.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi construído utilizando as seguintes tecnologias:

- **HTML5**: Estrutura semântica da página.
- **CSS3**: Estilização completa, utilizando Flexbox, Grid Layout e Variáveis CSS para um design moderno e responsivo.
- **JavaScript (ES6+)**: Manipulação dinâmica do DOM para gerar e filtrar o conteúdo dos cards sem a necessidade de frameworks.
- **RPG Awesome**: Biblioteca de ícones temáticos para RPG.
- **IA Gemini**: Análise e correção de código.

---

## Otimização de Performance (Lighthouse)

### Tabela comparativa (Antes vs. Depois)

| Perfil      | Métrica        | Antes | Depois |
| :---------- | :------------- | :---: | :----: |
| **Mobile**  | Performance    |  98   |   98   |
| **Mobile**  | Accessibility  |  92   |   92   |
| **Mobile**  | Best Practices |  96   |   96   |
| **Mobile**  | SEO            |  90   |  100   |
| **Mobile**  | FCP            | 1.6 s | 1.6 s  |
| **Mobile**  | LCP            | 2.3 s | 2.3 s  |
| **Mobile**  | TBT            | 0 ms  |  0 ms  |
| **Mobile**  | CLS            | 0.031 | 0.033  |
| **Desktop** | Performance    |  100  |  100   |
| **Desktop** | Accessibility  |  93   |   93   |
| **Desktop** | Best Practices |  96   |   96   |
| **Desktop** | SEO            |  90   |  100   |
| **Desktop** | FCP            | 0.6 s | 0.5 s  |
| **Desktop** | LCP            | 0.6 s | 0.6 s  |
| **Desktop** | TBT            | 0 ms  |  0 ms  |
| **Desktop** | CLS            | 0.049 | 0.041  |

### Principais gargalos e melhorias aplicadas

- **Imagem de preview (`assets/preview.webp`):** reencodificada em WebP (~64 KB, redução relevante frente ao PNG original), fora do caminho crítico de renderização (não foi o fator determinante para LCP/CLS do conteúdo principal).
- **HTML, SEO e links externos:** adicionadas `meta name="viewport"` e `meta name="description"` no `index.html`, `preconnect` para dependências externas, `defer` no script e `rel="noopener noreferrer"` nos links `target="_blank"` gerados em `src/script.js`.
- **DOM, CSS e minificação:** aplicado `DocumentFragment` na montagem dos cards, `trim()` na busca, remoção de redundância de `keydown` (`Enter`), limpeza de caractere invisível e `min-height` no `src/style.css`, com regeneração de `src/style.min.css` e `src/script.min.js`.
- **Observações de medição:** medições executadas localmente em janela anônima (`127.0.0.1:5500`), com ganhos em **SEO (90 → 100)** em Mobile e Desktop, **FCP Desktop (0.6 s → 0.5 s)** e **CLS Desktop (0.049 → 0.041)**. No Mobile, o `CLS` variou levemente de `0.031` para `0.033` (mantendo `Performance` em `98`), e no print `depois-desktop.png` a simulação do DevTools permanece em largura estreita.

### Evidências

![Antes - Desktop](./reports/antes-desktop.jpg)

![Antes - Mobile](./reports/antes-mobile.png)

![Depois - Mobile](./reports/depois-mobile.png)

![Depois - Desktop](./reports/depois-desktop.png)

## ⚙️ Como Executar Localmente

Este projeto foi desenvolvido para ser um projeto front-end estático, não há necessidade de um processo de build complexo.

1.  Clone este repositório:
    ```bash
    git clone [https://github.com/lucassavoia85/compendio-dnd.git](https://github.com/lucassavoia85/compendio-dnd.git)
    ```
2.  Navegue até a pasta do projeto.
3.  Abra o arquivo `index.html` em um servidor local (ex.: Live Server em `127.0.0.1:5500`) para que o `fetch('src/data.json')` funcione sem bloqueios de CORS.

---

## ✒️ Autor

**Lucas Matheus Savoia Alves**

- Github: [@lucassavoia85](https://github.com/lucassavoia85)
- LinkedIn: [@lucas-matheus-savoia-alves-a92a453aa](https://www.linkedin.com/in/lucas-matheus-savoia-alves-a92a453aa)
```[cite: 2, 3, 4, 5]

