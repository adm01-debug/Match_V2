# Onda 8 — E184 a E190

> Objetivo da onda: infraestrutura e ferramentas que dependem de escolha do dono. É a última onda de execução: todas as etapas de mudança são R3 e nascem bloqueadas pelas decisões D15, D16 e D18 em `../PLANO_200_ETAPAS.md`. Leia antes as "Regras globais de execução".

### E184 — Remover ou mover a infraestrutura declarada e não usada

- **Rastreio:** OBS-AG-18 (`docs/agentes/vercel-deploy.md` e `docs/agentes/mapa-repo.md`: arquivos de infraestrutura que não correspondem ao deploy real)
- **Onda / ordem:** Onda 8 · depois de E005 e E062 · paralelizável com E187
- **Objetivo de negócio:** quem lê o repositório deixa de achar que o sistema roda em uma estrutura que não existe.
- **Tipo:** infra · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D15
- **Contexto mínimo (da fonte):** a raiz tem `Dockerfile`, `Dockerfile.prod`, `docker-compose*.yml`, `k8s/`, `grafana/` e `nginx.conf`; a produção é servida pela trilha confirmada em E005. D15 define: remover, mover para uma pasta de arquivo morto ou manter (e para quê).
- **Escopo — fazer:**
  1. Confirmar por busca que nenhum workflow ou script ativo usa esses arquivos (`rg -n "docker|k8s|nginx|grafana" .github package.json Makefile`).
  2. Conforme D15, remover ou mover; ajustar os workflows que só serviam a eles.
- **Escopo — NÃO fazer:** não tocar na configuração do deploy real; não apagar nada que a busca mostre em uso.
- **Arquivos/objetos esperados:** os arquivos e pastas citados, workflows relacionados.
- **Checklist de conclusão:**
  - [ ] Decisão D15 registrada (quem/quando)
  - [ ] Saída da busca anexada, com a lista do que referencia cada arquivo
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] PR mergeada na `main`; `ci.yml` em sucesso e deploy confirmado (ids registrados)
  - [ ] Produção responde HTTP 200 na página inicial após o deploy
  - [ ] Inventário atualizado: OBS-AG-18 → resolvido (E184)
- **Evidência a anexar no fechamento:** link da PR, ids de execução e deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E185 — Preparar o cabeçalho CSP no deploy real

- **Rastreio:** MP-M12 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M12: "CSP header estrito no `nginx.conf` / meta")
- **Onda / ordem:** Onda 8 · depois de E140 e E184 · paralelizável com E187
- **Objetivo de negócio:** o navegador passa a bloquear código de terceiros não autorizado nas páginas do sistema.
- **Tipo:** infra · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D15
- **Contexto mínimo (da fonte):** a fonte pede o cabeçalho no `nginx.conf`, que não é o deploy real. Reconferência: não há CSP configurada em lugar nenhum. O arquivo de configuração do deploy vem de E140.
- **Escopo — fazer:**
  1. Levantar as origens que o front usa de fato (API do banco, fontes, provedores de análise e erro) a partir do código e do painel de rede.
  2. PR com o cabeçalho em modo somente relatório (`Content-Security-Policy-Report-Only`) na configuração do deploy.
- **Escopo — NÃO fazer:** não ativar em modo de bloqueio nesta etapa; não usar `unsafe-inline`/`*` para "fazer passar" sem registrar o motivo.
- **Arquivos/objetos esperados:** arquivo de configuração do deploy.
- **Checklist de conclusão:**
  - [ ] Lista de origens levantada e anexada
  - [ ] PR aberta, sem merge, com o cabeçalho em modo relatório
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E186
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E186 — Aplicar o CSP e verificar em produção

- **Rastreio:** MP-M12 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M12)
- **Onda / ordem:** Onda 8 · depois de E185 · paralelizável com E187
- **Objetivo de negócio:** proteção ativa sem quebrar nenhuma tela.
- **Tipo:** infra · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D15
- **Contexto mínimo (da fonte):** ver E185.
- **Escopo — fazer:**
  1. Mergear a PR de E185 (modo relatório) e percorrer as telas principais anotando as violações do console.
  2. Ajustar a política até 0 violações legítimas e, com nova aprovação registrada, trocar para o modo de bloqueio em uma segunda PR.
- **Escopo — NÃO fazer:** não ativar o bloqueio com violação legítima pendente.
- **Arquivos/objetos esperados:** arquivo de configuração do deploy.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes de cada merge (relatório e bloqueio)
  - [ ] Estado anterior registrado: configuração de deploy antes
  - [ ] Modo relatório: tabela tela × violações, zerada antes do bloqueio
  - [ ] Modo bloqueio em produção: resposta da página inicial contém `content-security-policy` (cabeçalho registrado)
  - [ ] Login, lista de vagas, kanban, upload de currículo, página pública de vaga e portal do candidato funcionam sem erro de CSP no console
  - [ ] Inventário atualizado: MP-M12 → resolvido (E186)
- **Evidência a anexar no fechamento:** cabeçalho, tabela de telas, ids de deploy.
- **Rollback:** reverter a PR do modo de bloqueio (volta ao modo relatório) ou as duas.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E187 — Preparar o backup automatizado com teste de restauração

- **Rastreio:** MP-M13 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M13: "Automatizar backup e teste de restore (docs/BACKUP.md sem cron)")
- **Onda / ordem:** Onda 8 · depois de E003 e E040 · paralelizável com E184, E185
- **Objetivo de negócio:** se o banco se perder, a empresa sabe em quanto tempo e até que ponto recupera.
- **Tipo:** infra · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D16
- **Contexto mínimo (da fonte):** não há rotina de backup versionada. Este repositório é público: **cópia do banco nunca pode ser gravada nele nem em artefato público de workflow.** D16 define onde o backup fica, por quanto tempo e quem acessa; o plano do provedor do banco pode já incluir backup diário (verificar).
- **Escopo — fazer:**
  1. Registrar o que o provedor do banco oficial já oferece (backup automático, retenção, restauração pontual).
  2. Conforme D16, escrever o procedimento: origem, destino privado, cifragem, retenção, e o roteiro de teste de restauração em ambiente separado.
  3. Atualizar `docs/BACKUP.md` com o procedimento (sem endereços nem credenciais).
- **Escopo — NÃO fazer:** não criar workflow que grave dump no repositório ou em artefato; não cadastrar credencial sem aprovação; não restaurar sobre a produção.
- **Arquivos/objetos esperados:** `docs/BACKUP.md`.
- **Checklist de conclusão:**
  - [ ] Decisão D16 registrada (quem/quando; destino, retenção, acesso)
  - [ ] O que o provedor já entrega registrado
  - [ ] PR aberta com o procedimento; `rg -n "eyJ|postgres://|password" docs/BACKUP.md` → 0 ocorrências
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E188
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E188 — Aplicar o backup e registrar o primeiro teste de restauração

- **Rastreio:** MP-M13 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M13)
- **Onda / ordem:** Onda 8 · depois de E187 · paralelizável com E184, E185
- **Objetivo de negócio:** backup comprovado por uma restauração de verdade, não só prometido.
- **Tipo:** infra · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D16
- **Contexto mínimo (da fonte):** ver E187.
- **Escopo — fazer:**
  1. Com o dono, ativar a rotina definida em E187.
  2. Executar o roteiro de restauração em ambiente separado e comparar contagens de 5 tabelas principais com a origem.
  3. Registrar em `docs/BACKUP.md` a data do teste, o tempo de restauração e o resultado.
- **Escopo — NÃO fazer:** não restaurar sobre a produção; não deixar o ambiente de teste restaurado no ar depois da conferência.
- **Arquivos/objetos esperados:** `docs/BACKUP.md`, rotina de backup no destino definido.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes de ativar
  - [ ] Estado anterior registrado: situação de backup antes da mudança
  - [ ] 1 backup gerado pela rotina (data e tamanho registrados, sem local)
  - [ ] Restauração de teste concluída: contagens das 5 tabelas iguais às da origem no momento do backup
  - [ ] Ambiente de teste removido após a conferência
  - [ ] PR mergeada na `main` com o registro do teste
  - [ ] Inventário atualizado: MP-M13 → resolvido (E188)
- **Evidência a anexar no fechamento:** contagens, tempo de restauração, registro da aprovação.
- **Rollback:** desativar a rotina e apagar os backups gerados no destino, com o dono.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E189 — Remover ou ativar Storybook e Chromatic conforme a decisão

- **Rastreio:** MP-M2 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M2), A360-04 (`docs/AUDITORIA_CODIGO_360.md`: "Storybook stories para componentes de gamificação"), RD-W3.4 (`docs/ROADMAP.md` Wave 3)
- **Onda / ordem:** Onda 8 · depois de E042 · paralelizável com E184, E187
- **Objetivo de negócio:** parar de pagar (em tempo de CI e manutenção de dependências) por uma ferramenta que não tem conteúdo, ou passar a usá-la de fato.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D18
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: 0 arquivos `*.stories.*` em `src/`; o Storybook está instalado (há PR de dependência subindo a versão) e há workflow de regressão visual (unificado em E042).
- **Escopo — fazer:**
  1. Se D18 = remover: retirar dependências, configuração, scripts e o workflow de regressão visual.
  2. Se D18 = ativar: criar stories para os componentes de UI base que D18 listar e fazer o workflow falhar quando não houver story.
- **Escopo — NÃO fazer:** não fazer as duas coisas; não criar story de componente fora da lista de D18.
- **Arquivos/objetos esperados:** `package.json`, `.storybook/`, workflow de regressão visual, `src/**/*.stories.tsx` (se ativar).
- **Checklist de conclusão:**
  - [ ] Decisão D18 registrada (quem/quando)
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] Remover: `rg -c "storybook|chromatic" package.json .github` → sem resultado · Ativar: `rg --files src | rg -c "\.stories\."` ≥ número de componentes da lista de D18
  - [ ] PR mergeada na `main`; `ci.yml` em sucesso e deploy confirmado (ids registrados)
  - [ ] Inventário atualizado: MP-M2, A360-04, RD-W3.4 → resolvido (E189) ou "descartado por decisão"
- **Evidência a anexar no fechamento:** link da PR, saída do comando, ids.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E190 — Verificar a Onda 8

- **Rastreio:** OBS-AG-18, MP-M12, MP-M13, MP-M2 (itens da onda)
- **Onda / ordem:** Onda 8 · última etapa · depois de E184, E186, E188, E189 · não paralelizável
- **Objetivo de negócio:** encerrar a execução com produção estável e as pendências de decisão registradas.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** pode ser concluída com etapas bloqueadas por D15, D16 ou D18, desde que registradas.
- **Escopo — fazer:**
  1. Conferir: produção no HEAD, `ci.yml` verde, cabeçalho CSP presente (se E186 concluída), data do último backup (se E188 concluída).
  2. Atualizar o CSV com o status das etapas E184–E189.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha reabre a etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] 4 conferências registradas com "ok", "reabrir Exxx" ou "bloqueada por Dxx"
  - [ ] CSV atualizado: etapas E184–E189 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: iniciar o fechamento (E191)
- **Evidência a anexar no fechamento:** ids de execução e deploy, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
