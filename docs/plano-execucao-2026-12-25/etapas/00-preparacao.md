# Preparação — E001 a E005

> Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`. Estas cinco etapas só leem; nenhuma altera código, banco ou configuração.

### E001 — Revalidar o HEAD e as fontes do plano

- **Rastreio:** OBS-AG-21, OBS-AG-22 (`docs/agentes/mapa-repo.md` §Onde olhar primeiro; `AGENTS.md` §Onde olhar primeiro)
- **Onda / ordem:** Preparação · primeira etapa · paralelizável com E002
- **Objetivo de negócio:** ninguém executa uma etapa em cima de um fato que já mudou desde 31/12/2026.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o plano foi montado no HEAD `465c9d5` da `main` (12/12/2026). As fontes são 11 documentos escritos entre 03 e 11/2026 que, segundo o próprio `AGENTS.md`, "podem contradizer" o estado real.
- **Escopo — fazer:**
  1. Rodar `git log 465c9d5..origin/main --stat` e listar os arquivos alterados.
  2. Cruzar esses arquivos com a coluna "Arquivos/objetos esperados" das etapas; marcar `🔄 revalidar` no CSV em cada etapa atingida.
  3. Registrar o HEAD novo no cabeçalho do plano.
- **Escopo — NÃO fazer:** não reauditar o sistema; não alterar nenhuma etapa além da marca `🔄 revalidar`.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`, `docs/plano-execucao-2026-12-25/PLANO_200_ETAPAS.md` (cabeçalho).
- **Checklist de conclusão:**
  - [ ] Saída de `git log 465c9d5..origin/main --oneline | wc -l` registrada na etapa
  - [ ] Lista de etapas marcadas `🔄 revalidar` registrada (pode ser vazia)
  - [ ] Cabeçalho do plano mostra o HEAD conferido e a data
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E002
- **Evidência a anexar no fechamento:** saída do `git log`, diff do CSV.
- **Rollback:** reverter a PR de documentação.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E002 — Confirmar acessos e ferramentas dos executores

- **Rastreio:** OBS-AG-08, OBS-AG-16 (`docs/agentes/banco.md` §Edge functions; `docs/agentes/vercel-deploy.md` §Deploy e edge functions)
- **Onda / ordem:** Preparação · sem dependência · paralelizável com E001
- **Objetivo de negócio:** saber, antes de começar, o que o executor consegue de fato ler e publicar, para não parar no meio de uma etapa.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte registra que o deploy de edge functions é manual e que a listagem de deploys do Vercel devolveu `403` na sessão de 08/11/2026. Na montagem deste plano (31/12/2026) não havia conector de leitura do banco do Match: nenhuma consulta ao banco foi feita.
- **Escopo — fazer:**
  1. Testar leitura e escrita no GitHub pelo conector indicado em `AGENTS.md` §Fluxo Git (listar PRs abertas).
  2. Testar leitura do banco (um `SELECT 1`) pelo caminho descrito em `docs/agentes/banco.md`.
  3. Testar leitura de deploys do Vercel e de eventos do Sentry.
  4. Testar listagem de edge functions publicadas.
  5. Registrar, para cada um, "funciona / não funciona + erro exato".
- **Escopo — NÃO fazer:** não criar token, segredo ou conector; não escrever em nenhum serviço; não copiar endereço de conector para o plano.
- **Arquivos/objetos esperados:** nenhum arquivo de código; só o registro nesta etapa.
- **Checklist de conclusão:**
  - [ ] Tabela com 5 linhas (GitHub, banco, Vercel, Sentry, edge functions) e resultado de cada teste
  - [ ] Para cada "não funciona": erro exato copiado e etapas afetadas listadas
  - [ ] Nenhum endereço com credencial aparece no registro (`rg -n "workers.dev/|eyJ" docs/plano-execucao-2026-12-25` → 0 ocorrências)
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E003–E005
- **Evidência a anexar no fechamento:** saída resumida de cada teste.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E003 — Identificar o banco oficial de produção

- **Rastreio:** OBS-AG-10 (`docs/agentes/banco.md` §Banco OFICIAL; `AGENTS.md` §Banco)
- **Onda / ordem:** Preparação · depois de E002 · paralelizável com E004, E005
- **Objetivo de negócio:** garantir que toda mudança de banco deste plano seja aplicada no banco que o sistema realmente usa.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D02 (esta etapa produz o fato que a decisão precisa)
- **Contexto mínimo (da fonte):** a fonte afirma que o banco oficial é o projeto de `supabase/config.toml:1`, hospedado na organização Lovable. Reconferência de 31/12/2026: o check "Supabase Preview" do GitHub falha nos merges da `main` com "Remote migration versions not found in local migrations directory" e aponta para um projeto Supabase diferente; o commit `d545e2cb` (11/08/2026) chama-se "Migração Banco Lovable para Supabase Match - V2"; `test-supabase.mjs` na raiz aponta para esse segundo projeto.
- **Escopo — fazer:**
  1. Ler nas variáveis do deploy de produção o valor de `VITE_SUPABASE_URL` (só o identificador do projeto).
  2. Em cada um dos dois projetos, somente leitura: `select max(version) from supabase_migrations.schema_migrations` e `select count(*) from public.candidatos`.
  3. Registrar qual projeto o front de produção usa e qual recebe dados novos.
- **Escopo — NÃO fazer:** não escrever em nenhum banco; não alterar `supabase/config.toml`; não registrar chaves.
- **Arquivos/objetos esperados:** nenhum arquivo de código.
- **Checklist de conclusão:**
  - [ ] Identificador do projeto usado pelo front de produção registrado
  - [ ] Resultado das duas consultas em cada projeto registrado
  - [ ] Conclusão binária: "um só banco em uso" ou "dois bancos com dados" (neste caso D02 fica obrigatória)
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar as etapas de banco ou mantê-las bloqueadas por D02
- **Evidência a anexar no fechamento:** saída das consultas, sem chaves.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E004 — Confirmar se o GitHub Actions executa

- **Rastreio:** OBS-AG-03, OBS-AG-27 (`docs/agentes/github-ci.md` §A CI está vermelha de forma herdada; `docs/agentes/contexto-autonomo.md` §Quando cada coisa roda)
- **Onda / ordem:** Preparação · depois de E002 · paralelizável com E003, E005
- **Objetivo de negócio:** saber se existe alguma verificação automática protegendo a produção hoje.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma (alimenta D03)
- **Contexto mínimo (da fonte):** a fonte diz que a CI está vermelha por herança e que a causa não foi diagnosticada. Reconferência de 31/12/2026: nos 12 últimos commits da `main` (30/11 a 12/12/2026) o único workflow com execução é "Dependabot Updates"; a PR #151 (28/12/2026) não tem nenhum check; a branch `contexto` está parada no commit `50668ae` (13/11/2026).
- **Escopo — fazer:**
  1. Listar as execuções de workflow da `main` dos últimos 60 dias (nome, evento, conclusão).
  2. Ler em Settings → Actions se a execução está habilitada e com quais permissões.
  3. Registrar a data da última execução de `ci.yml`, `deploy.yml`, `contexto.yml` e `inventario-estado-semanal.yml`.
- **Escopo — NÃO fazer:** não reexecutar, habilitar ou editar workflow (isso é E037–E039).
- **Arquivos/objetos esperados:** nenhum arquivo de código.
- **Checklist de conclusão:**
  - [ ] Data da última execução de cada um dos 4 workflows registrada (ou "nunca")
  - [ ] Estado de Settings → Actions registrado (habilitado / desabilitado / restrito)
  - [ ] Conclusão binária: "Actions executa" ou "Actions não executa desde <data>"
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E037
- **Evidência a anexar no fechamento:** lista de execuções, captura do estado de Settings.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E005 — Confirmar a trilha de deploy e o commit em produção

- **Rastreio:** OBS-AG-16 (`docs/agentes/vercel-deploy.md` §Deploy e edge functions: "Qual das duas serve a produção NÃO FOI VERIFICADO")
- **Onda / ordem:** Preparação · depois de E002 · paralelizável com E003, E004
- **Objetivo de negócio:** saber qual versão do sistema o usuário está usando e por onde uma correção chega até ele.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** coexistem `deploy.yml` (GitHub Actions) e a integração Git do Vercel. Reconferência de 31/12/2026: os merges de 12/12/2026 na `main` não têm resultado do check do Vercel; os últimos deploys registrados no GitHub são de ambiente "Preview".
- **Escopo — fazer:**
  1. No Vercel, ler o deploy de produção atual do projeto `match-v2`: commit, data, origem (CLI/Action ou integração Git).
  2. Fazer uma requisição `GET` à URL de produção registrada no campo `homepage` do repositório e anotar o status HTTP.
  3. Comparar o commit em produção com o HEAD da `main`.
- **Escopo — NÃO fazer:** não promover, reverter nem refazer deploy.
- **Arquivos/objetos esperados:** nenhum arquivo de código.
- **Checklist de conclusão:**
  - [ ] Commit, data e origem do deploy de produção registrados
  - [ ] Status HTTP da URL de produção registrado
  - [ ] Conclusão binária: "produção = HEAD da main" ou "produção está em <commit>, N commits atrás"
  - [ ] Resultado registrado no plano + decisão de fluxo: definir qual evidência de deploy as etapas seguintes devem anexar
- **Evidência a anexar no fechamento:** id do deploy, status HTTP.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
