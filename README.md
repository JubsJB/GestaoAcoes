# Gestão de Ações

Aplicação web para organizar e acompanhar carteiras de ações brasileiras e americanas. Centraliza ativos, corretoras e operações em um histórico que serve de base para calcular posições, preço médio, patrimônio e rentabilidade. Os indicadores são apresentados separadamente em BRL e USD.

## Apresentação acadêmica — 01/12/2026

A demonstração usa a instância Docker preparada em **http://localhost:8081**, no notebook da apresentação, em `http-local` e `sem-integracoes`. As duas carteiras têm operações simuladas e usam cotações persistidas.

O ensaio autenticado de **20/11** aprovou **7/7 etapas**. O percurso mostra o dashboard, as posições, o histórico de compras e vendas e o retorno à tela de origem. Em seguida, alterna de `ADMIN` para `USER` para mostrar a consulta com permissões de leitura. O roteiro registra a versão implantada e as verificações ainda pendentes. [Roteiro da apresentação](docs/APRESENTACAO-DOCKER.md)

[PRD](docs/PRD.md) · [Execução em desenvolvimento](#como-executar-em-desenvolvimento) · [Testes e cobertura](#testes-e-qualidade) · [Documentação técnica](#documentação-técnica)

## Funcionalidades implementadas

| Área | Recursos disponíveis |
| --- | --- |
| **Ações BRASIL/EUA** | Cadastro validado por ticker e mercado, listagem, consulta e atualização manual de cotação no detalhe da ação. |
| **Corretoras** | Cadastro por CNPJ, consulta cadastral, validação de endereço e consulta por ID ou CNPJ. |
| **Carteiras** | Criação, consulta, renomeação e exclusão de carteiras sem operações, snapshots ou histórico de custódia/estorno. Seleção de carteira compartilhada entre telas. |
| **Custódia interna** | Transferência entre corretoras existentes, atribuição do grupo sem corretora, histórico com filtros/detalhe e estorno retroativo auditável no detalhe da Carteira. |
| **Compras e vendas** | Registro e consulta de operações, corretora opcional, prévia histórica de compra e sugestão de preço de venda, ambas editáveis. |
| **Posições e resultados** | Quantidade atual, preço médio, custo, cotação persistida, valor atual, resultados realizados e não realizados e rentabilidade. |
| **Dashboard** | Resumo por moeda, histórico patrimonial, distribuição da carteira, desempenho por ativo com resultado não realizado e rentabilidade complementar, e resultados realizados individuais. Registro de operação em diálogo contextual. Posições detalhadas na Carteira. |
| **Evolução patrimonial** | Criação manual de snapshots e visualização das observações históricas por moeda. |

**Atualizar dados** relê os indicadores persistidos. **Atualizar cotações** permite ao `ADMIN` consultar os provedores para os ativos das posições abertas, com resultado por ativo e preservação da última cotação válida em caso de falha. A cotação individual também pode ser atualizada pelo `ADMIN` no detalhe da ação. Preços de operações e snapshots ficam preservados.

## Autenticação e perfis

O login usa JWT em cookie HttpOnly e proteção CSRF para mutações. O logout revoga a sessão. Os dados financeiros são compartilhados entre usuários autorizados.

| Perfil | Acesso |
| --- | --- |
| `USER` | Consulta carteiras, ativos, corretoras, operações, custódia e indicadores. |
| `ADMIN` | Também executa os comandos autorizados e administra usuários, incluindo cadastro, mudança de perfil ou situação e emissão de códigos para definição e redefinição de senha. |

O primeiro ADMIN é criado pelo bootstrap descrito no guia. A homologação de autenticação incluiu HTTPS local e PostgreSQL descartável. [Guia de autenticação](docs/AUTENTICACAO.md)

## Tecnologias e ferramentas

| Camada | Tecnologias utilizadas |
| --- | --- |
| **Backend** | Java 17, Spring Boot 4.1.0, Spring MVC, Spring Security, Bean Validation, Spring Data JPA, RestClient e Maven Wrapper. |
| **Frontend** | Angular 22.1.4, TypeScript, Angular Material/CDK, RxJS, componentes standalone e SCSS. |
| **Banco de dados** | PostgreSQL, Liquibase para migrations e H2 exclusivamente nos testes. |
| **Testes e API** | JUnit, Mockito, testes Spring, Vitest/jsdom, springdoc/OpenAPI, Swagger UI e coleção Postman. |
| **Infraestrutura e desenvolvimento** | Docker, Docker Compose, Nginx, Git, OpenSpec e Graphify. |

## Arquitetura do projeto

```mermaid
flowchart TD
    A[Frontend Angular] -->|HTTP de mesma origem /api| B[API REST Spring Boot e Spring Security]
    B --> C[Serviços e regras de negócio]
    C --> D[Repositories / JPA]
    D --> E[(PostgreSQL)]
    L[Liquibase] --> E
    C --> F[Providers e adapters]
    F --> G[BRAPI]
    F --> H[Alpha Vantage]
    F --> I[BrasilAPI]
    F --> J[ViaCEP]
```

O frontend apresenta os valores calculados pelo backend. Campos financeiros usam leitura JSON lossless e formatação decimal para evitar perda de precisão; as aproximações usadas para desenhar gráficos não substituem os valores autoritativos. A interface inclui navegação responsiva, feedback contextual e recursos de teclado e acessibilidade.

```text
src/main/java/com/projeto/  API, serviços, entidades, persistência e integrações
src/main/resources/        configuração Spring e migrations Liquibase
src/test/                  testes backend e configuração H2
frontend/src/app/          core, layout, shared e features
docs/                     PRD, coleção Postman e imagens
openspec/                  especificações e histórico de alterações
```

## Como executar em desenvolvimento

Para executar a aplicação autenticada em desenvolvimento, siga a opção **Sem Docker**, que usa o proxy Angular e a exceção HTTP direta em loopback. Para usar a instância Docker já preparada para a apresentação, siga o [roteiro operacional da demonstração](docs/APRESENTACAO-DOCKER.md#roteiro-da-apresentação).

### Com Docker Compose

**Composição legada de desenvolvimento.** Os comandos abaixo documentam a configuração HTTP do `compose.yaml`. Ela não injeta `AUTH_JWT_SECRET` nem `AUTH_RESET_SECRET`, exigidos na inicialização web do backend atual. O uso autenticado dessa composição exigiria configuração adicional das chaves e do transporte. Para desenvolvimento local autenticado, siga **Sem Docker**. A composição operacional homologada em HTTPS tem configuração própria em `compose.operacional.yaml` e no [guia HTTPS](docs/OPERACIONAL-HTTPS.md). Mantenha as composições separadas, preserve as proteções Secure e CSRF, as origens permitidas e a validação de cabeçalhos. Reserve o volume PostgreSQL persistente aos dados do ambiente.

Requer Docker Engine/Desktop com Compose e containers Linux; no ambiente Windows homologado, utiliza WSL2. A primeira construção requer acesso aos repositórios de imagens e dependências. Não exige Java ou Node instalados no host.

Na raiz, em PowerShell:

```powershell
# Execute a cópia somente se ainda não tiver um .env local
Copy-Item .env.example .env
# Edite .env: substitua POSTGRES_PASSWORD e preencha as chaves dos provedores
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

O [.env.example](.env.example) contém apenas marcadores de configuração. Não versione `.env`, senhas ou chaves. Os fluxos de mercado precisam de `BRAPI_API_KEY` e `ALPHA_VANTAGE_API_KEY`; sem elas, as respectivas consultas falham explicitamente.

| Serviço | Porta padrão publicada | Acesso |
| --- | --- | --- |
| Frontend | 4200 → 80 | `http://localhost:4200` |
| Backend | 8080 → 8080 | `http://localhost:8080` |
| PostgreSQL | 5432 → 5432 | Banco usado pelo backend |

O [Compose](compose.yaml) usa PostgreSQL 17 Alpine e o volume `postgres_data`. O backend aguarda o healthcheck `pg_isready` do banco e aplica Liquibase ao iniciar; não há healthcheck próprio de backend/frontend no Compose atual. O backend é construído com Maven/Temurin 17 e executa em JRE com usuário não root. O frontend é construído com Node 22 e servido por Nginx.

O [Nginx](frontend/nginx.conf) encaminha `/api/` para o backend e trata as rotas Angular. Os Dockerfiles são multi-stage; o build Docker do backend não executa a suíte de testes.

```powershell
docker compose logs -f backend
docker compose logs -f postgres
docker compose down
```

`down` preserva o volume. `docker compose down -v` remove também os dados. Para conferir persistência, pare sem `-v`, suba novamente e consulte os registros.

### Configuração do ambiente

| Variáveis | Finalidade |
| --- | --- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Banco e credenciais utilizados pelo Compose. |
| `POSTGRES_PORT`, `BACKEND_PORT`, `FRONTEND_PORT` | Portas publicadas no host. |
| `SPRING_PROFILES_ACTIVE` | Profile Spring; `dev` na execução PostgreSQL documentada. |
| `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD` | Conexão local; no Compose são montadas a partir da configuração PostgreSQL. |
| `BRAPI_API_KEY`, `ALPHA_VANTAGE_API_KEY` | Credenciais das consultas de mercado, somente no backend. |
| `BRASIL_API_BASE_URL`, `VIA_CEP_BASE_URL`, `BRAPI_BASE_URL`, `ALPHA_VANTAGE_BASE_URL` | Endereços dos provedores; padrões apontam para os serviços oficiais. |
| `BRASIL_API_CONNECT_TIMEOUT`, `VIA_CEP_CONNECT_TIMEOUT`, `BRAPI_CONNECT_TIMEOUT`, `ALPHA_VANTAGE_CONNECT_TIMEOUT` | Timeout de conexão; padrão de `2s` por integração. |
| `BRASIL_API_READ_TIMEOUT`, `VIA_CEP_READ_TIMEOUT`, `BRAPI_READ_TIMEOUT`, `ALPHA_VANTAGE_READ_TIMEOUT` | Timeout de leitura; padrão de `5s` por integração. |
| `ALPHA_VANTAGE_QUOTE_REUSE_INTERVAL`, `ALPHA_VANTAGE_REFRESH_COOLDOWN` | Reuso/cooldown da atualização EUA; padrão de `15m` cada. |
| `ALPHA_VANTAGE_REGISTRATION_INTERVAL_MS` | Intervalo positivo do cadastro EUA; padrão de `1100` ms no backend. |

**Particularidade atual:** `ALPHA_VANTAGE_REGISTRATION_INTERVAL_MS` é suportada pelo backend, mas não consta no `.env.example` nem é repassada pelo Compose. O container usa o padrão de 1100 ms; apenas adicionar essa variável ao `.env` não altera seu comportamento.

Consulte [application.properties](src/main/resources/application.properties) e [application-dev.properties](src/main/resources/application-dev.properties). Na execução local, o Spring não carrega `.env` automaticamente: configure as variáveis no ambiente do processo.

### Sem Docker

Pré-requisitos: JDK 17 com `JAVA_HOME`, PostgreSQL com banco criado e permissões para migrations, Node `^22.22.3 || ^24.15.0 || ^26.0.0` e npm 11.17.0. Não é necessária Angular CLI global.

Na raiz, substitua os marcadores abaixo localmente:

```powershell
$env:SPRING_PROFILES_ACTIVE = "dev"
$env:SPRING_DATASOURCE_URL = "jdbc:postgresql://localhost:5432/gestaoacoesdb"
$env:SPRING_DATASOURCE_USERNAME = "<usuario-local>"
$env:SPRING_DATASOURCE_PASSWORD = "<senha-local>"
$env:AUTH_JWT_SECRET = "<chave-Base64-aleatoria-de-pelo-menos-32-bytes>"
$env:AUTH_RESET_SECRET = "<outra-chave-Base64-independente-de-pelo-menos-32-bytes>"
$env:BRAPI_API_KEY = "<chave-brapi>"
$env:ALPHA_VANTAGE_API_KEY = "<chave-alpha-vantage>"
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.address=127.0.0.1 --auth.allow-local-http=true"
```

Em outro terminal:

```powershell
cd frontend
npm ci
npm start
```

Em Linux/macOS, use `./mvnw` e exporte as variáveis com a sintaxe do shell. Maven e frontend têm builds independentes. O [proxy de desenvolvimento](frontend/proxy.conf.json) remove `/api` e encaminha ao backend em `localhost:8080`. O build frontend gera `frontend/dist/frontend/browser/`; fora do Docker, a hospedagem precisa fornecer proxy e fallback de rotas equivalentes.

O [changelog Liquibase](src/main/resources/db/changelog/db.changelog-master.yaml) inclui **nove arquivos de migration (001–009), com dez changeSets**. Além das estruturas financeiras existentes, a 009 acrescenta usuários, sessões, autorizações, contadores, singleton e auditoria de segurança. Foi validada em H2 e PostgreSQL 17.11 exclusivamente descartáveis, incluindo instalação/upgrade e concorrência de autenticação em 10.4; evidências em openspec/changes/archive/2026-11-02-adicionar-autenticacao-e-gestao-de-usuarios/homologacao-postgresql.md. Isso não autoriza migrations em outro banco. Hibernate valida o schema (`ddl-auto=validate` no profile `dev`). H2 não é fallback da aplicação normal. Não usar banco persistente para teste de migration nem executar rollback destrutivo da 009. Bancos legados criados fora do changelog precisam de reconciliação; não há baseline automático documentado.

### Primeiro uso e API

Os marcadores do exemplo não são segredos utilizáveis: substituí-los somente no ambiente do processo, sem salvar/exportar valores. A exceção HTTP acima é exclusivamente dev/loopback e não configura produção ou acesso entre containers. Use datasource explicitamente autorizado e isolado para validação. Antes do primeiro acesso, um operador autorizado inicializa o ADMIN pelo comando one-shot descrito no [guia](docs/AUTENTICACAO.md); o modo normal não cria usuário automático. Efetue login; somente ADMIN pode executar os cadastros abaixo. Contas novas definem a própria senha pelo código inicial recebido do administrador.

Crie e selecione uma carteira, cadastre ações, opcionalmente cadastre uma corretora e registre uma COMPRA. Depois consulte posições, registre vendas compatíveis com o saldo e gere snapshots no dashboard para formar o histórico patrimonial.

Com o backend ativo:

- Swagger UI: `http://localhost:8080/swagger-ui.html`.
- OpenAPI: `http://localhost:8080/v3/api-docs` e `http://localhost:8080/v3/api-docs.yaml`.
- [Coleção Postman](docs/api/gestao-acoes.postman_collection.json): exemplos de cadastro, consulta, indicadores e erros, com captura de IDs.

<details>
<summary>Endpoints e cuidados com a coleção Postman</summary>

| Domínio | Endpoints de negócio |
| --- | --- |
| Corretoras | `POST/GET /corretoras`, `GET /corretoras/{id}`, `GET /corretoras/por-cnpj` |
| Ações | `POST/GET /acoes`, `GET /acoes/{id}`, `GET /acoes/por-ticker`, `PATCH /acoes/{id}/cotacao` |
| Carteiras | `POST/GET /carteiras`, `GET/PATCH/DELETE /carteiras/{id}`, `POST /carteiras/{carteiraId}/atualizacoes-cotacoes` (ADMIN, sem corpo) |
| Operações | `POST/GET /operacoes`, `GET /operacoes/{id}`, `GET /operacoes/previa-compra`, `GET /carteiras/{carteiraId}/operacoes`, `GET /carteiras/{carteiraId}/operacoes/sugestao-preco-venda` |
| Custódia | `POST/GET /carteiras/{carteiraId}/movimentacoes-custodia`, `GET /carteiras/{carteiraId}/movimentacoes-custodia/{movimentacaoId}`, `POST /carteiras/{carteiraId}/movimentacoes-custodia/{movimentacaoId}/estornos` |
| Indicadores | `GET /carteiras/{carteiraId}/posicoes`, `/resultados-realizados`, `/patrimonio`, `/resumo`, `/evolucao-patrimonial`; `POST /carteiras/{carteiraId}/snapshots` |

Prévia e sugestão recebem `ticker`, `mercado` e `dataOperacao`. Não há GET individual de snapshot, apesar do `Location` de criação; a consulta disponível é a evolução patrimonial.

A coleção usa a URL direta do backend, sem `/api`. Ajuste `baseUrl`, CNPJ e data da operação. O fluxo padrão usa PETR4/BRASIL e há alternativa AAPL/EUA. Crie carteira e ação antes de operar; IDs são capturados após sucesso, mas cadastro duplicado não recupera ID automaticamente. `corretoraOperacaoId` pode permanecer `null` ou receber um ID numérico existente.

Execute COMPRA antes de VENDA; os exemplos compram 10 e vendem 5. A exclusão usa `carteiraDescartavelId`, de uma carteira criada vazia para esse fim. A coleção cria dados, consome cotas e executa exclusão real: não é idempotente. Uma prévia indisponível não impede o POST com preço manual válido.

Na pasta Custódia da coleção, configure `corretoraOrigemId`, `corretoraDestinoId` e `dataEfetivaCustodia`. Transferência exige compra/saldo na origem; atribuição exige compra sem corretora. Use massa descartável e quantidades compatíveis: os exemplos não formam um roteiro que possa ser repetido indiscriminadamente. `movimentacaoCustodiaId` é ID de original; `estornoCustodiaId` é separado. As respostas salvas são exemplos documentais, não evidências de execução. Quantidade de entrada admite número JSON ou string decimal (exemplos usam string); resposta é numérica, e clientes devem fazer parsing sem perda de precisão. A âncora e as frações são calculadas pelo servidor; os componentes da fração são strings de até 512 dígitos.

Erros seguem `timeStamp`, `status`, `error`, `message`, `path`, `code` e `details`. Incluem validação, ausência, conflitos, histórico indisponível, limites e falhas externas; consulte o OpenAPI para os códigos de cada endpoint.

Custódia usa 400 para estrutura/data futura, 404 para referências/contexto e 409 para saldo, histórico, limite, duplicidade, integridade ou concorrência reconhecida. `POSICAO_CUSTODIA_INDISPONIVEL` pode trazer a causa em `details.motivo`; não substituir esse código pelo motivo. Não há retry automático de escrita nem idempotency key.

Na exclusão de carteira, operações financeiras precedem snapshots, que precedem histórico de custódia/estorno: códigos `CARTEIRA_POSSUI_OPERACOES`, `CARTEIRA_POSSUI_SNAPSHOTS` e `CARTEIRA_POSSUI_MOVIMENTACOES_CUSTODIA`, respectivamente. Uma original estornada continua sendo histórico e não libera exclusão. A descrição atual do DELETE no OpenAPI ainda omite o código referente à custódia. A regra descrita aqui reflete a validação do serviço.

</details>

### Deploy coordenado e rollback

Backend e Angular devem ser entregues de forma coordenada: `primeiroDeficit` agora distingue eventos FINANCEIRO/CUSTODIA, e novas vendas validam saldo local mesmo sem movimentações de custódia. Planeje backup recuperável do banco e confira a versão do changelog antes de uma implantação autorizada; Liquibase aplica o schema aditivo e Hibernate o valida. As homologações PostgreSQL anteriores não autorizam, por si só, aplicação em outro banco. A coleção Postman não é um script de deploy.

Se houver retorno a backend incompatível com custódia, suspenda as escritas até restaurar uma versão compatível. Preserve as tabelas, originais, estornos e registros Liquibase; não executar drop, limpar auditoria ou marcar reversões fictícias. O rollback estrutural de ambos os changeSets 008 é bloqueado explicitamente para preservar auditoria/integridade e exige plano separado e autorização. Não há deploy automatizado ou comando de rollback destrutivo suportado.

## Testes e qualidade

O backend tem testes de regras financeiras, REST/OpenAPI, persistência, integridade, concorrência e integrações simuladas. O frontend tem testes de componentes, serviços, rotas, precisão decimal e gráficos. Os portões de JaCoCo e Vitest exigem no mínimo **80% de linhas e 80% de ramos** por projeto.

O workflow **Testes e cobertura** passou no [PR #33](https://github.com/JubsJB/GestaoAcoes/actions/runs/44832753301) e no [push pós-merge da main](https://github.com/JubsJB/GestaoAcoes/actions/runs/44835729766). Em cada execução, o backend teve **2.476 aprovados e 207 ignorados**, sem falhas ou erros, e o frontend teve **1.171 aprovados**. Os resultados locais, remotos e de homologação têm escopos próprios. [Guia de testes, cobertura e TDD](docs/validacoes-automatizadas.md)

<details>
<summary>Comandos locais e verificações direcionadas</summary>

```powershell
# Raiz: suíte backend e empacotamento
.\mvnw.cmd verify
# Exemplo focado
.\mvnw.cmd "-Dtest=OpenApiDocumentationTest" test

# Dentro de frontend/: suíte com no máximo dois workers
$env:VITEST_MAX_WORKERS = "2"
$env:NG_BUILD_MAX_WORKERS = "2"
npm test -- --watch=false
npm run test:coverage
npm run build -- --configuration production

# Raiz, com OpenSpec instalado
openspec validate --all --strict
git diff --check
```

- **Histórico de operações, 20/11.** 46 testes direcionados, build de produção e conferência das duas telas no Chrome isolado. A evidência cobre os dois históricos. O escopo integral da tarefa 6.5 permanece aberto. [Registro no OpenSpec](openspec/changes/modernizar-identidade-visual-e-experiencia-frontend/tasks.md#6-carteiras-ativos-corretoras-e-operações)
- **Commit operacional, 20/11.** 62 testes Java e 42 testes Node direcionados aprovados em isolamento, com seis configurações Compose renderizadas com valores fictícios. [Ensaio autenticado](openspec/changes/apresentar-em-http-loopback/tasks.md#ensaio-autenticado-de-20112026)

O build de produção valida a compilação e os templates do Angular. Há avisos conhecidos de budget do bundle inicial e do estilo da evolução. O CI publica relatórios de testes e cobertura.

</details>

## Documentação técnica

- [PRD](docs/PRD.md) e [especificações OpenSpec](openspec/specs) para requisitos, regras financeiras e contratos.
- [Guia do frontend](frontend/README.md) e [guia de autenticação](docs/AUTENTICACAO.md) para execução, perfis e integração.
- [Coleção Postman](docs/api/gestao-acoes.postman_collection.json) para exemplos de API. O Swagger está disponível com a aplicação em execução, conforme o guia de autenticação.
- [Roteiro da apresentação](docs/APRESENTACAO-DOCKER.md), [homologação HTTPS](docs/OPERACIONAL-HTTPS.md) e [dados fictícios offline](docs/DADOS-DEMONSTRACAO-OFFLINE.md) para operação e evidências.
- [Guia de validações](docs/validacoes-automatizadas.md) e [GitHub Actions](https://github.com/JubsJB/GestaoAcoes/actions/workflows/coverage.yml) para cobertura e histórico do CI.

## Telas e fluxos de consulta

As capturas ilustram a interface com conjuntos de dados diferentes dos usados na instância Docker preparada para a apresentação. Nomes, contagens e valores podem variar. O [roteiro da apresentação](docs/APRESENTACAO-DOCKER.md) reúne as evidências e a configuração do ambiente ensaiado.

<details>
<summary>Ver telas e fluxos da aplicação</summary>

### Dashboard

Resumo da carteira em BRL e USD, com patrimônio e resultado não realizado em destaque, custo e rentabilidade complementares, seguido por histórico patrimonial, distribuição, desempenho e resultados realizados.

![Dashboard com patrimônio, resultados e rentabilidade separados em BRL e USD](docs/img/dashboard.png)

### Análise por ativo

Distribuição da carteira por ativo e moeda, seguida por desempenho com resultado não realizado monetário e rentabilidade percentual complementar na mesma leitura por ativo. O comparativo independente Custo × Valor atual e o gráfico percentual separado foram removidos do Dashboard.

[Ver captura da distribuição da carteira e do desempenho por ativo](docs/img/dashboard-analise-por-ativo.png).

### Distribuição de posição por corretora

No detalhe da Carteira, em **Posições abertas**, cada ativo possui uma seção expansível com nomes das corretoras e quantidades líquidas derivadas das operações financeiras e movimentações efetivas de custódia. Operações sem corretora são agrupadas em **Sem corretora informada**. A distribuição é informativa: não comprova custódia externa nem executa transferências junto às instituições ou conciliação com extratos.

O replay cronológico preserva quantidades decimais exatas, saldos negativos e o primeiro déficit histórico, mesmo após regularização. Agrupamentos zerados não geram linhas quantitativas, mas seus avisos históricos permanecem identificáveis. A reconciliação compara todos os saldos, inclusive negativos, com a posição consolidada do mesmo conjunto consistente de operações; divergências são apresentadas sem correção automática.

Consulta: `GET /carteiras/{carteiraId}/posicoes/distribuicao-corretoras`. Retorna somente posições consolidadas abertas; carteira sem posições retorna coleção vazia, e carteira inexistente retorna 404. O endpoint é separado do contrato atual de posições. Corretora continua opcional; novas vendas também validam saldo local e histórico, sem mudar fórmulas consolidadas. Falhas do painel não ocultam a tabela consolidada. `primeiroDeficit` identifica `dominio` FINANCEIRO/CUSTODIA, `id`, `natureza`, `dataEfetiva`, `posicaoCronologica` e `saldoAposEvento`; a posição usa `ordemNoDia` no financeiro ou âncora/fração textual na custódia.

### Movimentações de custódia

No detalhe da Carteira, **Movimentar custódia** registra TRANSFERENCIA entre corretoras distintas ou ATRIBUICAO do grupo **Sem corretora informada** para uma corretora existente. A carteira vem do contexto; informe ação, natureza, corretoras aplicáveis, quantidade e data efetiva. O saldo auxiliar é atual e não garante disponibilidade na data retroativa: o backend valida todo o histórico, inclusive eventos posteriores.

O histórico de custódia é separado do financeiro e permite filtros por natureza/situação. Cada original tem identidade `(MOVIMENTACAO,id)` e situação ATIVA/ESTORNADA; o registro de estorno tem identidade `(ESTORNO,id)`, vínculo com a original e situação nula. O detalhe é sempre o da original. **Estornar** exige confirmação e aceita motivo opcional de até 1.000 caracteres; neutraliza o efeito desde a posição original, preserva auditoria e pode ser rejeitado por dependências posteriores. Não cria transferência inversa.

Custódia não altera a compra, quantidade consolidada, preço médio, custo, resultados, rentabilidade ou patrimônio para as mesmas operações/cotações, nem cria snapshot automaticamente. Não há edição/exclusão de movimentações, endpoint individual de estorno, transferência entre carteiras ou integração institucional. Após POST confirmado, histórico e distribuição são recarregados independentemente; falha de leitura mantém a confirmação e oferece retry somente do GET afetado.

### Registro de operações

Compras e vendas recebem ativo, data, quantidade e preço unitário, com corretora opcional. Na compra, a prévia histórica pode preencher uma sugestão de preço que permanece editável.

O formulário identifica a carteira no cabeçalho, tanto na página quanto no diálogo. A tela **Operações** mostra compras e vendas em ordem cronológica e permite abrir o detalhe de cada registro.

![Histórico de compras e vendas com preços, quantidades e corretoras](docs/img/operacoes.png)

[Captura histórica do formulário de compra](docs/img/operacao-compra.png).

### Detalhes da carteira

Consulta das posições abertas e do histórico da carteira selecionada. O histórico usa a mesma coleção da página Operações, com tabela em desktop, cartões em telas estreitas e retorno à tela de origem pelo detalhe da operação.

![Detalhe da carteira com identificação e tabela de posições abertas](docs/img/carteira-detalhes.png)

### Ações

Consulta dos ativos cadastrados, identificados por ticker, mercado e moeda, com suas cotações persistidas.

[Ver captura da consulta e da listagem de ações](docs/img/acoes.png).

### Usuários

A área administrativa mostra as contas cadastradas, os perfis, a situação da conta e o estado da definição de senha.

![Tela de administração com perfis ADMIN e USER e situação das contas](docs/img/usuarios.png)

### Evolução patrimonial

Acompanhamento do patrimônio por moeda a partir de snapshots registrados manualmente. Consultar o gráfico não cria observações nem reconstrói o passado.

![Histórico do patrimônio com gráficos e registros separados em BRL e USD](docs/img/evolucao-patrimonial.png)

</details>

## Regras financeiras

Os cálculos oficiais ficam no backend e utilizam `BigDecimal`, com precisão e arredondamento definidos nas regras do projeto.

| Conceito | Comportamento implementado |
| --- | --- |
| **Compra e preço médio** | A compra aumenta quantidade e custo. `Novo preço médio = (custo anterior + quantidade comprada × preço de compra) / nova quantidade`. |
| **Venda parcial** | Reduz quantidade e custo proporcionalmente, preservando o preço médio unitário remanescente. |
| **Venda total** | Zera quantidade, custo e preço médio. Uma nova compra inicia novamente a formação da posição. |
| **Resultado realizado** | `(Preço de venda − preço médio anterior) × quantidade vendida`. Permanece separado do custo das ações restantes. |
| **Valor atual** | `Quantidade aberta × cotação persistida`. |
| **Resultado não realizado** | `Valor atual − custo da posição`. |
| **Rentabilidade** | `Resultado não realizado / custo positivo × 100`. |
| **Patrimônio** | Soma do valor atual das posições abertas, separada por moeda; não representa saldo em dinheiro de uma conta de investimentos. |

- Venda acima da quantidade cronologicamente disponível é rejeitada, inclusive se uma inserção retroativa invalidar operações posteriores.
- Novas vendas exigem saldo na corretora informada ou no grupo sem corretora; saldo de outro grupo não pode financiá-las. Compras/vendas retroativas também preservam custódias ativas e não criam, agravam ou prolongam déficits históricos. Negativos locais legados continuam consultáveis, sem liberar novas escritas inválidas.
- O processamento respeita `dataOperacao` e `ordemNoDia`. A ordem no dia e o `valorTotal` são gerados pelo backend.
- Quantidade e preço devem ser positivos e representáveis com até 13 dígitos inteiros e seis casas decimais. Ações brasileiras exigem quantidade inteira; datas futuras não são aceitas.
- BRL e USD não são somados em um total convertido. A cotação mais recente pode estar defasada e não modifica os preços das operações já registradas.

**Preço da operação:** o formulário de COMPRA consulta o fechamento bruto da data exata como sugestão inicial, sem substituir por pregão vizinho ou preço ajustado. A VENDA pode sugerir o preço da última compra aplicável na carteira. O usuário pode editar o valor; `POST /operacoes` exige e utiliza o preço final informado, sem nova consulta histórica. Uma falha na prévia não impede o registro com preço válido preenchido manualmente.

## Integrações externas

### BRAPI

A [BRAPI](https://brapi.dev/) valida e fornece cotações de ações brasileiras por `/api/quote/{ticker}`. A prévia de compra utiliza `/api/v2/stocks/historical`, com intervalo diário e a data solicitada.

### Alpha Vantage

A [Alpha Vantage](https://www.alphavantage.co/) fornece dados de ações americanas. O cadastro bem-sucedido realiza `SYMBOL_SEARCH` e `GLOBAL_QUOTE`, com intervalo configurável de **1100 ms** por padrão entre as duas chamadas, sem retry automático ou terceira consulta.

A atualização de uma ação já cadastrada usa `GLOBAL_QUOTE`, com reutilização de cotação e cooldown de 15 minutos por padrão. Essa política pertence à atualização, não ao cadastro nem à prévia histórica. Durante o cooldown, uma falha anterior também pode ser reapresentada sem nova chamada; a coordenação de tentativas é local à instância.

A prévia de COMPRA EUA utiliza `TIME_SERIES_DAILY` em modo `compact`, com cobertura histórica limitada e fechamento da data exata.

### BrasilAPI

A [BrasilAPI](https://brasilapi.com.br/) fornece dados cadastrais pelo CNPJ no cadastro da corretora, via `/api/cnpj/v1/{cnpj}`. CNPJ duplicado é rejeitado; situação cadastral não ativa exige confirmação explícita. A consulta interna por CNPJ procura uma corretora já cadastrada.

### ViaCEP

O [ViaCEP](https://viacep.com.br/) valida o CEP obtido no cadastro da corretora e fornece os dados de endereço, via `/ws/{cep}/json/`.

As integrações ficam isoladas em adapters no backend. BRAPI usa Bearer token e Alpha Vantage recebe a chave na consulta; nenhuma chave é enviada ao frontend. BrasilAPI e ViaCEP não exigem chave na configuração atual. Timeouts, limites de requisição e respostas inválidas são tratados explicitamente. Cotas e cobertura dependem do provedor; não há garantia de cotação em tempo real ou polling automático.

## Limitações e pendências

A demonstração foi ensaiada localmente. A implantação em produção permanece fora do escopo da entrega. As [tarefas ativas do OpenSpec](openspec/changes) registram o trabalho restante de modernização visual, validação de transportes e carga do catálogo fictício.

Não há envio de ordens, importação automática de negociações, impostos, taxas, dividendos ou eventos corporativos. Não há edição/exclusão de operações nem exclusão de ações/corretoras na API. Listagens e evolução não possuem paginação; snapshots são manuais. Carteiras não são isoladas por proprietário; não há cadastro público, refresh token, recuperação por e-mail ou senha escolhida por ADMIN. O cadastro de corretora valida dados cadastrais e endereço, sem comprovar autorização regulatória para atuação financeira.

A rotação da credencial PostgreSQL exposta historicamente segue sem comprovação. [Registro operacional](docs/APRESENTACAO-DOCKER.md#escopo-e-autorizações)

## Melhorias futuras

As melhorias abaixo permanecem planejadas.

### Ações

- Substituir os grandes filtros de ticker/mercado por filtros na tabela **Ações cadastradas**, pelas colunas Ativo e Mercado/Moeda, preservando “Cadastrar nova ação”.
- Adicionar atualização de cotações de todas as ações, respeitando os limites dos provedores.
- Incluir ícones/logotipos dos ativos nas tabelas, com referência visual semelhante à utilizada pelo Investidor10, sem integração definida.
- Abrir detalhes da ação em modal, em vez de navegar para outra tela.

### Corretoras

- Substituir o filtro amplo de CNPJ por filtros de Instituição e Localidade na tabela.
- Preservar o cadastro em modal e levar “Ver detalhes” para modal.
- Definir validação que restrinja o cadastro a instituições compatíveis com corretoras/investimentos e explique a rejeição das demais. Isso depende de fonte de dados e regra de classificação adequadas; a validação atual de CNPJ não determina essa elegibilidade nem identifica com precisão categorias comerciais.

### Carteiras

- Compactar o detalhe, removendo o bloco “Identificação” e preservando as informações relevantes.
- No **Histórico de operações**, adicionar filtros por Ativo, Tipo e Corretora; remover a coluna Carteira e o título/coluna genérica “Ações”, quando aplicável; incluir logotipos e padronizar a apresentação com **Posições abertas**. A coleção atual já oferece “Ver detalhes”.
- Em **Posições abertas**, adicionar logotipos e filtros por Ativo, Resultado não realizado e Rentabilidade, com opções Positivo, Negativo e Neutro para os dois indicadores.

### Dashboard

- Adicionar filtros por ativo, resultado não realizado e rentabilidade nas posições abertas.
- Validar e aprimorar a experiência de “Atualizar dados”, preservando a distinção entre recarregar indicadores e consultar cotações.

### Novos indicadores financeiros

- Definir e implementar **prazo médio por corretora**.
- Avaliar indicadores de concentração, movimentação e desempenho. As fórmulas e regras ainda serão especificadas.

### Expansão para outros tipos de investimentos

- Planejar suporte a criptomoedas e avaliar FIIs, ETFs, renda fixa e outras categorias.
- Definir regras próprias e provedores adequados para cada categoria, sem seleção de APIs nesta etapa.
- Adaptar patrimônio, rentabilidade e demais indicadores às características de cada investimento, preservando o tratamento adequado das moedas.

### Usuários e segurança

- Definir permissões mais granulares por funcionalidade.
- Avaliar a criação de perfis adicionais.
- Definir regras de negócio para associar carteiras e operações a usuários e isolar seus dados.
- Ampliar a auditoria de ações administrativas, com consulta dos registros e revisão dos eventos que precisam ser cobertos. O backend já registra eventos da gestão de usuários.

### Interface e experiência do usuário

- Evoluir a identidade visual e manter a consistência dos componentes.
- Implementar modo escuro e alternância entre os temas claro e escuro.
- Aprimorar tabelas, filtros, diálogos e responsividade.
- Avaliar opções de personalização e organização dos dashboards.

## 👩‍💻 Autora

Desenvolvido por **Julia** — [JubsJB no GitHub](https://github.com/JubsJB).
