# Compêndio Interativo de D&D 5ª Edição

Uma aplicação web simples e elegante que serve como um guia de referência rápida para as raças e classes básicas de Dungeons & Dragons 5ª Edição. O projeto foi desenvolvido para demonstrar a manipulação do DOM com JavaScript puro e estilização com CSS moderno.

![Prévia do Projeto](assets/preview.webp)

## 🚀 Deploy

Você pode acessar a versão ao vivo do projeto aqui:
**[Link para o Deploy no GitHub Pages]**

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
- **IA Gemini**: Analise e correção de código.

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

- **Imagem de preview (`assets/preview.webp`):** reencodificada de fato em WebP (~64 KB, redução relevante frente ao PNG original), mantendo o arquivo original fora do caminho crítico de renderização.
- **SEO e links externos:** adicionada `meta name="description"` no `index.html` e `rel="noopener noreferrer"` nos links `target="_blank"` gerados em `src/script.js`.
- **Limpeza e minificação:** aplicado `trim()` na busca, removida redundância de `keydown` (`Enter`) e criadas versões minificadas (`src/style.min.css` e `src/script.min.js`) preservando os arquivos originais legíveis.
- **Observação sobre oscilação (Mobile):** a queda pontual de `Performance` (99 → 83) coincide com LCP de `3.1 s` e CLS de `0.205`, comum em medições locais devido à injeção dinâmica dos cards via `fetch` e ao CSS externo `rpg-awesome.min.css`.

### Evidências

- `./reports/antes-mobile.png`
- `./reports/antes-desktop.png`
- `./reports/depois-mobile.png`
- `./reports/depois-desktop.png`

## ⚙️ Como Executar Localmente

Este projeto foi desenvolvido para ser um projeto front-end estático, não há necessidade de um processo de build complexo.

1.  Clone este repositório:
    ```bash
    git clone https://github.com/seu-usuario/seu-repositorio.git
    ```
2.  Navegue até a pasta do projeto.
3.  Abra o arquivo `index.html` diretamente no seu navegador de preferência.

---

## ✒️ Autor

**Lucas Matheus Savoia Alves**

- Github: [@lucassavoia85](https://github.com/lucassavoia85)
- LinkedIn: [@lucas-matheus-savoia-alves-a92a453aa](https://www.linkedin.com/in/lucas-matheus-savoia-alves-a92a453aa)
