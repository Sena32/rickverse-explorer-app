<div align="center">

# Rickverse Explorer

**Front-end em React para explorar personagens, episódios e localizações do universo Rick and Morty.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/rickverse-explorer-app)
![Licença](https://img.shields.io/github/license/Sena32/rickverse-explorer-app)
![Status](https://img.shields.io/badge/status-estudo-yellow)

[Documentação](docs/) · [Reportar problema](https://github.com/Sena32/rickverse-explorer-app/issues)

</div>

## Sobre

Aplicação criada para estudar o consumo de APIs públicas, a componentização em React e o empacotamento com Docker. Os dados vêm da [The Rick and Morty API](https://rickandmortyapi.com/).

## Funcionalidades

- Listagem paginada de personagens, episódios e localizações
- Página de detalhe de cada personagem, episódio e localização
- Estados de carregamento e de erro
- Empacotamento com Docker

## Stack

React 18 · Create React App · React Router 6 · React Bootstrap · Axios · Docker

## Como rodar

Pré-requisito: Node.js e npm (ou Docker).

```bash
npm install
npm start
```

Abra http://localhost:3000. Com Docker, use `make image-build` e `make container-start`.

## Testes

Ainda não há testes automatizados: o único teste é o do scaffold do Create React App. Próximo passo: testes das listas, do detalhe e dos helpers com mock do Axios.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): rotas, componentes, fluxo de dados e pontos de atenção

## O que estudei aqui

- Consumo de API REST pública com Axios
- Componentização e componentes compartilhados em React
- Rotas aninhadas com React Router 6
- Empacotamento da aplicação com Docker e Makefile

## Roadmap

- [x] Listagem e detalhe de personagens, episódios e localizações
- [x] Containerização com Docker
- [ ] Busca por nome e filtro por espécie e status
- [ ] Testes reais com mock do Axios e CI no GitHub Actions
- [ ] Hook único de busca de dados com tratamento de erro de rede
- [ ] Dockerfile multi-stage servindo o build estático e deploy na Vercel ou Netlify

## Licença

GPL-3.0: veja [LICENSE](LICENSE).

---
<div align="center">

Feito por <a href="https://github.com/Sena32">Ailton Sena</a>

[![GitHub Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sena32/)
[![Linkedin Badge](https://img.shields.io/badge/Ailton_Sena-000?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ailtonsenap/)

</div>
