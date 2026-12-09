# Arquitetura: Rickverse Explorer

## Visão geral

SPA em React criada com Create React App. As páginas buscam os dados direto na [The Rick and Morty API](https://rickandmortyapi.com/) por meio de uma instância do Axios, sem backend próprio.

```mermaid
flowchart LR
    Browser[Navegador] --> Router[React Router<br/>src/Router]
    Router --> Layout[LayoutContainer]
    Layout --> Pages[Páginas<br/>lista e detalhe]
    Pages --> Components[Listas<br/>personagens, episódios, localizações]
    Pages --> Shared[Componentes compartilhados<br/>InfoCard, Table, Spinner, SectionWrapper]
    Pages --> Http[utils/http.js<br/>Axios]
    Components --> Http
    Http --> API[(The Rick and Morty API)]
```

## Rotas

| Rota | Página |
|---|---|
| `/` | Página principal com a lista de personagens |
| `/personagem/:id` | Detalhe do personagem |
| `/episodio` | Lista de episódios |
| `/episodio/:id` | Detalhe do episódio |
| `/localizacao` | Lista de localizações |
| `/localizacao/:id` | Detalhe da localização |

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| Router | Definição das rotas aninhadas no layout | `src/Router` |
| Páginas | Telas de lista e de detalhe | `src/pages` |
| Componentes | Listas de personagens, episódios e localizações, e o layout | `src/components` |
| Compartilhados | `InfoCard`, lista de cards, tabela, spinner e wrapper de seção | `src/shared` |
| HTTP | Instância do Axios com a URL base da API e timeout de 10 s | `src/utils/http.js` |
| Helpers | Funções utilitárias | `src/helpers` |

## Fluxo principal: detalhe de um personagem

1. O usuário clica num personagem da lista e o React Router abre `/personagem/:id`.
2. A página `detail-character` lê o `id` da rota e chama a API pelo cliente HTTP.
3. Enquanto a resposta não chega, o `Spinner` é exibido; depois, os dados aparecem nos componentes de `shared/`.

## Docker

O `dockerfile` instala as dependências e roda `npm start` (servidor de desenvolvimento) na porta 3000. O `makefile` tem os atalhos `image-build`, `image-clean`, `container-start` e `container-remove`.

## Pontos de atenção

- O único teste é o do scaffold do CRA, que não reflete a aplicação.
- O tratamento de erro de rede é frágil (`components/character-list/index.js:28`, `pages/detail-character/index.js:52`), e a lógica de busca se repete entre as páginas.
- A imagem Docker usa `node:latest` e o servidor de desenvolvimento, não um build estático.
- O Create React App foi descontinuado; uma migração para Vite simplificaria o build.
