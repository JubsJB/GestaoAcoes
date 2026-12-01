# Frontend — Gestão de Ações

Interface Angular para acompanhar carteiras, ações, corretoras, operações, custódia e indicadores financeiros por moeda. Inclui autenticação e administração de usuários. As instruções gerais de execução estão no [README raiz](../README.md).

## Requisitos e comandos

Angular/CLI 22.1.4, Angular Material/CDK, TypeScript estrito, componentes standalone, RxJS e SCSS. Use Node `^22.22.3 || ^24.15.0 || ^26.0.0` e npm 11.17.0 conforme [package.json](package.json). Não é necessária CLI global.

Dentro de `frontend/`:

```sh
npm ci
npm start
npm test -- --watch=false
npm run build
```

Abra `http://localhost:4200` com backend em `http://localhost:8080`. `npm ci` usa o lockfile; `npm install` é reservado à manutenção intencional das dependências. Testes usam Vitest/jsdom. O build gera `dist/frontend/browser/` e atualmente apresenta avisos de tamanho do bundle e CSS de evolução.

## API

O provider central de [API_BASE_URL](src/app/core/config/api.config.ts) usa `/api`. No desenvolvimento, [proxy.conf.json](proxy.conf.json) encaminha `/api/corretoras` para `http://localhost:8080/corretoras` e remove o prefixo. Não existem chaves de providers no frontend.

O proxy não acompanha o build de produção. A hospedagem deve encaminhar `/api` ao backend e tratar rotas Angular, ou adaptar o provider central de URL. O build frontend é independente do Maven; não há deploy automatizado nesta entrega.

OpenAPI do backend: `/v3/api-docs`, `/v3/api-docs.yaml` e `/swagger-ui.html`. A [coleção Postman](../docs/api/gestao-acoes.postman_collection.json) usa a URL direta do backend.

## Autenticação e acesso

As rotas públicas incluem `/login`, `/definir-senha` e `/redefinir-senha`. O `sessionGuard` protege o shell e suas rotas filhas, e o `adminGuard` protege a área `/usuarios`. A sessão é restaurada pela consulta `/auth/me`. O navegador envia o cookie JWT HttpOnly na mesma origem e as mutações incluem o token CSRF conforme o contrato da API.

`USER` consulta dados financeiros compartilhados, incluindo posições, distribuição por corretora e histórico de custódia. `ADMIN` também pode registrar movimentações e estornos de custódia e administrar usuários, com cadastro, alteração de perfil ou situação e emissão de códigos de senha. A interface oculta ações sem permissão e o backend aplica a autorização em cada requisição. [Guia de autenticação](../docs/AUTENTICACAO.md) · [Rotas Angular](src/app/app.routes.ts)

## Organização

```text
src/app/
├── core/       configuração HTTP, sessão, guards, erros e contexto de carteira
├── layout/     shell e navegação responsiva
├── shared/     componentes, feedback e formatação reutilizáveis
└── features/   dashboard, carteiras (inclui custódia), acoes, corretoras, operacoes, auth e usuarios
```

Os serviços consomem DTOs backend. Cálculos de posição, preço médio e resultados permanecem no backend. A interface formata dados e constrói a geometria dos gráficos; não converte moedas nem implementa o cálculo contábil oficial.

O contexto de carteira orienta dashboard e operações. Atualização de cotação e criação de snapshot são manuais. Compra e venda recebem preço efetivo informado pelo usuário; prévia histórica e sugestão de venda são consultas independentes. O envio de ordens para corretoras está fora do escopo.
