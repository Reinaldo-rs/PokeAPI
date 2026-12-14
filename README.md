# PokeAPI

Aplicativo mobile/web desenvolvido com **Ionic + Angular** que consome a [PokeAPI](https://pokeapi.co/) para exibir Pokémons com detalhes, favoritos, paginação e design responsivo.

## O que faz

- Lista de Pokémons consumindo a API pública PokeAPI, com tela de detalhes, favoritos e paginação.
- Projeto avaliatório com foco em boas práticas: injeção de dependência, organização em módulos/páginas do Ionic e usabilidade mobile.
- Empacotamento mobile via **Capacitor**, a partir da mesma base Angular.

> Status: projeto de estudo/avaliação, criado para praticar Angular + Ionic consumindo uma API REST real.

## Stack

Angular 19 · Ionic 8 · Capacitor · TypeScript · RxJS · Karma/Jasmine (testes) · ESLint

## Como rodar

Pré-requisitos: Node.js.

```bash
npm install
npm start        # ng serve
```

Para rodar com a CLI do Ionic, se instalada:

```bash
ionic serve
```

## Scripts

| Comando | Descrição |
| --- | --- |
| `npm start` | Servidor de desenvolvimento (`ng serve`) |
| `npm run build` | Build do projeto |
| `npm test` | Testes unitários (Karma/Jasmine) |
| `npm run lint` | ESLint no projeto |

## Licença

MIT — veja [LICENSE](LICENSE).
