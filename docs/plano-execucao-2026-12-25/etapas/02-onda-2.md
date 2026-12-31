# Onda 2 — E037 a E062

> Objetivo da onda: voltar a ter verificação automática, deploy rastreável e um banco cujo histórico bate com o repositório. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`. Toda etapa de CI, workflow, segredo ou banco desta onda é R3: PR aberta, sem merge e sem aplicação até a aprovação humana registrada.

### E037 — Diagnosticar por que os workflows não executam ou falham

- **Rastreio:** OBS-AG-03 (`docs/agentes/github-ci.md` §A CI está vermelha de forma herdada, consequência 3)
- **Onda / ordem:** Onda 2 · depois de E004 · paralelizável com E049, E053, E059
- **Objetivo de negócio:** saber a causa exata de não haver teste nem deploy automático antes de mexer em qualquer workflow.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma (alimenta D03)
- **Contexto mínimo (da fonte):** em 08/11/2026 falhavam `Lint`, `Type Check`, `Unit Tests`, `e2e` e outros até em PR só de documentação; a causa "não foi diagnosticada". E004 informa se hoje os workflows sequer iniciam.
- **Escopo — fazer:**
  1. Se os workflows não iniciam: registrar o motivo exibido pelo GitHub (Actions desabilitado, limite, workflow desativado).
  2. Se iniciam e falham: para `ci.yml`, `lint.yml`, `test.yml`, `e2e.yml` e `deploy.yml`, ler o passo que falhou na última execução e copiar a primeira linha de erro.
  3. Rodar localmente `npm ci`, `npm run lint`, `npm run type-check`, `npm run test:run` e registrar o código de saída de cada um.
- **Escopo — NÃO fazer:** não editar workflow; não "corrigir" código para o lint passar.
- **Arquivos/objetos esperados:** `.github/workflows/*.yml` (leitura).
- **Checklist de conclusão:**
  - [ ] Causa registrada para cada um dos 5 workflows (ou causa única de não execução)
  - [ ] Código de saída dos 4 comandos locais registrado
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E038 com a lista de causas
- **Evidência a anexar no fechamento:** trechos de log, saída dos comandos.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E038 — Preparar o reparo do pipeline principal de CI

- **Rastreio:** OBS-AG-03 (`docs/agentes/github-ci.md`)
- **Onda / ordem:** Onda 2 · depois de E037 · paralelizável com E049, E053
- **Objetivo de negócio:** ter pronta, para o dono aprovar, a correção que faz lint, tipos e testes voltarem a rodar a cada mudança.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** `ci.yml` tem os jobs `lint`, `type-check`, `test`, `security` e `build` (este depende dos três primeiros). As causas vêm de E037.
- **Escopo — fazer:**
  1. Abrir PR com a menor mudança que elimina cada causa de E037 em `ci.yml` (e no código, se a causa for erro real de lint/tipo/teste).
  2. Descrever na PR o plano de rollback e o que não foi alterado.
- **Escopo — NÃO fazer:** não desabilitar, pular ou pôr em quarentena teste para ficar verde; não tocar nos outros 35 workflows.
- **Arquivos/objetos esperados:** `.github/workflows/ci.yml` e os arquivos de código apontados por E037.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com a lista causa → mudança
  - [ ] `rg -n "continue-on-error: true|test\.skip|describe\.skip" <diff da PR>` → 0 linhas adicionadas
  - [ ] Plano de rollback descrito na PR
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E039
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E039 — Aplicar o reparo do CI e confirmar execução na main

- **Rastreio:** OBS-AG-03 (`docs/agentes/github-ci.md`)
- **Onda / ordem:** Onda 2 · depois de E038 · paralelizável com E049, E053
- **Objetivo de negócio:** toda mudança volta a ser testada automaticamente antes de chegar ao usuário.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** merge na `main` dispara `deploy.yml` (produção), segundo `docs/agentes/vercel-deploy.md`.
- **Escopo — fazer:**
  1. Mergear a PR de E038 após a aprovação.
  2. Acompanhar a execução de `ci.yml` e de `deploy.yml` na `main`.
- **Escopo — NÃO fazer:** não reexecutar job até passar sem ler a falha; não empurrar commit vazio para disparar CI.
- **Arquivos/objetos esperados:** os da PR de E038.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] PR mergeada na `main`
  - [ ] Execução de `ci.yml` na `main` com `lint`, `type-check`, `test` e `build` concluídos com sucesso (id registrado)
  - [ ] Execução de `deploy.yml` concluída e commit em produção = HEAD (id registrado)
  - [ ] Inventário atualizado: OBS-AG-03 → resolvido (E039)
- **Evidência a anexar no fechamento:** ids das execuções, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E040 — Criar o job de gate que soma os jobs críticos

- **Rastreio:** OBS-AG-04 (`docs/agentes/github-ci.md`, consequência 2: "Não existe job de gate")
- **Onda / ordem:** Onda 2 · depois de E039 · paralelizável com E042, E043
- **Objetivo de negócio:** um único sinal verde/vermelho diz se a mudança pode entrar, sem job "pulado" passando por aprovado.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** `Build` fica `SKIPPED` quando `lint`/`type-check`/`test` falham e nada soma os resultados.
- **Escopo — fazer:**
  1. Acrescentar em `ci.yml` um job `gate` com `if: always()` e `needs` nos jobs críticos, que falha se qualquer um não for `success`.
- **Escopo — NÃO fazer:** não criar regra de proteção de branch (decisão do dono, fora deste item); não alterar os jobs existentes.
- **Arquivos/objetos esperados:** `.github/workflows/ci.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `rg -n "if: always\(\)" .github/workflows/ci.yml` ≥ 1 linha no job `gate`
  - [ ] PR de teste com erro de lint proposital: `gate` = failure (id da execução; PR de teste fechada sem merge)
  - [ ] PR mergeada na `main` e `gate` = success na `main`
  - [ ] Inventário atualizado: OBS-AG-04 → resolvido (E040)
- **Evidência a anexar no fechamento:** link da PR, ids das duas execuções.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E041 — Remover os workflows duplicados de lint e teste

- **Rastreio:** OBS-AG-05 (`docs/agentes/github-ci.md` §Workflows: `lint.yml` e `test.yml` duplicam jobs do `ci.yml`)
- **Onda / ordem:** Onda 2 · depois de E040 · paralelizável com E042, E043
- **Objetivo de negócio:** cada verificação roda uma vez; menos tempo de fila e menos resultado contraditório.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** `lint.yml` ("ESLint & Prettier") e `test.yml` (`unit-tests`, `integration-tests`) repetem `lint` e `test` do `ci.yml`; `integration-tests` fica `SKIPPED`.
- **Escopo — fazer:**
  1. Garantir que `ci.yml` cobre o que `lint.yml` e `test.yml` cobrem (formatação e testes de integração).
  2. Apagar `lint.yml` e `test.yml`.
- **Escopo — NÃO fazer:** não reduzir cobertura: o que só existia no arquivo apagado vai para o `ci.yml` na mesma PR.
- **Arquivos/objetos esperados:** `.github/workflows/lint.yml`, `.github/workflows/test.yml` (remoção), `.github/workflows/ci.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `ls .github/workflows/lint.yml .github/workflows/test.yml 2>/dev/null | wc -l` → 0
  - [ ] Execução de `ci.yml` na `main` roda `format:check` e os testes de integração (passos visíveis no log; id registrado)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-05 → parcial (E041; fecha em E042)
- **Evidência a anexar no fechamento:** link da PR, id da execução.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E042 — Resolver os checks duplicados de tamanho e de regressão visual

- **Rastreio:** OBS-AG-05 (`docs/agentes/github-ci.md` §Workflows: dois checks `size-label`; `chromatic` aparece duas vezes)
- **Onda / ordem:** Onda 2 · depois de E039 · paralelizável com E041, E043
- **Objetivo de negócio:** a lista de checks de uma PR deixa de ter nomes repetidos que confundem quem aprova.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03 (e D18 para o destino do Chromatic)
- **Contexto mínimo (da fonte):** `pr-size.yml` e `size-label.yml` registram o mesmo nome de check; `chromatic.yml` e `visual-regression.yml` geram `chromatic` duas vezes. Reconferência: não há nenhum arquivo `*.stories.*` em `src/`.
- **Escopo — fazer:**
  1. Manter um só workflow de rótulo de tamanho e apagar o outro.
  2. Manter um só workflow de regressão visual (o destino final dele é E189).
- **Escopo — NÃO fazer:** não decidir aqui se Storybook/Chromatic ficam (E189).
- **Arquivos/objetos esperados:** `.github/workflows/pr-size.yml`, `size-label.yml`, `chromatic.yml`, `visual-regression.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] Em uma PR aberta após o merge: nenhum nome de check repetido (lista anexada)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-05 → resolvido (E041, E042)
- **Evidência a anexar no fechamento:** link da PR, lista de checks.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E043 — Unificar as três trilhas de release e changelog

- **Rastreio:** OBS-AG-06 (`docs/agentes/github-ci.md` §Workflows: "três trilhas de release/changelog coexistindo")
- **Onda / ordem:** Onda 2 · depois de E039 · paralelizável com E041, E042
- **Objetivo de negócio:** uma única fonte diz qual versão está em produção e o que mudou.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** coexistem `release.yml`, `release-please.yml` e `changelog.yml`. Reconferência: o histórico tem vários commits "chore(release): v0.1.0 [skip ci]" seguidos em 08–09/11/2026 e existe a branch `release-please--branches--main--components--match-ats`.
- **Escopo — fazer:**
  1. Conforme D03, manter uma trilha e apagar as outras duas.
  2. Fechar a branch de release pendente da trilha removida, se houver PR aberta dela.
- **Escopo — NÃO fazer:** não reescrever o `CHANGELOG.md`; não criar tag retroativa.
- **Arquivos/objetos esperados:** `.github/workflows/release.yml`, `release-please.yml`, `changelog.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `ls .github/workflows | rg -c "release|changelog"` → 1
  - [ ] Após o próximo merge na `main`: no máximo 1 commit de release gerado (hash registrado)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-06 → resolvido (E043)
- **Evidência a anexar no fechamento:** link da PR, `git log` após o merge seguinte.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E044 — Limitar o auto-merge do Dependabot a patch ou remover o workflow

- **Rastreio:** MP-M14 (`docs/MELHORIAS_PENDENTES.md` §3 Médio), OBS-AG-07 (`docs/agentes/github-ci.md` §Perímetro: auto-merge depende de opção desligada)
- **Onda / ordem:** Onda 2 · depois de E039 · paralelizável com E041, E042, E043
- **Objetivo de negócio:** atualização de dependência só entra sozinha quando é correção pequena e testada.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** `dependabot-auto-merge.yml` chama `gh pr merge --auto` para `semver-minor` e `semver-patch`; `allow_auto_merge` do repositório está `false` (confirmado pela API em 31/12/2026), então o workflow não tem efeito.
- **Escopo — fazer:**
  1. Conforme D03: (a) restringir a condição a `semver-patch` e registrar que o dono precisa ligar o auto-merge do repositório; ou (b) apagar o workflow.
- **Escopo — NÃO fazer:** não ligar `allow_auto_merge` (ação do dono); não mexer em `.github/dependabot.yml`.
- **Arquivos/objetos esperados:** `.github/workflows/dependabot-auto-merge.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `rg -c "semver-minor" .github/workflows/dependabot-auto-merge.yml` → 0, ou o arquivo não existe
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: MP-M14 → resolvido (E044); OBS-AG-07 → parcial (fecha em E045)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E045 — Triar as PRs de dependências abertas

- **Rastreio:** OBS-AG-07 (`docs/agentes/github-ci.md` §Escrita no GitHub: "O repo vive com ~10 PRs de dependabot abertas")
- **Onda / ordem:** Onda 2 · depois de E039 e E044 · paralelizável com E046, E047
- **Objetivo de negócio:** a fila de atualizações zera com teste, em vez de acumular desde outubro.
- **Tipo:** código · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** em 31/12/2026 havia 14 PRs do Dependabot abertas (a mais antiga de 08/10/2026), incluindo saltos de versão maior (Storybook 10→11, web-vitals 5→6, sort-package-json 2→4) e 4 de GitHub Actions.
- **Escopo — fazer:**
  1. Para cada PR: com o CI de E039 verde, mergear as de patch/minor; nas de versão maior, ler as notas de mudança e mergear só se o CI passar, senão fechar com o motivo.
  2. As 4 PRs de GitHub Actions alteram workflow: tratar como R3 (aprovação registrada na própria PR).
- **Escopo — NÃO fazer:** não mergear com check vermelho; não agrupar PRs à mão.
- **Arquivos/objetos esperados:** `package.json`, `package-lock.json`, `.github/workflows/*` (via PRs do Dependabot).
- **Checklist de conclusão:**
  - [ ] Tabela PR × decisão (mergeada / fechada + motivo) registrada
  - [ ] Número de PRs do Dependabot abertas com mais de 14 dias → 0
  - [ ] `ci.yml` na `main` com sucesso após o último merge (id registrado)
  - [ ] Deploy confirmado (id registrado) e página inicial de produção responde HTTP 200
  - [ ] Inventário atualizado: OBS-AG-07 → resolvido (E044, E045)
- **Evidência a anexar no fechamento:** tabela, ids de execução e deploy.
- **Rollback:** reverter o merge da PR que causar regressão.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E046 — Trocar o passo simulado de acessibilidade por verificação real

- **Rastreio:** MP-M5 (`docs/MELHORIAS_PENDENTES.md` §3 Médio), RD-W1.6 (`docs/ROADMAP.md` Wave 1), RD-ENT-03 (`docs/ROADMAP.md` §Entregue → Qualidade)
- **Onda / ordem:** Onda 2 · depois de E039 · paralelizável com E047, E048
- **Objetivo de negócio:** o check "a11y" passa a medir acessibilidade; hoje ele fica verde sem testar nada.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `.github/workflows/a11y.yml:26-29` roda `npm run storybook:build || echo "Storybook build skipped"` e depois `echo "A11y tests would run here …"`. A auditoria de código cita um teste axe-core na suíte (`⚠ confirmar na execução` o caminho do teste).
- **Escopo — fazer:**
  1. Localizar os testes de acessibilidade existentes (`rg -l "axe" src e2e`).
  2. Fazer `a11y.yml` executá-los e falhar quando falharem; remover os dois `echo`.
- **Escopo — NÃO fazer:** não escrever suíte nova de acessibilidade; se não existir teste, registrar e parar (vira decisão em D18).
- **Arquivos/objetos esperados:** `.github/workflows/a11y.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `rg -c "would run here|build skipped" .github/workflows/a11y.yml` → 0
  - [ ] Execução de `a11y.yml` mostra testes executados (número de testes no log; id registrado)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: MP-M5, RD-W1.6 → resolvido (E046)
- **Evidência a anexar no fechamento:** link da PR, id da execução.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E047 — Tirar do preview.yml o comentário que anuncia preview inexistente

- **Rastreio:** OBS-AG-17 (`docs/agentes/vercel-deploy.md`: "`preview.yml` não faz deploy")
- **Onda / ordem:** Onda 2 · depois de E039 · paralelizável com E046, E048
- **Objetivo de negócio:** ninguém toma o comentário automático da PR como prova de que a versão de teste subiu.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** `preview.yml` só builda e comenta "Preview build completed successfully!"; o preview real vem da integração Git do Vercel.
- **Escopo — fazer:**
  1. Trocar o texto do comentário por "Build concluído (este workflow não publica preview)" ou remover o passo de comentário.
- **Escopo — NÃO fazer:** não adicionar deploy ao workflow.
- **Arquivos/objetos esperados:** `.github/workflows/preview.yml`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `rg -c "Preview build completed successfully" .github/workflows/preview.yml` → 0
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-17 → resolvido (E047)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E048 — Remover o workflow que gera o PDF do relatório duplicado

- **Rastreio:** RD-ENT-04 (`docs/ROADMAP.md` §Entregue → Documentação), OBS-AG-19 (`docs/agentes/mapa-repo.md` §Lixo conhecido)
- **Onda / ordem:** Onda 2 · depois de E034 e E039 · paralelizável com E046, E047
- **Objetivo de negócio:** sai um automatismo que depende de um arquivo já removido.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** `generate-audit-pdf.yml` dispara em mudanças de `audit_report.md` na raiz, removido em E034.
- **Escopo — fazer:**
  1. Apagar `.github/workflows/generate-audit-pdf.yml`.
- **Escopo — NÃO fazer:** não criar outro gerador de PDF.
- **Arquivos/objetos esperados:** `.github/workflows/generate-audit-pdf.yml` (remoção).
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] `ls .github/workflows/generate-audit-pdf.yml 2>/dev/null | wc -l` → 0
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: RD-ENT-04 → resolvido (E034, E048)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E049 — Comparar o histórico de migrations do banco com o repositório

- **Rastreio:** OBS-AG-09 (`docs/agentes/banco.md` §Regras de migration, item 4: "Não existe guard de drift")
- **Onda / ordem:** Onda 2 · depois de E003 · paralelizável com E037, E053, E059
- **Objetivo de negócio:** saber se o banco em uso tem a mesma estrutura que o código espera.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma (depende do resultado de E003)
- **Contexto mínimo (da fonte):** há 97 arquivos em `supabase/migrations/`. Reconferência de 31/12/2026: o check "Supabase Preview" na `main` falha com "Remote migration versions not found in local migrations directory".
- **Escopo — fazer:**
  1. No banco oficial (E003), somente leitura: `select version from supabase_migrations.schema_migrations order by 1`.
  2. Comparar com `ls supabase/migrations`: listar versões só no banco, só no repositório e em ambos.
- **Escopo — NÃO fazer:** não rodar `supabase db push`; não inserir linhas no histórico.
- **Arquivos/objetos esperados:** `supabase/migrations/` (leitura).
- **Checklist de conclusão:**
  - [ ] Três contagens registradas: só no banco, só no repositório, em ambos
  - [ ] Lista nominal das versões divergentes anexada
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 divergências → pular E050/E051; senão → E050
- **Evidência a anexar no fechamento:** saída da consulta e do `ls`.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E050 — Preparar a reconciliação do histórico de migrations

- **Rastreio:** OBS-AG-09 (`docs/agentes/banco.md` §Regras de migration)
- **Onda / ordem:** Onda 2 · depois de E049 · paralelizável com E037, E059
- **Objetivo de negócio:** ter um roteiro revisável para alinhar banco e repositório sem perder dado.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** a regra do projeto é "nunca renomeie um arquivo já aplicado … o ledger ao vivo é a verdade".
- **Escopo — fazer:**
  1. Para cada versão só no banco: recuperar o SQL aplicado e propor o arquivo correspondente no repositório.
  2. Para cada arquivo só no repositório: verificar no banco se o objeto já existe; classificar "aplicar" ou "registrar como aplicado".
  3. Abrir PR com os arquivos e o roteiro, incluindo rollback.
- **Escopo — NÃO fazer:** não aplicar nada; não renomear arquivo já aplicado.
- **Arquivos/objetos esperados:** `supabase/migrations/*` (arquivos novos), roteiro anexado à PR.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com tabela versão × ação proposta
  - [ ] Estado anterior registrado: cópia do resultado de E049
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E051
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E051 — Aplicar a reconciliação do histórico de migrations

- **Rastreio:** OBS-AG-09 (`docs/agentes/banco.md` §Regras de migration)
- **Onda / ordem:** Onda 2 · depois de E050 · paralelizável com E037, E059
- **Objetivo de negócio:** banco e repositório passam a contar a mesma história; as próximas mudanças de banco deixam de ser às cegas.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ordem obrigatória do projeto: arquivo → PR → merge → deploy do código → apply.
- **Escopo — fazer:**
  1. Mergear a PR de E050 após a aprovação.
  2. Executar o roteiro no banco oficial, na ordem aprovada.
  3. Repetir a comparação de E049.
- **Escopo — NÃO fazer:** não aplicar a partir de branch aberta; não executar passo fora do roteiro.
- **Arquivos/objetos esperados:** `supabase/migrations/*`, tabela `supabase_migrations.schema_migrations`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Backup/estado anterior registrado (ponto de restauração ou dump do histórico)
  - [ ] PR mergeada na `main`
  - [ ] Comparação de E049 repetida: 0 versões só no banco e 0 só no repositório
  - [ ] Check "Supabase Preview" no commit seguinte da `main` sem a mensagem de versões ausentes
  - [ ] Inventário atualizado: OBS-AG-09 → parcial (E051; guard em E052)
- **Evidência a anexar no fechamento:** saída da comparação, registro da aprovação.
- **Rollback:** executar o plano de rollback da PR de E050.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E052 — Criar o guard de drift entre migrations, ledger e tipos

- **Rastreio:** OBS-AG-09, OBS-AG-23 (`docs/agentes/banco.md` §Regras de migration, itens 4 e 6)
- **Onda / ordem:** Onda 2 · depois de E040 e E051 · paralelizável com E060
- **Objetivo de negócio:** mudança de banco feita fora do fluxo passa a ser detectada em dias, e não quando quebra em produção.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D03 (e D17 se o guard precisar de token de leitura do banco)
- **Contexto mínimo (da fonte):** nenhum workflow compara migrations com o histórico nem checa se `src/integrations/supabase/types.ts` está em dia. A conexão direta ao banco por CI não funciona (só IPv6); o caminho viável citado é a API de gestão.
- **Escopo — fazer:**
  1. Acrescentar ao CI um passo que falha quando há arquivo novo em `supabase/migrations/` sem mudança correspondente em `types.ts` na mesma PR.
  2. Se D17 autorizar o token: passo semanal que compara o histórico do banco com o repositório.
- **Escopo — NÃO fazer:** não cadastrar segredo sem D17; não tentar conexão direta por `psql`.
- **Arquivos/objetos esperados:** `.github/workflows/ci.yml` ou workflow novo dedicado.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] PR de teste com migration nova e sem `types.ts`: o guard falha (id da execução; PR fechada sem merge)
  - [ ] PR mergeada na `main` e guard = success na `main`
  - [ ] Inventário atualizado: OBS-AG-09, OBS-AG-23 → resolvido (E051, E052)
- **Evidência a anexar no fechamento:** link da PR, ids das execuções.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E053 — Listar as tarefas agendadas existentes no banco

- **Rastreio:** A360-CRON (`docs/AUDITORIA_CODIGO_360.md` §3.2 "Jobs"), MP-A7 (`docs/MELHORIAS_PENDENTES.md` §3 Alto), RD-W2.7 (`docs/ROADMAP.md` Wave 2)
- **Onda / ordem:** Onda 2 · depois de E003 · paralelizável com E037, E049, E059
- **Objetivo de negócio:** confirmar que as mensagens que falham são reenviadas sozinhas, como a documentação afirma.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte afirma `pg_cron` diário limpando `ai_cache` e o worker `process-retry-queue` a cada 5 minutos. Reconferência de 31/12/2026: `rg "cron\.schedule" supabase/migrations` → 0 ocorrências; se os agendamentos existem, foram criados fora do repositório.
- **Escopo — fazer:**
  1. No banco oficial, somente leitura: verificar se a extensão `pg_cron` existe e listar `jobname`, `schedule`, `active` de `cron.job` (sem a coluna `command`).
  2. Para cada job: última execução e taxa de falha em 7 dias em `cron.job_run_details`.
- **Escopo — NÃO fazer:** não criar, alterar ou desativar job; não copiar o comando do job (pode conter credencial).
- **Arquivos/objetos esperados:** nenhum arquivo de código.
- **Checklist de conclusão:**
  - [ ] Lista de jobs registrada (pode ser vazia) com agenda, ativo, última execução e falhas em 7 dias
  - [ ] Conclusão binária para cada um dos 2 jobs esperados: "existe e roda" ou "não existe/não roda"
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E054 (versionar o que existe e criar o que falta)
- **Evidência a anexar no fechamento:** saída das consultas, sem a coluna de comando.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E054 — Preparar a migration que versiona os agendamentos

- **Rastreio:** A360-CRON (`docs/AUDITORIA_CODIGO_360.md` §3.2)
- **Onda / ordem:** Onda 2 · depois de E051 e E053 · paralelizável com E056
- **Objetivo de negócio:** os agendamentos passam a estar descritos no repositório e podem ser recriados se o banco for refeito.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E053. O agendamento do worker precisa de um segredo para se autenticar (E056/E057 tratam do segredo).
- **Escopo — fazer:**
  1. Escrever uma migration idempotente que cria (ou confirma) os dois agendamentos, lendo o segredo de um cofre do banco, nunca em texto no arquivo.
  2. Abrir PR com a migration e o rollback (`cron.unschedule`).
- **Escopo — NÃO fazer:** não aplicar; não escrever chave ou endereço com credencial no arquivo.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge
  - [ ] `rg -n "eyJ|Bearer [A-Za-z0-9]" <arquivo da migration>` → 0 ocorrências
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E055
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E055 — Aplicar os agendamentos versionados

- **Rastreio:** A360-CRON (`docs/AUDITORIA_CODIGO_360.md` §3.2)
- **Onda / ordem:** Onda 2 · depois de E054 · paralelizável com E056
- **Objetivo de negócio:** reenvio de mensagens e limpeza de cache rodam no horário, comprovadamente.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E053 e E054.
- **Escopo — fazer:**
  1. Mergear a PR de E054 e aplicar a migration no banco oficial.
  2. Aguardar um ciclo e conferir a execução.
- **Escopo — NÃO fazer:** não criar agendamentos além dos dois.
- **Arquivos/objetos esperados:** `cron.job` no banco oficial.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: cópia da lista de E053
  - [ ] PR mergeada na `main`
  - [ ] `select count(*) from cron.job where active` ≥ 2 e cada job com execução `succeeded` posterior à aplicação (resultado registrado)
  - [ ] Inventário atualizado: A360-CRON → resolvido (E055)
- **Evidência a anexar no fechamento:** saída da consulta, registro da aprovação.
- **Rollback:** `cron.unschedule` dos jobs criados; reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E056 — Preparar o segredo dedicado do worker da fila de reenvio

- **Rastreio:** OBS-AG-25 (`docs/agentes/regras-dominio.md` §Comunicação com o candidato nunca falha "silenciosa")
- **Onda / ordem:** Onda 2 · depois de E053 · paralelizável com E054
- **Objetivo de negócio:** só o agendador do sistema consegue acionar o reenvio de mensagens.
- **Tipo:** segurança · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a própria fonte descreve como o worker `process-retry-queue` se autentica hoje e que o código o comenta como `WORKER_SECRET`. **Reconfirmar antes de mexer.** Detalhe adicional fora deste documento.
- **Escopo — fazer:**
  1. Preparar a PR que faz o worker exigir um segredo próprio (variável nova), aceitando o valor antigo só até a troca.
  2. Escrever o roteiro: criar o segredo no serviço → publicar a função → atualizar o agendamento → remover a aceitação do valor antigo.
- **Escopo — NÃO fazer:** não criar o segredo nem publicar a função nesta etapa; não escrever valor de segredo em arquivo.
- **Arquivos/objetos esperados:** `supabase/functions/process-retry-queue/index.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, e roteiro de 4 passos anexado
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E057
- **Evidência a anexar no fechamento:** link da PR, roteiro.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E057 — Aplicar o segredo dedicado no worker e no agendamento

- **Rastreio:** OBS-AG-25 (`docs/agentes/regras-dominio.md`)
- **Onda / ordem:** Onda 2 · depois de E055 e E056 · paralelizável com E059
- **Objetivo de negócio:** o reenvio de mensagens continua funcionando e deixa de aceitar chamada de quem não é o agendador.
- **Tipo:** segurança · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** ver E056; o agendamento versionado vem de E055.
- **Escopo — fazer:**
  1. Executar o roteiro de E056 com o dono.
  2. Publicar a função e conferir a versão.
  3. Testar: chamada sem o segredo novo é recusada; ciclo agendado seguinte executa com sucesso.
- **Escopo — NÃO fazer:** não alterar a lógica da fila.
- **Arquivos/objetos esperados:** `supabase/functions/process-retry-queue/index.ts`, segredo no serviço, agendamento em `cron.job`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da troca
  - [ ] PR mergeada na `main` e função publicada (versão registrada)
  - [ ] Chamada à função sem o segredo novo devolve HTTP 401/403 (status registrado)
  - [ ] Execução agendada seguinte com status `succeeded` (registro de `cron.job_run_details`)
  - [ ] Inventário atualizado: OBS-AG-25 → resolvido (E057)
- **Evidência a anexar no fechamento:** link da PR, status, registro da aprovação.
- **Rollback:** republicar a versão anterior da função e restaurar o agendamento anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E058 — Verificar mensagens paradas na fila de reenvio e na dead-letter

- **Rastreio:** MP-A7 (`docs/MELHORIAS_PENDENTES.md` §3 Alto), RD-W2.7 (`docs/ROADMAP.md` Wave 2), AR-02 (`audit_report.md` §4, risco "Indisponibilidade API Externa")
- **Onda / ordem:** Onda 2 · depois de E053 · paralelizável com E059
- **Objetivo de negócio:** saber quantos e-mails e mensagens a candidatos ficaram sem entrega e desde quando.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fila existe no código (`communication_retry_queue`, RPC `admin_communication_retry_stats`, tela `/admin/dlq`). Se o agendamento de E053 não roda, a fila só acumula.
- **Escopo — fazer:**
  1. Somente leitura: contar linhas de `communication_retry_queue` por canal e estado, com a data da mais antiga.
  2. Registrar o total em dead-letter.
- **Escopo — NÃO fazer:** não reenfileirar nem apagar mensagem; não registrar destinatário ou conteúdo.
- **Arquivos/objetos esperados:** tabela `communication_retry_queue` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela canal × estado × quantidade × data mais antiga registrada, sem dados pessoais
  - [ ] Resultado registrado no plano + decisão de fluxo: se houver pendência com mais de 24 h, avisar o dono e reavaliar após E055; senão fechar MP-A7, RD-W2.7 e AR-02 como resolvidos
- **Evidência a anexar no fechamento:** saída agregada da consulta.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E059 — Comparar as edge functions publicadas com o repositório

- **Rastreio:** OBS-AG-08 (`docs/agentes/banco.md` §Edge functions: "Nenhum workflow implanta edge function"), INV-E-05 (`inventario/estado/edges.json`)
- **Onda / ordem:** Onda 2 · depois de E002 · paralelizável com E037, E049, E053
- **Objetivo de negócio:** saber se o que roda em produção é o que está no código, função por função.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o deploy de funções é manual. `edges.json` (08/11/2026) ainda lista `migrate-helper`, removida do repositório em `5c7c1db5` por expor chave.
- **Escopo — fazer:**
  1. Listar as funções publicadas no projeto oficial (nome, versão, data).
  2. Comparar com as 25 pastas de `supabase/functions/`: publicadas sem código, com código sem publicação, e data de publicação anterior ao último commit da pasta.
  3. Conferir especificamente se `migrate-helper` continua publicada.
- **Escopo — NÃO fazer:** não publicar nem remover função.
- **Arquivos/objetos esperados:** `supabase/functions/*` (leitura).
- **Checklist de conclusão:**
  - [ ] Três listas registradas: publicada sem código, código sem publicação, publicação desatualizada
  - [ ] Resposta binária: `migrate-helper` publicada? (sim → avisar o dono no mesmo dia)
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E060 com as três listas
- **Evidência a anexar no fechamento:** listagem de funções.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E060 — Criar o roteiro versionado de deploy das edge functions

- **Rastreio:** OBS-AG-08 (`docs/agentes/banco.md` §Edge functions; `AGENTS.md` §Banco)
- **Onda / ordem:** Onda 2 · depois de E039 e E059 · paralelizável com E052
- **Objetivo de negócio:** correção de função chega à produção por um caminho único e registrado, não por memória de quem publicou.
- **Tipo:** CI · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo (da fonte):** merge na `main` publica só o front; "não anuncie edge no ar sem confirmar".
- **Escopo — fazer:**
  1. Conforme D03: (a) workflow acionado manualmente que publica a função indicada e registra a versão; ou (b) roteiro em `docs/agentes/banco.md` com o comando e a verificação obrigatória.
  2. Publicar por esse caminho as funções "desatualizadas" de E059.
- **Escopo — NÃO fazer:** não cadastrar segredo de publicação sem aprovação; não publicar em todo push.
- **Arquivos/objetos esperados:** `.github/workflows/<novo>.yml` ou `docs/agentes/banco.md`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] PR mergeada na `main`
  - [ ] Lista "publicação desatualizada" de E059 repetida → 0 itens
  - [ ] Inventário atualizado: OBS-AG-08 → resolvido (E060)
- **Evidência a anexar no fechamento:** link da PR, listagem de funções após a publicação.
- **Rollback:** reverter a PR; republicar a versão anterior de cada função.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E061 — Regerar o inventário e reativar a branch de contexto

- **Rastreio:** INV-E-05 (`inventario/estado/edges.json`), OBS-AG-26, OBS-AG-27 (`docs/agentes/contexto-autonomo.md` §Quando cada coisa roda)
- **Onda / ordem:** Onda 2 · depois de E039 e E059 · paralelizável com E060
- **Objetivo de negócio:** os arquivos que os agentes leem para entender o sistema voltam a refletir o código de hoje.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `edges.json` é de 08/11/2026 (total 26, com `migrate-helper`); a branch `contexto` foi gerada em 13/11/2026 no commit `50668ae`; `banco.json` nunca foi gerado (depende de D17).
- **Escopo — fazer:**
  1. Rodar `npm run inventario:rotas` e `npm run inventario:edges` e commitar o resultado em PR.
  2. Disparar `contexto.yml` manualmente e conferir o commit novo na branch `contexto`.
- **Escopo — NÃO fazer:** não editar os JSON à mão; não gerar `banco.json` sem D17.
- **Arquivos/objetos esperados:** `inventario/estado/rotas.json`, `inventario/estado/edges.json`.
- **Checklist de conclusão:**
  - [ ] `rg -c "migrate-helper" inventario/estado/edges.json` → 0
  - [ ] `node scripts/inventario/gerar-rotas.mjs --check` termina com código 0
  - [ ] Branch `contexto` com commit posterior à data desta etapa (hash registrado)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: INV-E-05, OBS-AG-26, OBS-AG-27 → resolvido (E061)
- **Evidência a anexar no fechamento:** link da PR, hash da branch `contexto`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E062 — Verificar a Onda 2

- **Rastreio:** OBS-AG-03, OBS-AG-09, A360-CRON, OBS-AG-08 (amostra dos itens entregues na onda)
- **Onda / ordem:** Onda 2 · última etapa · depois de E040, E045, E052, E055, E057, E058, E060, E061 · não paralelizável
- **Objetivo de negócio:** confirmar que CI, deploy, histórico do banco e agendamentos estão de pé antes de mexer em regras de acesso.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** etapas bloqueadas por D02 ou D03 são registradas como bloqueadas; a Onda 3 só libera as etapas de banco se E051 estiver concluída.
- **Escopo — fazer:**
  1. Conferir: última execução de `ci.yml` na `main` = sucesso; commit em produção = HEAD; comparação de E049 = 0 divergências; 2 agendamentos com execução nas últimas 24 h; lista "desatualizada" de E059 = 0.
  2. Atualizar o CSV com o status das etapas E037–E061.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha reabre a etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] 5 conferências registradas com resultado "ok" ou "reabrir Exxx"
  - [ ] CSV atualizado: etapas E037–E061 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 3 (total ou só as etapas sem banco)
- **Evidência a anexar no fechamento:** ids de execução e deploy, saída das consultas, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
