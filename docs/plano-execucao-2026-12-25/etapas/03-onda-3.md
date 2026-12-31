# Onda 3 — E063 a E088

> Objetivo da onda: fechar as regras de acesso do banco e alinhar o código ao que o banco realmente tem. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`. Nenhuma etapa de banco desta onda começa sem E003 e E051 concluídas. Este repositório é público: os itens de segurança abaixo citam só o que a fonte já publica; **reconfirmar antes de mexer** e registrar o detalhe novo fora do repositório.
>
> **Qualidade local** = `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` sem erro novo.

### E063 — Listar tabelas sem RLS e políticas abertas no banco real

- **Rastreio:** QA-R1 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, tabela de riscos, linha R1), RD-ENT-05 (`docs/ROADMAP.md` §Entregue → Segurança)
- **Onda / ordem:** Onda 3 · depois de E003 e E051 · paralelizável com E066, E072, E075
- **Objetivo de negócio:** saber, tabela por tabela, quem consegue ler e alterar dados de candidatos e vagas.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a auditoria de QA (15/07/2026) aponta políticas `USING (true)` como P0 "revisar acesso"; o ROADMAP declara RLS em todas as tabelas como entregue. O banco não foi lido na montagem deste plano. Reconfirmar antes de mexer.
- **Escopo — fazer:**
  1. No banco oficial, somente leitura: listar tabelas do schema `public` com RLS desligado.
  2. Listar políticas cuja condição é `true` e cujo papel não é `service_role`, com tabela, comando e papel.
  3. Classificar cada linha: "intencional (dado público)" ou "revisar".
- **Escopo — NÃO fazer:** não alterar política; não publicar a lista neste repositório (vai para o registro privado da etapa).
- **Arquivos/objetos esperados:** `pg_policies`, `pg_tables` (leitura).
- **Checklist de conclusão:**
  - [ ] Duas contagens registradas no plano: tabelas sem RLS e políticas a revisar
  - [ ] Lista nominal entregue ao dono fora do repositório
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 a revisar → fechar QA-R1 e RD-ENT-05 como resolvidos e pular E064/E065; senão → E064
- **Evidência a anexar no fechamento:** contagens e data da consulta.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E064 — Preparar a correção das políticas abertas

- **Rastreio:** QA-R1 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R1)
- **Onda / ordem:** Onda 3 · depois de E063 · paralelizável com E076, E078
- **Objetivo de negócio:** cada pessoa passa a ver só os dados que o seu papel permite.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** papéis do sistema: admin, recrutador, gestor e candidato (`docs/agentes/regras-dominio.md`). A lista "revisar" vem de E063.
- **Escopo — fazer:**
  1. Para cada política "revisar", escrever a condição correta por papel, usando as funções de papel já existentes.
  2. Juntar em uma migration, com o SQL de rollback (políticas anteriores) no mesmo PR.
  3. Escrever o roteiro de teste: um usuário de cada papel, o que deve e o que não deve enxergar.
- **Escopo — NÃO fazer:** não aplicar; não criar papel novo; não mexer em tabela fora da lista de E063.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com tabela política × condição nova
  - [ ] Estado anterior registrado: definição atual de cada política alterada
  - [ ] Roteiro de teste por papel anexado
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E065
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E065 — Aplicar a correção das políticas abertas

- **Rastreio:** QA-R1 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R1)
- **Onda / ordem:** Onda 3 · depois de E064 · paralelizável com E076, E078
- **Objetivo de negócio:** o acesso indevido a dados deixa de ser possível, com teste por papel.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ordem obrigatória do projeto: arquivo → PR → merge → deploy do código → apply.
- **Escopo — fazer:**
  1. Mergear a PR de E064 e aplicar a migration no banco oficial.
  2. Executar o roteiro de teste por papel.
  3. Repetir a consulta de E063.
- **Escopo — NÃO fazer:** não ajustar política "no braço" fora da migration.
- **Arquivos/objetos esperados:** políticas das tabelas listadas em E063.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Backup/estado anterior registrado
  - [ ] PR mergeada na `main` e migration aplicada (versão no histórico registrada)
  - [ ] Consulta de E063 repetida: 0 políticas "revisar"
  - [ ] Roteiro por papel: todos os casos "deve ver" e "não deve ver" conferem (tabela de resultado)
  - [ ] Inventário atualizado: QA-R1 → resolvido (E065); RD-ENT-05 → confirmado
- **Evidência a anexar no fechamento:** resultado do roteiro, registro da aprovação.
- **Rollback:** aplicar o SQL de rollback da PR de E064.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E066 — Listar funções com privilégio elevado sem search_path

- **Rastreio:** QA-R4 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R4), CTX-02 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E003 e E051 · paralelizável com E063, E072, E075
- **Objetivo de negócio:** fechar uma brecha conhecida de configuração nas funções do banco.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte lista funções `SECURITY DEFINER` sem `search_path` (P1); o contexto gerado em 13/11/2026 nomeia 4 delas, de migrations de 26/12/2025. Reconferência no repositório: 62 ocorrências de `security definer` contra 60 de `set search_path` nas migrations. Reconfirmar antes de mexer.
- **Escopo — fazer:**
  1. No banco oficial, somente leitura: listar funções com `prosecdef = true` cujo `proconfig` não define `search_path`.
- **Escopo — NÃO fazer:** não alterar função.
- **Arquivos/objetos esperados:** `pg_proc` (leitura).
- **Checklist de conclusão:**
  - [ ] Contagem e lista de funções (schema.nome) registradas
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 → fechar QA-R4 e CTX-02 e pular E067/E068; senão → E067
- **Evidência a anexar no fechamento:** saída da consulta.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E067 — Preparar a migration de search_path

- **Rastreio:** QA-R4 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R4 e plano de ação item 2), CTX-02 (branch `contexto`)
- **Onda / ordem:** Onda 3 · depois de E065 e E066 · paralelizável com E076, E078
- **Objetivo de negócio:** deixar pronta a correção para aprovação.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** a ação pedida pela fonte é `SET search_path = public` em todas as funções `SECURITY DEFINER`.
- **Escopo — fazer:**
  1. Migration com `alter function … set search_path = public` para cada função listada em E066.
  2. SQL de rollback (`reset search_path`) no mesmo PR.
- **Escopo — NÃO fazer:** não reescrever o corpo das funções; não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge; número de `alter function` = contagem de E066
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E068
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E068 — Aplicar a migration de search_path

- **Rastreio:** QA-R4 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R4), CTX-02 (branch `contexto`)
- **Onda / ordem:** Onda 3 · depois de E067 · paralelizável com E076, E078
- **Objetivo de negócio:** a brecha de configuração some do banco em uso.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E066 e E067.
- **Escopo — fazer:**
  1. Mergear a PR de E067 e aplicar a migration.
  2. Repetir a consulta de E066.
  3. Exercitar um fluxo que usa as funções alteradas (login e uma mudança de etapa de candidatura).
- **Escopo — NÃO fazer:** não alterar função fora da lista.
- **Arquivos/objetos esperados:** funções listadas em E066.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: `proconfig` de cada função antes da mudança
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] Consulta de E066 repetida → 0 linhas
  - [ ] Login e mudança de etapa funcionam em produção (resultado registrado)
  - [ ] Inventário atualizado: QA-R4, CTX-02 → resolvido (E068)
- **Evidência a anexar no fechamento:** saída da consulta, registro da aprovação.
- **Rollback:** aplicar o SQL de rollback da PR de E067.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E069 — Listar os avisos atuais do linter do Supabase

- **Rastreio:** QA-R14 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R14), A360-W (`docs/AUDITORIA_CODIGO_360.md`, avisos residuais do banco)
- **Onda / ordem:** Onda 3 · depois de E068 · paralelizável com E084, E085
- **Objetivo de negócio:** trocar um número antigo (42 avisos) pela lista de hoje, separando o que importa.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a auditoria de QA cita 42 avisos; a auditoria 360 trata os avisos restantes como aceitos. As duas são de julho/2026 e não foram reconferidas (banco não lido).
- **Escopo — fazer:**
  1. Rodar os advisors de segurança e de desempenho do projeto oficial.
  2. Agrupar por tipo e nível e marcar cada grupo: "tratar" ou "aceito (motivo)".
- **Escopo — NÃO fazer:** não corrigir nada.
- **Arquivos/objetos esperados:** nenhum arquivo de código.
- **Checklist de conclusão:**
  - [ ] Tabela tipo × nível × quantidade × tratar/aceito registrada
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 "tratar" → fechar QA-R14 e A360-W e pular E070/E071; senão → E070
- **Evidência a anexar no fechamento:** saída dos advisors (resumo).
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E070 — Preparar o tratamento dos avisos não aceitos

- **Rastreio:** QA-R14 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R14), A360-W (`docs/AUDITORIA_CODIGO_360.md`)
- **Onda / ordem:** Onda 3 · depois de E069 · paralelizável com E084, E085
- **Objetivo de negócio:** ter a correção dos avisos relevantes pronta para aprovação.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** a lista "tratar" vem de E069.
- **Escopo — fazer:**
  1. Uma migration por tipo de aviso "tratar", cada uma com rollback.
  2. Registrar em `docs/agentes/banco.md` os avisos "aceitos" e o motivo.
- **Escopo — NÃO fazer:** não tratar aviso marcado "aceito"; não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<novos>.sql`, `docs/agentes/banco.md`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge; cada grupo "tratar" de E069 tem migration correspondente
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E071
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E071 — Aplicar o tratamento dos avisos do linter

- **Rastreio:** QA-R14 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R14)
- **Onda / ordem:** Onda 3 · depois de E070 · paralelizável com E084, E085
- **Objetivo de negócio:** o banco fica sem aviso relevante em aberto.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E069 e E070.
- **Escopo — fazer:**
  1. Mergear a PR de E070 e aplicar as migrations na ordem.
  2. Rodar os advisors de novo.
- **Escopo — NÃO fazer:** não aplicar migration fora da PR aprovada.
- **Arquivos/objetos esperados:** objetos citados nas migrations de E070.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Backup/estado anterior registrado
  - [ ] PR mergeada na `main` e migrations aplicadas
  - [ ] Advisors repetidos: 0 avisos nos grupos "tratar"
  - [ ] Inventário atualizado: QA-R14, A360-W → resolvido (E071)
- **Evidência a anexar no fechamento:** resumo dos advisors antes/depois.
- **Rollback:** aplicar o SQL de rollback da PR de E070.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E072 — Verificar as exclusões da gamificação sem política

- **Rastreio:** CTX-01 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E003 e E051 · paralelizável com E063, E066, E075
- **Objetivo de negócio:** saber se o botão que zera a gamificação funciona ou falha em silêncio.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o contexto de 13/11/2026 aponta que o front apaga linhas de `user_achievements`, `user_badges`, `user_gamification` e `xp_transactions`, e que não há política de DELETE para elas nas migrations.
- **Escopo — fazer:**
  1. `rg -n "\.delete\(" src | rg "user_achievements|user_badges|user_gamification|xp_transactions"` e anotar arquivo:linha.
  2. No banco, somente leitura: listar as políticas de DELETE dessas 4 tabelas.
  3. Com usuário de teste, acionar a exclusão e observar se as linhas somem.
- **Escopo — NÃO fazer:** não criar política; não testar com usuário real.
- **Arquivos/objetos esperados:** `src/hooks/*gamif*`, `src/services/*gamif*` (leitura).
- **Checklist de conclusão:**
  - [ ] Lista arquivo:linha das exclusões registrada
  - [ ] Para cada tabela: existe política de DELETE? (sim/não)
  - [ ] Resultado do teste registrado: linhas apagadas ou permanecem
  - [ ] Resultado registrado no plano + decisão de fluxo: funciona → fechar CTX-01 e pular E073/E074; senão → E073
- **Evidência a anexar no fechamento:** saída das consultas e do teste.
- **Rollback:** não se aplica (somente leitura; dado de teste).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E073 — Preparar a política de exclusão da gamificação ou retirar a exclusão do front

- **Rastreio:** CTX-01 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E071 e E072 · paralelizável com E084, E085
- **Objetivo de negócio:** a tela faz o que promete: ou apaga de verdade, ou deixa de oferecer a opção.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E072. A regra de negócio (quem pode zerar a gamificação de quem) não está escrita em nenhuma fonte; o dono escolhe na aprovação.
- **Escopo — fazer:**
  1. Apresentar ao dono as duas saídas: (a) política de DELETE restrita ao próprio usuário/admin; (b) remover a chamada de exclusão do front.
  2. Abrir PR com a saída escolhida e o rollback.
- **Escopo — NÃO fazer:** não inventar regra de quem pode apagar; não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql` ou os arquivos listados em E072.
- **Checklist de conclusão:**
  - [ ] Escolha (a) ou (b) registrada com quem decidiu e quando
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E074
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E074 — Aplicar a decisão sobre as exclusões da gamificação

- **Rastreio:** CTX-01 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E073 · paralelizável com E084, E085
- **Objetivo de negócio:** fim da ação que parece funcionar e não faz nada.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E072 e E073.
- **Escopo — fazer:**
  1. Mergear a PR de E073; se for a saída (a), aplicar a migration.
  2. Repetir o teste de E072.
- **Escopo — NÃO fazer:** não alterar outras políticas da gamificação.
- **Arquivos/objetos esperados:** os da PR de E073.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e, na saída (a), migration aplicada
  - [ ] Teste de E072 repetido em produção com usuário de teste: comportamento = o escolhido em E073
  - [ ] Inventário atualizado: CTX-01 → resolvido (E074)
- **Evidência a anexar no fechamento:** resultado do teste, id do deploy.
- **Rollback:** reverter a PR; na saída (a), aplicar o SQL de rollback.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E075 — Verificar colunas e tabelas usadas no código e ausentes no banco

- **Rastreio:** CTX-03, CTX-04 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E003 e E051 · paralelizável com E063, E066, E072, E077
- **Objetivo de negócio:** achar telas que pedem ao banco um campo que não existe e por isso mostram vazio ou erro.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o contexto de 13/11/2026 aponta uso de `vagas.descricao`, `vagas.nivel` e `notificacoes_candidato.idempotency_key` sem coluna correspondente no schema. Reconferência: a migration antiga `20241231000000_saved_filters.sql` cria uma tabela que não aparece em `src/integrations/supabase/types.ts` (tratada em E097).
- **Escopo — fazer:**
  1. Para cada uma das 3 colunas: `rg -n` no `src/` e em `supabase/functions/` (arquivo:linha).
  2. No banco, somente leitura: conferir em `information_schema.columns` se a coluna existe.
- **Escopo — NÃO fazer:** não criar coluna; não alterar consulta.
- **Arquivos/objetos esperados:** `src/`, `supabase/functions/` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela coluna × existe no banco (sim/não) × arquivo:linha de uso
  - [ ] Resultado registrado no plano + decisão de fluxo: tudo existe → fechar CTX-03 e CTX-04 e pular E076; senão → E076
- **Evidência a anexar no fechamento:** saída do `rg` e das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E076 — Corrigir as consultas que usam colunas inexistentes

- **Rastreio:** CTX-03, CTX-04 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E075 · paralelizável com E081, E084
- **Objetivo de negócio:** as telas afetadas voltam a mostrar o dado certo.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista de usos vem de E075.
- **Escopo — fazer:**
  1. Em cada uso apontado, trocar a coluna inexistente pela coluna real equivalente do schema; se não houver equivalente, remover o campo da consulta e da tela.
- **Escopo — NÃO fazer:** não criar coluna no banco para "fazer funcionar" (seria migration: abrir etapa própria com aprovação).
- **Arquivos/objetos esperados:** os arquivos listados em E075.
- **Checklist de conclusão:**
  - [ ] `rg -n` das colunas marcadas "não existe" em E075 → 0 ocorrências no código tocado
  - [ ] Qualidade local
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Verificação em produção: cada tela afetada carrega sem erro de consulta no console de rede
  - [ ] Inventário atualizado: CTX-03, CTX-04 → resolvido (E076)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura das telas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E077 — Verificar valores de status usados no código fora das listas do banco

- **Rastreio:** CTX-05 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E003 e E051 · paralelizável com E063, E066, E075
- **Objetivo de negócio:** evitar que uma ação falhe porque o sistema tenta gravar um status que o banco recusa.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o contexto de 13/11/2026 lista valores de status escritos pelo código que não constam nas listas (enum) do banco.
- **Escopo — fazer:**
  1. No banco, somente leitura: listar os valores de cada enum de status.
  2. Reproduzir a lista da fonte com `rg` no `src/` e marcar, para cada valor, se o banco aceita.
- **Escopo — NÃO fazer:** não alterar enum; não alterar código.
- **Arquivos/objetos esperados:** `pg_enum` (leitura), `src/` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela valor × coluna × aceito pelo banco (sim/não) × arquivo:linha
  - [ ] Resultado registrado no plano + decisão de fluxo: tudo aceito → fechar CTX-05 e pular E078; senão → E078
- **Evidência a anexar no fechamento:** saída das consultas e do `rg`.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E078 — Corrigir os valores de status divergentes

- **Rastreio:** CTX-05 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`)
- **Onda / ordem:** Onda 3 · depois de E076 e E077 · paralelizável com E081, E084
- **Objetivo de negócio:** mudanças de status deixam de falhar por nome errado.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista vem de E077. Qual é o status "certo" quando não há equivalente é regra de negócio (CTX-06, decisão D27).
- **Escopo — fazer:**
  1. Para cada valor recusado com equivalente evidente no enum, trocar pelo valor do banco.
  2. Valor sem equivalente: não mexer; registrar em D27.
- **Escopo — NÃO fazer:** não acrescentar valor ao enum; não decidir regra de negócio.
- **Arquivos/objetos esperados:** os arquivos listados em E077.
- **Checklist de conclusão:**
  - [ ] Tabela valor antigo → valor novo anexada; valores sem equivalente listados em D27
  - [ ] Qualidade local
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Verificação em produção: uma mudança de status de cada tipo corrigido grava sem erro
  - [ ] Inventário atualizado: CTX-05 → resolvido (E078) ou parcial (pendente D27)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E079 — Verificar quais funções dispensam verificação de sessão

- **Rastreio:** QA-R9 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R9: `verify_jwt = false` em funções de negócio)
- **Onda / ordem:** Onda 3 · depois de E059 · paralelizável com E075, E077
- **Objetivo de negócio:** garantir que só as funções que precisam ser públicas (webhooks, candidatura) aceitam chamada sem login.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte classifica como P2 e aponta `supabase/config.toml`. Reconfirmar antes de mexer.
- **Escopo — fazer:**
  1. Listar em `supabase/config.toml` as funções com `verify_jwt = false`.
  2. Para cada uma, ler o `index.ts` e anotar: quem chama (webhook externo, página pública, agendador, usuário logado) e se há outra verificação no código.
  3. Marcar: "pública por necessidade" ou "deveria exigir sessão".
- **Escopo — NÃO fazer:** não alterar `config.toml`; não publicar a classificação detalhada neste repositório.
- **Arquivos/objetos esperados:** `supabase/config.toml`, `supabase/functions/*/index.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Contagem registrada: funções sem verificação de sessão e quantas "deveriam exigir"
  - [ ] Lista nominal entregue ao dono fora do repositório
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 "deveria exigir" → fechar QA-R9 e pular E080; senão → E080
- **Evidência a anexar no fechamento:** contagens.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E080 — Ajustar a verificação de sessão das funções

- **Rastreio:** QA-R9 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R9)
- **Onda / ordem:** Onda 3 · depois de E060 e E079 · paralelizável com E084, E085
- **Objetivo de negócio:** funções de uso interno passam a recusar quem não está logado.
- **Tipo:** edge function · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista "deveria exigir sessão" vem de E079; publicação pelo roteiro de E060.
- **Escopo — fazer:**
  1. Para cada função da lista, ligar `verify_jwt` em `config.toml` (ou acrescentar a checagem de sessão no código, se a função também atende chamada interna).
  2. Publicar pelo roteiro de E060.
  3. Testar cada função: sem sessão recusa; com sessão responde.
- **Escopo — NÃO fazer:** não alterar as funções marcadas "pública por necessidade".
- **Arquivos/objetos esperados:** `supabase/config.toml`, funções da lista.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da publicação
  - [ ] Estado anterior registrado: valor de `verify_jwt` de cada função alterada
  - [ ] PR mergeada na `main` e funções publicadas (versões registradas)
  - [ ] Para cada função: chamada sem sessão → HTTP 401; fluxo da tela correspondente em produção funciona
  - [ ] Inventário atualizado: QA-R9 → resolvido (E080)
- **Evidência a anexar no fechamento:** tabela função × status sem sessão × fluxo ok.
- **Rollback:** reverter a PR e republicar a versão anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E081 — Fixar a versão das dependências das edge functions

- **Rastreio:** QA-R5 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R5: imports não pinados)
- **Onda / ordem:** Onda 3 · depois de E060 · paralelizável com E076, E084, E085
- **Objetivo de negócio:** uma função não muda de comportamento sozinha porque uma biblioteca externa foi atualizada.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte cita `ai-assistant/index.ts:7` como exemplo de import sem versão.
- **Escopo — fazer:**
  1. `rg -n "from ['\"](https://|npm:|jsr:)" supabase/functions` e listar os imports sem versão exata.
  2. Fixar cada um na versão hoje resolvida (sem subir versão).
  3. Publicar pelo roteiro de E060.
- **Escopo — NÃO fazer:** não atualizar biblioteca; não mudar lógica.
- **Arquivos/objetos esperados:** `supabase/functions/**/index.ts`, `supabase/functions/_shared/*`.
- **Checklist de conclusão:**
  - [ ] Lista de imports sem versão exata → 0 após a mudança (saída do `rg` anexada)
  - [ ] `deno check` de cada função tocada sem erro (ou motivo registrado se indisponível)
  - [ ] PR mergeada na `main` e funções publicadas (versões registradas)
  - [ ] Verificação em produção: uma chamada real a 3 funções tocadas responde 2xx
  - [ ] Inventário atualizado: QA-R5 → resolvido (E081)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, status das chamadas.
- **Rollback:** reverter a PR e republicar a versão anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E082 — Verificar respostas de erro das edges sem cabeçalho CORS

- **Rastreio:** QA-R6 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R6)
- **Onda / ordem:** Onda 3 · depois de E002 · paralelizável com E079
- **Objetivo de negócio:** quando uma função falha, o usuário vê a mensagem de erro real em vez de "falha de rede".
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte aponta blocos `try/catch` que devolvem resposta sem `corsHeaders` em "várias" funções, sem listar quais.
- **Escopo — fazer:**
  1. Em cada `supabase/functions/*/index.ts`, localizar os `new Response(` dentro de `catch` e anotar os que não incluem os cabeçalhos CORS.
- **Escopo — NÃO fazer:** não corrigir aqui.
- **Arquivos/objetos esperados:** `supabase/functions/*/index.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Lista função × linha das respostas de erro sem CORS registrada (pode ser vazia)
  - [ ] Resultado registrado no plano + decisão de fluxo: vazia → fechar QA-R6 e pular E083; senão → E083
- **Evidência a anexar no fechamento:** a lista.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E083 — Corrigir as respostas de erro sem CORS

- **Rastreio:** QA-R6 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R6)
- **Onda / ordem:** Onda 3 · depois de E081 e E082 · paralelizável com E084, E085
- **Objetivo de negócio:** mensagens de erro das funções chegam à tela.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista vem de E082.
- **Escopo — fazer:**
  1. Acrescentar os cabeçalhos CORS já usados pela função a cada resposta de erro listada.
  2. Publicar pelo roteiro de E060.
- **Escopo — NÃO fazer:** não mudar a política de origem (isso é E086); não alterar a lógica de erro.
- **Arquivos/objetos esperados:** funções listadas em E082.
- **Checklist de conclusão:**
  - [ ] Lista de E082 reexecutada → vazia
  - [ ] PR mergeada na `main` e funções publicadas (versões registradas)
  - [ ] Verificação em produção: chamada inválida a uma função tocada devolve erro com cabeçalho `access-control-allow-origin` (cabeçalhos registrados)
  - [ ] Inventário atualizado: QA-R6 → resolvido (E083)
- **Evidência a anexar no fechamento:** link da PR, cabeçalhos da resposta.
- **Rollback:** reverter a PR e republicar a versão anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E084 — Corrigir corrida de canais e erros ignorados nas notificações em tempo real

- **Rastreio:** QA-R3, QA-R7 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linhas R3 e R7)
- **Onda / ordem:** Onda 3 · depois de E001 · paralelizável com E081, E085
- **Objetivo de negócio:** notificações não chegam duplicadas nem somem sem aviso.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte aponta corrida entre canais em `useRealtimeNotifications.ts:338` e retornos `{ error }` ignorados nas linhas 141/163/178. Reconferência: o arquivo tem hoje 413 linhas; as linhas citadas podem ter mudado.
- **Escopo — fazer:**
  1. Localizar o `useEffect` que cria os canais e garantir que o canal anterior é removido antes de criar outro e no desmonte.
  2. Em cada chamada ao banco do arquivo que descarta `error`, registrar o erro no `logger`.
  3. Teste unitário: montar e desmontar duas vezes resulta em 1 canal ativo.
- **Escopo — NÃO fazer:** não extrair o hook para serviço (refactor fora do item, ver D13); não mudar o texto das notificações.
- **Arquivos/objetos esperados:** `src/hooks/useRealtimeNotifications.ts` e seu teste.
- **Checklist de conclusão:**
  - [ ] Teste novo de montagem/desmontagem passa
  - [ ] Nenhuma chamada ao banco do arquivo descarta `error` (revisão linha a linha anexada)
  - [ ] Qualidade local
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Verificação em produção: trocar de página 5 vezes e gerar 1 notificação → aparece 1 vez
  - [ ] Inventário atualizado: QA-R3, QA-R7 → resolvido (E084)
- **Evidência a anexar no fechamento:** link da PR, saída do teste, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E085 — Validar o retorno de vagas em vez de forçar o tipo

- **Rastreio:** QA-R8 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R8)
- **Onda / ordem:** Onda 3 · depois de E001 · paralelizável com E081, E084
- **Objetivo de negócio:** se o banco devolver uma vaga em formato inesperado, a tela avisa em vez de quebrar mais adiante.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte cita `useVagas.ts:90` com `as unknown as VagaDB[]` sem validação. Reconferência de 31/12/2026: 6 ocorrências de `as unknown as` em `src/hooks/useVagas.ts`.
- **Escopo — fazer:**
  1. Criar o schema Zod de `VagaDB` e validar o retorno das consultas de listagem e detalhe.
  2. Em falha de validação: registrar no `logger` e devolver erro tratável pela tela.
- **Escopo — NÃO fazer:** não validar outros hooks; não mudar o formato de `VagaDB`.
- **Arquivos/objetos esperados:** `src/hooks/useVagas.ts`, schema novo ao lado dos tipos de vaga.
- **Checklist de conclusão:**
  - [ ] `rg -c "as unknown as VagaDB" src/hooks/useVagas.ts` → 0
  - [ ] Teste unitário: retorno inválido gera erro tratado
  - [ ] Qualidade local
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Verificação em produção: lista e detalhe de vagas carregam
  - [ ] Inventário atualizado: QA-R8 → resolvido (E085)
- **Evidência a anexar no fechamento:** link da PR, saída do teste, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E086 — Preparar a restrição de origem das edge functions

- **Rastreio:** OBS-AG-15 (`docs/agentes/regras-dominio.md` e `docs/agentes/banco.md`, observação sobre CORS das funções)
- **Onda / ordem:** Onda 3 · depois de E005 e E083 · paralelizável com E084, E085
- **Objetivo de negócio:** as funções passam a aceitar chamadas só dos endereços do próprio sistema.
- **Tipo:** edge function · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo (da fonte):** a fonte registra a política de origem das funções como pendência conhecida. Reconfirmar antes de mexer. Os endereços oficiais vêm de E005.
- **Escopo — fazer:**
  1. Centralizar a montagem dos cabeçalhos CORS em `_shared` com uma lista de origens lida de variável de ambiente.
  2. Manter abertas as funções que recebem webhook externo ou página pública, conforme D10.
  3. Abrir PR com o roteiro: criar a variável → publicar → testar → rollback.
- **Escopo — NÃO fazer:** não publicar; não escrever endereço de produção no código (fica na variável).
- **Arquivos/objetos esperados:** `supabase/functions/_shared/*`, `supabase/functions/*/index.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com a lista de funções restritas × abertas
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E087
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E087 — Aplicar a restrição de origem das edge functions

- **Rastreio:** OBS-AG-15 (`docs/agentes/regras-dominio.md`, `docs/agentes/banco.md`)
- **Onda / ordem:** Onda 3 · depois de E086 · paralelizável com E084, E085
- **Objetivo de negócio:** sites de terceiros deixam de conseguir usar as funções do sistema a partir do navegador de um usuário logado.
- **Tipo:** edge function · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo (da fonte):** ver E086.
- **Escopo — fazer:**
  1. Criar a variável de origens com o dono, mergear a PR de E086 e publicar pelo roteiro de E060.
  2. Testar a partir do endereço oficial e de uma origem não listada.
- **Escopo — NÃO fazer:** não restringir as funções marcadas como abertas em D10.
- **Arquivos/objetos esperados:** funções da PR de E086, variável de ambiente das funções.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da publicação
  - [ ] Estado anterior registrado: versões publicadas antes da mudança
  - [ ] PR mergeada na `main` e funções publicadas (versões registradas)
  - [ ] Requisição de origem não listada: resposta sem `access-control-allow-origin` para ela (cabeçalhos registrados)
  - [ ] Em produção, pelo endereço oficial: login, lista de vagas e uma ação de IA funcionam
  - [ ] Inventário atualizado: OBS-AG-15 → resolvido (E087)
- **Evidência a anexar no fechamento:** cabeçalhos, registro da aprovação.
- **Rollback:** republicar as versões anteriores das funções.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E088 — Verificar a Onda 3

- **Rastreio:** QA-R1, QA-R4, QA-R14, CTX-01, QA-R9 (amostra dos itens entregues na onda)
- **Onda / ordem:** Onda 3 · última etapa · depois de E065, E068, E071, E074, E076, E078, E080, E083, E084, E085, E087 · não paralelizável
- **Objetivo de negócio:** confirmar que as regras de acesso ficaram de pé e nada do uso diário quebrou.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** etapas puladas por resultado "0" na verificação contam como concluídas; bloqueadas por D02 ou D10 ficam registradas como bloqueadas.
- **Escopo — fazer:**
  1. Repetir as consultas de E063, E066 e E069 e o teste de E072.
  2. Percorrer em produção, com um usuário de cada papel: login, lista de vagas, mover um candidato de etapa, abrir notificações.
  3. Atualizar o CSV com o status das etapas E063–E087.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha reabre a etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] 4 reconferências registradas com resultado "ok" ou "reabrir Exxx"
  - [ ] Roteiro por papel registrado (4 papéis × 4 ações) sem erro
  - [ ] CSV atualizado: etapas E063–E087 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 4
- **Evidência a anexar no fechamento:** saída das consultas, tabela do roteiro, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
