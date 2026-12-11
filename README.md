# Construindo uma Pokédex com JavaScript

Aplicação web responsiva de Pokédex desenvolvida como desafio de projeto da **DIO (Digital Innovation One)**, consumindo dados reais da **PokéAPI** (`pokeapi.co`) com carregamento paginado até os primeiros **151 Pokémon**.

## Funcionalidades

- **Consumo da PokéAPI:** Busca paginada (`offset` e `limit`) e detalhamento individual de cada Pokémon com `fetch` e `Promise.all`.
- **Modelo de domínio (`Pokemon`):** Padronização dos dados da API em propriedades claras (`number`, `name`, `type`, `types` e `photo`) com fallbacks de imagem.
- **Estilo por tipo elemental:** Cores temáticas aplicadas aos cards e badges de tipo (`grass`, `fire`, `water`, `electric`, entre outros).
- **Interface escura e responsiva:** Layout em CSS Grid que adapta o número de colunas conforme a largura da tela, sobre tema escuro (`#0f172a` e `#1e293b`) e botão **carregar mais pokemons**.

## Tecnologias Utilizadas

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![PokéAPI](https://img.shields.io/badge/Pok%C3%A9API-EF5350?style=for-the-badge&logo=pokemon&logoColor=white)](https://pokeapi.co/)
[![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/HigorCamposGit/Pokedex-com-JS)

## Estrutura de Pastas

```text
js-developer-pokedex/
├── assets/
│   ├── css/
│   │   ├── global.css
│   │   └── pokedex.css
│   ├── js/
│   │   ├── main.js
│   │   ├── poke-api.js
│   │   └── pokemon-model.js
│   └── favicon.png
├── index.html
└── README.md
```
---

## 🤝 Conecte-se Comigo

<p align="center">
  <img src="https://github.com/HigorCamposGit.png" width="100px" style="border-radius: 50%;" alt="Foto de Higor de Campos" /><br />
  <b>Projeto atualizado por:</b> <a href="https://github.com/HigorCamposGit">Higor de Campos</a>
</p>

---
