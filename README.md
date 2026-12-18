# gerenciamento-adocoes-app

Front-end em Angular do **Gerenciamento de Adoções**, um sistema para ONGs de proteção animal registrarem adoções e acompanharem os animais depois que chegam ao novo lar.

A aplicação está publicada em [site--gerencimanto-adocoes-app--cj6ybc4ywxr4.code.run](https://site--gerencimanto-adocoes-app--cj6ybc4ywxr4.code.run). O acesso exige login.

## O que o sistema faz

- **ONGs:** cadastro, consulta e edição.
- **Animais e adotantes:** cadastro e consulta.
- **Adoções:** relaciona ONG, animal e adotante, com o documento da adoção em PDF, que pode ser aberto no próprio relatório.
- **Acompanhamentos:** registra as condições do animal após a adoção (de 7 a 365 dias), com fotos e vídeos. A consulta é feita pelo CPF do adotante.
- **Acesso:** login por sessão, com proteção CSRF. Sem sessão ativa, o sistema redireciona para a tela de login.

## Projetos relacionados

| Projeto | O que é |
|---|---|
| [gerenciamento-adocoes-api-k6](https://github.com/giduol/gerenciamento-adocoes-api-k6) | API em Spring Boot e testes de performance com k6 |
| [gerenciamento-adocoes-api-restassured](https://github.com/giduol/gerenciamento-adocoes-api-restassured) | Testes funcionais da API com Rest Assured |
| [gerenciamento-adocoes-playwright](https://github.com/giduol/gerenciamento-adocoes-playwright) | Testes end-to-end com Playwright |
| [gerenciamento-adocoes-cypress](https://github.com/giduol/gerenciamento-adocoes-cypress) | Testes end-to-end com Cypress |

## Tecnologias

Angular 21, TypeScript, RxJS, SCSS, Vitest, Docker e nginx.

## Como rodar

Pré-requisitos:

- Node.js 22.12 ou superior (versão LTS) e npm
- A [API](https://github.com/giduol/gerenciamento-adocoes-api-k6) rodando em `http://localhost:8080`

```bash
npm ci
npm start
```

Acesse `http://localhost:4200`.

### Primeiro acesso

Em um computador novo, a API precisa de duas configurações.

**1. Arquivo `.env`**, na raiz do projeto da API, antes de iniciá-la. Ele aponta para o banco do Docker Compose e faz a API criar as tabelas:

```properties
DB_URL=jdbc:postgresql://localhost:5433/gerenciamento_adocoes
DB_USERNAME=adocoes
DB_PASSWORD=adocoes
DDL_AUTO=update
JWT_SECRET=troque-por-um-texto-longo-qualquer-para-uso-local
```

**2. Um usuário para o login**, porque a API não cria nenhum. Com a API já iniciada, abra o banco na pasta do projeto dela:

```bash
docker compose exec db psql -U adocoes -d gerenciamento_adocoes
```

E crie um usuário, apenas para uso local:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

INSERT INTO usuarios (username, password_hash, enabled)
VALUES ('admin', crypt('admin', gen_salt('bf', 10)), true);
```

## Comandos

| Comando | O que faz |
|---|---|
| `npm start` | Sobe o front local, usando a API local |
| `npm run start:prod` | Sobe o front local, usando a API de **produção** |
| `npm test` | Roda os testes unitários com Vitest |
| `npm run build` | Gera o build de produção em `dist/` |
| `npm run build:dev` | Gera o build de desenvolvimento |

> **Cuidado com `start:prod`:** tudo o que for cadastrado ou editado vai para o banco de produção.

## Comunicação com a API

O front sempre chama a API pelo prefixo `/api`, no mesmo endereço em que está rodando. Quem encaminha a chamada muda conforme o ambiente:

| Ambiente | Quem encaminha | Destino |
|---|---|---|
| `npm start` | `proxy.conf.cjs` | `http://localhost:8080` |
| `npm run start:prod` | `proxy.prod.conf.cjs` | API de produção |
| Imagem Docker | `nginx.conf` | API de produção |

Assim, o navegador vê front e API no mesmo domínio, o que evita problemas de CORS e de cookies.

## Docker

A imagem faz o build do Angular e serve os arquivos com nginx, na porta 8080. Ela também usa a API de **produção**.

```bash
docker build -t gerenciamento-adocoes-app .
docker run --rm -p 8081:8080 gerenciamento-adocoes-app
```

Acesse `http://localhost:8081`.

## Estrutura

```
src/
├── app/
│   ├── auth/             login, sessão, guard de rotas e interceptor de CSRF
│   ├── template/         cabeçalho, menu e rodapé
│   ├── home/             página inicial
│   ├── cartoes/          cadastro de ONGs
│   ├── ongs/             consulta e edição de ONGs
│   ├── animais/          cadastro e consulta de animais
│   ├── adotantes/        cadastro e consulta de adotantes
│   ├── adocoes/          registro e relatório de adoções
│   ├── acompanhamentos/  registro e consulta de acompanhamentos
│   ├── relatorios/       painel com os relatórios
│   └── shared/           endereço da API e formatação de datas
└── environments/         configuração de cada ambiente
```
