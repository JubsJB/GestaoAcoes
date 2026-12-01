# Testes e cobertura automatizados

## Execução local

Requer Windows, PowerShell 7.2+, JDK 17 (java e javac no PATH), Node.js
24.19.0 e npm 11.17.0. O Maven Wrapper fornece Maven 3.9.16 e dispensa
instalação global. O primeiro uso pode baixar dependências.

Na raiz do checkout, com as dependências do frontend já instaladas, execute o script de verificação.

```powershell
pwsh -NoProfile -File ./scripts/verify-coverage.ps1
```

Para instalar as dependências, execute o comando abaixo no diretório `frontend/`.

```powershell
npm.cmd ci
```

O script não instala dependências npm nem carrega `.env`. Executa o backend antes
do frontend, independentemente do diretório de onde foi chamado. Usa `mvnw.cmd`
e `npm.cmd`, confere as versões e os limites de cobertura e restaura as variáveis de controle de workers ao terminar.

## Comandos e isolamento

O backend executa `verify` com os argumentos existentes:

```text
-Dtemporal.test.postgresql.url=
-Dtemporal.test.postgresql.enabled=false
-Dbroker.test.postgresql.enabled=false
-Dtemporal.poc.enabled=false
-Djacoco.append=false
```

O script usa arquivos de configuração Maven vazios e exclusivos da execução (`-s` e `-gs`) para evitar
perfis externos do usuário. Configurações não vazias em `.mvn/maven.config` e
`.mvn/jvm.config` são rejeitadas. O script também rejeita variáveis herdadas de
Spring, banco, perfis, homologação PostgreSQL e injeção de argumentos JVM/Maven.
O script informa os nomes das variáveis conflitantes sem exibir seus valores. Os contextos H2 de custódia mantêm seus perfis próprios.

O JDK usado pelo Wrapper também é conferido, pois `JAVA_HOME` pode divergir do
Java encontrado no PATH. Sandboxes que bloqueiam o attach local da JVM podem
impedir Mockito; nesse caso, registrar a limitação e usar somente um terminal
autorizado, sem desabilitar testes ou suas proteções.

A suíte padrão usa H2 descartável e simula as respostas das integrações.
Os cenários PostgreSQL condicionais e o protótipo temporal exigem homologação separada mediante autorização. Testes unitários dos
adaptadores operacionais de custódia usam transportes simulados e continuam
incluídos, sem iniciar Docker ou conexões PostgreSQL reais.

O frontend executa `npm.cmd run test:coverage`, equivalente a
`ng test --configuration coverage --watch=false`, com `VITEST_MAX_WORKERS=1` e
`NG_BUILD_MAX_WORKERS=2`. Não inicia a aplicação, Docker, PostgreSQL nem chama
Liquibase diretamente. As migrations que fazem parte dos testes usam os contextos
descartáveis existentes. Não são fornecidas credenciais de APIs reais.

## Limites de cobertura e resultados

- Backend: JaCoCo, linhas >=80% e ramos >=80%, separadamente, no BUNDLE Maven.
- Frontend: Angular/Vitest V8, linhas >=80% e ramos >=80%, globalmente.
- Fontes não exercitadas permanecem no denominador conforme as configurações
  existentes. Não há portão por arquivo ou cobertura por diff.

Qualquer comando nativo reprovado tem seu código propagado. Se o backend falhar,
o frontend fica `NAO_EXECUTADO`. Falha de preparação não executa nenhum projeto.
Ausência de relatório obrigatório também reprova. `APROVADO` exige comando
concluído com sucesso e relatórios obrigatórios presentes. Contagens de testes,
falhas, ignorados e percentuais ficam no console e nos relatórios das ferramentas.

Cada chamada cria `target/coverage-verification/<id>/current/`, contendo
`result.json`, `summary.md` e os relatórios novos disponíveis:

| Destino em current | Conteúdo |
| --- | --- |
| `surefire/` | Resultados XML/TXT dos testes backend |
| `jacoco/` | HTML e XML JaCoCo |
| `execution` | Dados JaCoCo da execução |
| `frontend/frontend/` | HTML, LCOV e JSON da cobertura frontend |

Antes dos testes, os relatórios anteriores em `target/surefire-reports`,
`target/site/jacoco`, `target/jacoco.exec` e `frontend/coverage` são movidos intactos
para `<id>/previous/`. Essa pasta nunca é publicada como evidência atual. Caminhos
fora do repositório ou com links de filesystem são rejeitados. Cada relatório
esperado é listado como `DISPONIVEL` ou `AUSENTE`; falhas precoces podem impedir
sua geração. Não execute duas verificações ao mesmo tempo no mesmo checkout.

## GitHub Actions

O workflow `coverage.yml` usa Windows hospedado (`windows-2025`), Temurin 17,
Node.js 24.19.0 e npm 11.17.0. Faz instalação limpa com `npm ci`, usa caches de
dependências Maven/npm e chama o mesmo script sequencial. O workflow roda em pushes e pull requests para `dev` ou `main` e pode ser acionado manualmente.

As evidências atuais são publicadas mesmo quando a verificação falha, com
retenção de 14 dias. Se a preparação impedir a chamada do script, o resumo informa
que os relatórios estão ausentes. O workflow tem apenas `contents: read`, não
recebe credenciais de desenvolvimento, não configura serviços e não faz deploy.

### Execuções da entrega acadêmica

O workflow **Testes e cobertura** concluiu com sucesso nas duas execuções de 20/11/2026.

| Execução | Referência | Evidência |
| --- | --- | --- |
| [PR #33, execução #12](https://github.com/JubsJB/GestaoAcoes/actions/runs/44832753301) | `pull_request`, `dev` → `main`, head do PR `254c8ca` | Artefato `cobertura-44832753301-1` |
| [Pós-merge, execução #13](https://github.com/JubsJB/GestaoAcoes/actions/runs/44835729766) | `push` na `main`, commit `55002d35938bfc30a80d5b14e40b47216b3c3f15` | Artefato `cobertura-44835729766-1` |

Em cada execução remota, o backend registrou **2.683 testes contabilizados, 2.476 aprovados, 207 ignorados, zero falhas e zero erros**. O frontend registrou **1.171 testes aprovados**, com **98,29% de linhas e 92,01% de ramos**. Os dois projetos passaram os portões de linhas e ramos. Os artefatos têm retenção de 14 dias.

Na execução local isolada de **18/11/2026**, o backend registrou as mesmas contagens e obteve **96,25% de linhas e 84,90% de ramos**. O frontend teve **1.171 testes aprovados**, **98,29% de linhas e 92,00% de ramos**. Os percentuais do JaCoCo citados aqui pertencem a essa execução local. [Evidência de 18/11](../openspec/changes/preparar-dados-ficticios-offline/tasks.md#evidências)

## Desenvolvimento orientado por testes

Para mudanças de comportamento, o projeto registra a falha esperada (**RED**), aplica a menor alteração que faz o teste passar (**GREEN**) e então revisa a implementação, com refatoração quando necessária e regressão dos cenários afetados. As evidências são específicas de cada mudança. [Diretrizes de TDD](../AGENTS.md#221-tdd-nas-próximas-implementações) · [Exemplo registrado](../openspec/changes/apresentar-em-http-loopback/tasks.md#evidências-isoladas)

## Limitações e próximos passos

O CI verifica os arquivos presentes no commit avaliado. Os portões de **80% em linhas** e **80% em ramos** são globais e independentes para cada projeto. A suíte padrão usa H2 e simulações. Homologações em PostgreSQL real e verificações manuais têm evidências próprias. A versão corretiva de Java 17 e as imagens do runner podem evoluir. Node e npm estão fixos, e as actions usam tags de versão principal.

Downloads de ferramentas e dependências exigem rede. Novos testes precisam manter o isolamento das integrações simuladas. As verificações de comportamento em PostgreSQL são registradas nas homologações específicas.
Cancelamento forçado pode impedir a finalização e o upload de relatórios.

O workflow reprovado não bloqueia merge sozinho: proteção de branches/checks
obrigatórios depende de configuração remota separadamente autorizada.

## Pre-commit versionado (instalação explícita)

Os arquivos `.githooks/pre-commit`, `scripts/pre-commit.ps1` e
`scripts/install-hooks.ps1` fornecem uma verificação rápida. A instalação é um passo explícito após clonar o repositório.

Requer Git for Windows e PowerShell 7.2+ (`pwsh.exe` ou `pwsh` no PATH). O hook
shell localiza PowerShell, usa caminhos relativos ao repositório e propaga seu
código de saída. Falta de PowerShell retorna 127; erros de validação retornam 1.
Não há instalação automática, alteração de ExecutionPolicy, stash, correção de
arquivos ou modificação do índice.

Quando a instalação for autorizada, executar explicitamente na cópia desejada.

```powershell
pwsh -NoProfile -File ./scripts/install-hooks.ps1
```

O instalador inspeciona `core.hooksPath` de todos os escopos e o diretório de hooks
padrão. Configurações preexistentes ou arquivos diferentes de `*.sample` impedem
a instalação, sem sobrescrita ou encadeamento automático. Uma instalação local
já apontando exclusivamente para `.githooks` é reconhecida sem nova escrita.
O instalador atua na configuração Git local do repositório. Para reverter a instalação, execute o comando abaixo.

```powershell
pwsh -NoProfile -File ./scripts/install-hooks.ps1 -Uninstall
```

A reversão só remove a chave local se ela corresponder exclusivamente a
`.githooks`. Os arquivos são preservados e o Git volta a usar a configuração herdada.

O pre-commit executa `git diff --cached --check` e analisa os blobs do índice,
incluindo nomes com espaços, sem consultar o conteúdo correspondente no diretório de trabalho. Verifica arquivos adicionados, modificados, copiados ou com tipo alterado. Renomeações são tratadas como adição e remoção.

- `.json`: JSON estrito; `tsconfig.json`, `tsconfig.*.json` e `.jsonc`: comentários e vírgulas finais
  permitidos, respeitando o formato JSONC já utilizado pelo TypeScript;
- `.xml`: XML bem formado, com DTD proibido e resolução externa desativada;
- `.ps1`: somente análise sintática PowerShell, sem executar o conteúdo.

Os validadores são integrados ao PowerShell/.NET; não precisam de npm, Java,
Python ou serviços externos. Mensagens identificam arquivo e motivo da falha.
YAML, schemas JSON/XML e semântica dos scripts não são validados por esse hook.
Arquivos não alterados no índice não são revalidados; arquivos não rastreados
precisam ser preparados explicitamente para participar da verificação.

Testes e cobertura completos permanecem no script `verify-coverage.ps1` e no CI.
Se a política local impedir a execução do PowerShell, o hook interrompe a operação com erro e preserva a política.
O fluxo foi validado com Git for Windows. As permissões de execução do hook em sistemas Unix exigem validação separada.
