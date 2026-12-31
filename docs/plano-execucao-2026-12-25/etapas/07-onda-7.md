# Onda 7 — E163 a E183

> Objetivo da onda: funcionalidades novas do plano de 26/07/2026 que ainda não começaram. **Todas nascem bloqueadas:** cada grupo só é executado depois de o dono responder a decisão indicada (D20, D21, D22, D30, D31 ou D33) em `../PLANO_200_ETAPAS.md`. Grupo sem decisão fica bloqueado e não impede os outros, salvo a dependência explícita de cada etapa.
>
> **Qualidade local** = `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` sem erro novo.
> **Fecho de front** = PR mergeada na `main` + deploy confirmado (id registrado) + verificação em produção descrita na etapa.
> **Par preparar/aplicar:** a etapa "preparar" abre a PR com migration, `types.ts` e rollback, sem merge e sem aplicar. A etapa "aplicar" só começa com a aprovação registrada e segue a ordem arquivo → PR → merge → deploy do código → apply. Testes sempre com dados fictícios.

### E163 — Preparar o score de engajamento e o filtro de inativos

- **Rastreio:** PM-16, PM-17 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapas 16 e 17), G-06 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 6: oxigenação do talent pool)
- **Onda / ordem:** Onda 7 · depois de E125 e E159 · paralelizável com E173
- **Objetivo de negócio:** a busca mostra primeiro quem está ativo e responde, não perfis parados há anos.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D20
- **Contexto mínimo (da fonte):** score 0–100 em `candidatos.engajamento_score`, combinando recência de login, resposta a convites, atualização de perfil e candidaturas; perfis sem sinal há N dias (configurável por empresa) saem do resultado padrão. Reconferência: não iniciado. D20 define os pesos e o N.
- **Escopo — fazer:**
  1. Migration: coluna do score, função de cálculo com os pesos de D20, configuração de N por empresa e parâmetro "incluir inativos" em `search_candidatos` (padrão: comportamento atual até E165).
  2. Rollback: versão anterior da função de busca e `drop` dos objetos novos.
- **Escopo — NÃO fazer:** não aplicar; não inventar pesos (vêm de D20); o sinal "resposta a convites" só entra quando E175 existir.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D20 registrada (quem/quando; pesos e N)
  - [ ] PR aberta, sem merge, com teste SQL do cálculo em 3 perfis fictícios
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E164
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E164 — Aplicar o score de engajamento e exibi-lo no card

- **Rastreio:** PM-16 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 16: aceite "score … exibido no card"), G-06 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 6)
- **Onda / ordem:** Onda 7 · depois de E163 · paralelizável com E173
- **Objetivo de negócio:** o recrutador vê no card quão "vivo" está cada talento.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D20
- **Contexto mínimo (da fonte):** ver E163. O recálculo diário é E166/E167; aqui o cálculo roda uma vez.
- **Escopo — fazer:**
  1. Mergear a PR de E163, aguardar o deploy e aplicar a migration; rodar o cálculo inicial.
  2. Mostrar o score no card de talento, com explicação curta dos sinais.
- **Escopo — NÃO fazer:** não ocultar ninguém ainda (E165).
- **Arquivos/objetos esperados:** objetos de E163, card de talento em `src/components/candidatos/`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: definição de `search_candidatos` antes
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] `select count(*) from candidatos where engajamento_score is null` → 0
  - [ ] Em produção: 3 perfis de teste com sinais diferentes mostram scores coerentes com os pesos de D20 (conta manual anexada)
  - [ ] Inventário atualizado: PM-16 → resolvido (E164; recálculo diário em E167)
- **Evidência a anexar no fechamento:** conta manual, id do deploy.
- **Rollback:** aplicar o SQL de rollback da PR de E163 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E165 — Ocultar inativos por padrão, com opção de incluir

- **Rastreio:** PM-17 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 17: aceite "busca padrão só mostra perfis vivos; contador de ocultos visível")
- **Onda / ordem:** Onda 7 · depois de E164 · paralelizável com E166
- **Objetivo de negócio:** menos tempo perdido abordando quem não responde.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D20
- **Contexto mínimo (da fonte):** ver E163.
- **Escopo — fazer:**
  1. A busca padrão passa a enviar "incluir inativos = não"; chave "incluir inativos" na tela.
  2. Mostrar "N perfis inativos ocultos".
- **Escopo — NÃO fazer:** não apagar nem arquivar perfis inativos.
- **Arquivos/objetos esperados:** `src/hooks/useTalentSearch.ts`, `TalentAdvancedFilters.tsx`.
- **Checklist de conclusão:**
  - [ ] Teste: padrão exclui inativo fictício; com a chave ligada ele aparece; contador correto
  - [ ] Qualidade local
  - [ ] Fecho de front: conferência das duas situações em produção (capturas)
  - [ ] Inventário atualizado: PM-17 → resolvido (E165)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, capturas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E166 — Preparar a rotina diária de oxigenação do banco de talentos

- **Rastreio:** PM-20 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 20: Oxigenação diária)
- **Onda / ordem:** Onda 7 · depois de E055 e E164 · paralelizável com E165
- **Objetivo de negócio:** o banco de talentos se mantém atualizado sozinho.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D20
- **Contexto mínimo (da fonte):** job agendado recalcula engajamento, aplica a regra de inativos e expira selos; aceite: execução diária registrada e idempotente.
- **Escopo — fazer:**
  1. Migration: função única da rotina (recalcular score, expirar selo "aberto a oportunidades"), com registro de cada execução, e o agendamento diário no padrão de E054.
  2. Rollback: remover agendamento e função.
- **Escopo — NÃO fazer:** não aplicar; a rotina não apaga nem anonimiza dado.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge; teste SQL: rodar a função duas vezes seguidas dá o mesmo estado
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E167
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E167 — Aplicar a rotina diária de oxigenação

- **Rastreio:** PM-20 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 20)
- **Onda / ordem:** Onda 7 · depois de E166 · paralelizável com E165
- **Objetivo de negócio:** scores e selos corretos todo dia, sem ação manual.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D20
- **Contexto mínimo (da fonte):** ver E166.
- **Escopo — fazer:**
  1. Mergear a PR de E166 e aplicar a migration.
  2. Conferir a primeira execução agendada.
- **Escopo — NÃO fazer:** não alterar a frequência sem nova aprovação.
- **Arquivos/objetos esperados:** `cron.job`, função da rotina.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: lista de agendamentos antes
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] 1 execução agendada `succeeded` e 1 linha no registro de execuções da rotina
  - [ ] Inventário atualizado: PM-20 → resolvido (E167); G-06 → resolvido (E164, E165, E167)
- **Evidência a anexar no fechamento:** registro do agendador, registro da aprovação.
- **Rollback:** `cron.unschedule` do job; aplicar o rollback da PR de E166.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E168 — Criar a campanha de reengajamento com opt-out

- **Rastreio:** PM-19 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 19: Reengajamento em massa)
- **Onda / ordem:** Onda 7 · depois de E157 e E167 · paralelizável com E165
- **Objetivo de negócio:** reativar talentos parados com um convite para atualizar o perfil.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D20
- **Contexto mínimo (da fonte):** campanha para inativos por e-mail/WhatsApp com link de atualização em 1 clique, "respeitando LGPD e opt-out"; aceite: campanha registrada, opt-out honrado, métricas de abertura. O registro de consentimento vem de E157. Se faltar tabela para registrar campanha/opt-out, parar e abrir o par preparar/aplicar com aprovação.
- **Escopo — fazer:**
  1. Função que monta a lista (inativos com consentimento de comunicação e sem opt-out), envia pelos serviços existentes com limite por execução e registra a campanha.
  2. Link de descadastro em toda mensagem; tela para o recrutador revisar a lista e confirmar o envio.
- **Escopo — NÃO fazer:** **não disparar campanha real nesta etapa** (o envio a pessoas reais é ação do dono, na tela, depois da entrega); não enviar a quem não tem consentimento registrado.
- **Arquivos/objetos esperados:** `supabase/functions/<nova>/index.ts`, tela de campanha.
- **Checklist de conclusão:**
  - [ ] Teste: contato com opt-out ou sem consentimento não entra na lista
  - [ ] Teste: descadastro pelo link remove o contato da próxima lista
  - [ ] PR mergeada na `main`, função publicada e deploy confirmado
  - [ ] Em produção: campanha de teste para 2 contatos fictícios registrada, com 1 descadastro honrado
  - [ ] Inventário atualizado: PM-19 → resolvido (E168)
- **Evidência a anexar no fechamento:** link da PR, registro da campanha de teste.
- **Rollback:** reverter a PR e despublicar a função.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E169 — Preparar a detecção de duplicados e a função de merge

- **Rastreio:** PM-21 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 21: Deduplicação de perfis)
- **Onda / ordem:** Onda 7 · depois de E167 · paralelizável com E165, E168
- **Objetivo de negócio:** um candidato, um perfil — com todo o histórico junto.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D33
- **Contexto mínimo (da fonte):** detecção por e-mail/telefone/hash de nome+empresa; merge com escolha do campo vencedor e preservação do histórico; aceite: merge não perde candidaturas nem comunicações. D33 define o que conta como duplicado e quem pode unir. Merge é difícil de desfazer.
- **Escopo — fazer:**
  1. Migration: consulta de pares suspeitos (regras de D33) e função de merge transacional que move candidaturas, comunicações, skills e avaliações para o perfil mantido e guarda uma cópia do perfil absorvido para reversão.
  2. Rollback: `drop` dos objetos; roteiro de reversão de um merge a partir da cópia.
- **Escopo — NÃO fazer:** não aplicar; nenhum merge automático (sempre confirmado por pessoa).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D33 registrada (quem/quando)
  - [ ] PR aberta, sem merge, com teste SQL: 2 perfis fictícios unidos → soma das candidaturas e comunicações preservada
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E170
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E170 — Aplicar a função de merge e entregar a tela

- **Rastreio:** PM-21 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 21)
- **Onda / ordem:** Onda 7 · depois de E169 · paralelizável com E165, E168
- **Objetivo de negócio:** o recrutador resolve duplicados em uma tela, escolhendo o que fica.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D33
- **Contexto mínimo (da fonte):** ver E169.
- **Escopo — fazer:**
  1. Mergear a PR de E169, aguardar o deploy e aplicar a migration.
  2. Tela: lista de pares suspeitos, comparação campo a campo, escolha do vencedor, confirmação em dois passos.
- **Escopo — NÃO fazer:** não unir perfis reais nesta etapa.
- **Arquivos/objetos esperados:** objetos de E169, tela nova em `src/pages/` com rota registrada.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Backup/estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Em produção: unir 2 perfis fictícios → candidaturas e comunicações somadas no perfil mantido; cópia do absorvido existe
  - [ ] Reversão do merge de teste executada com sucesso pelo roteiro
  - [ ] Inventário atualizado: PM-21 → resolvido (E170)
- **Evidência a anexar no fechamento:** contagens antes/depois, registro da aprovação.
- **Rollback:** reverter merges pelo roteiro; aplicar o rollback da PR de E169.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E171 — Preparar a tabela de recomendações por vaga

- **Rastreio:** PM-22 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 22: Recomendação proativa por vaga), G-07 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 7)
- **Onda / ordem:** Onda 7 · depois de E170 · paralelizável com E165, E168
- **Objetivo de negócio:** ao abrir uma vaga, o sistema já sugere quem do banco combina.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D30
- **Contexto mínimo (da fonte):** ao publicar a vaga, job assíncrono ranqueia o banco de talentos e grava `vaga_recomendacoes`; aceite: vaga nova exibe top-20 em até 5 minutos. D30 define se o ranqueamento usa IA (custo, sujeito ao teto de E159) ou só a busca por skills.
- **Escopo — fazer:**
  1. Migration: tabela `vaga_recomendacoes` (vaga, candidato, score, motivo, data) com acesso igual ao da vaga.
  2. Rollback: `drop table`.
- **Escopo — NÃO fazer:** não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D30 registrada (quem/quando; com ou sem IA)
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E172
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E172 — Aplicar as recomendações e ranquear ao publicar a vaga

- **Rastreio:** PM-22 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 22)
- **Onda / ordem:** Onda 7 · depois de E159 e E171 · paralelizável com E165, E168
- **Objetivo de negócio:** a lista de sugeridos é gerada sozinha quando a vaga abre.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D30
- **Contexto mínimo (da fonte):** ver E171.
- **Escopo — fazer:**
  1. Mergear a PR de E171 e aplicar a migration.
  2. Função que, na publicação da vaga, ranqueia os talentos ativos conforme D30 e grava os 20 primeiros, respeitando o teto de gasto.
- **Escopo — NÃO fazer:** não enviar convite automático; não usar campos sensíveis no ranqueamento (regra de E144).
- **Arquivos/objetos esperados:** tabela de E171, função de ranqueamento (edge ou banco, conforme D30).
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main`, migration aplicada e função publicada
  - [ ] Vaga de teste publicada → até 20 linhas em `vaga_recomendacoes` em até 5 minutos (horários registrados)
  - [ ] Teste do guardrail de E145 continua passando
- **Evidência a anexar no fechamento:** horários e contagem, registro da aprovação.
- **Rollback:** despublicar a função; aplicar o rollback da PR de E171.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E173 — Entregar o painel "Talentos sugeridos" na vaga

- **Rastreio:** PM-22 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 22: painel "Talentos sugeridos"), G-07 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 7)
- **Onda / ordem:** Onda 7 · depois de E172 · paralelizável com E165, E168
- **Objetivo de negócio:** o recrutador vê e age sobre as sugestões dentro da vaga.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D30
- **Contexto mínimo (da fonte):** ver E171.
- **Escopo — fazer:**
  1. Aba ou painel na página da vaga listando os sugeridos com score e motivo (componente de E142), com estados de carregando, vazio e erro.
- **Escopo — NÃO fazer:** não incluir "convidar" aqui (E175).
- **Arquivos/objetos esperados:** página de detalhe da vaga, hook novo de recomendações.
- **Checklist de conclusão:**
  - [ ] Teste: lista, vazio e erro renderizam
  - [ ] Qualidade local
  - [ ] Fecho de front: a vaga de teste de E172 mostra os sugeridos com score e motivo
  - [ ] Inventário atualizado: PM-22, G-07 → resolvido (E172, E173)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E174 — Preparar os convites rastreáveis

- **Rastreio:** PM-40 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 40: Convites rastreáveis, prioridade P0), G-05 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 9 e Etapa 20, gap 5)
- **Onda / ordem:** Onda 7 · depois de E172 · paralelizável com E173
- **Objetivo de negócio:** saber quantos talentos abordados respondem e em quanto tempo.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D31
- **Contexto mínimo (da fonte):** `convites` com estados enviado, visualizado, respondido, aceito, recusado; rastreio por pixel/redirect e página pública de resposta. D31 confirma o uso de rastreio de abertura e o texto de aviso ao candidato.
- **Escopo — fazer:**
  1. Migration: tabela `convites` (vaga, candidato, estado, datas, identificador público não adivinhável) com acesso igual ao da vaga.
  2. Rollback: `drop table`.
- **Escopo — NÃO fazer:** não aplicar; a página pública não pode permitir listar convites (só o do identificador recebido).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D31 registrada (quem/quando)
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E175
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E175 — Aplicar os convites e a página pública de resposta

- **Rastreio:** PM-40 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 40)
- **Onda / ordem:** Onda 7 · depois de E174 · paralelizável com E173
- **Objetivo de negócio:** o talento convidado responde com um clique e o recrutador vê o estado.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D31
- **Contexto mínimo (da fonte):** ver E174. Regras do projeto para rota pública: função pública com limite de requisições e sem expor dados além do necessário (`docs/agentes/regras-dominio.md`).
- **Escopo — fazer:**
  1. Mergear a PR de E174 e aplicar a migration.
  2. Ação "Convidar" no painel de sugeridos e na busca; envio pelos serviços existentes.
  3. Função pública com limite de requisições para registrar visualização e resposta; página pública de aceitar/recusar.
- **Escopo — NÃO fazer:** não enviar convite a talento real nesta etapa.
- **Arquivos/objetos esperados:** tabela de E174, função pública nova, rota pública nova, ação de convidar.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado, migration aplicada e função publicada
  - [ ] Convite de teste percorre enviado → visualizado → aceito, com datas gravadas
  - [ ] Identificador inválido na página pública devolve erro genérico, sem dados
- **Evidência a anexar no fechamento:** registro do convite de teste, registro da aprovação.
- **Rollback:** reverter a PR, despublicar a função e aplicar o rollback da PR de E174.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E176 — Exibir taxa de resposta e tempo médio no dashboard

- **Rastreio:** PM-40 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 40: aceite "dashboard exibe taxa de resposta e tempo médio reais"), G-05 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 5)
- **Onda / ordem:** Onda 7 · depois de E175 · paralelizável com E173
- **Objetivo de negócio:** medir a eficiência da abordagem ativa.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D31
- **Contexto mínimo (da fonte):** ver E174.
- **Escopo — fazer:**
  1. Indicadores no dashboard de analytics: convites enviados, taxa de resposta, tempo médio até a resposta, por período.
- **Escopo — NÃO fazer:** não exibir número estimado ou fixo; sem dados, mostrar estado vazio.
- **Arquivos/objetos esperados:** `src/hooks/useAdvancedAnalytics.ts`, `AdvancedAnalyticsPage`.
- **Checklist de conclusão:**
  - [ ] Teste: cálculo dos 3 indicadores com dados fictícios; estado vazio sem convites
  - [ ] Qualidade local
  - [ ] Fecho de front: números do dashboard = contagem manual dos convites de teste
  - [ ] Inventário atualizado: PM-40, G-05 → resolvido (E175, E176)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, conferência manual.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E177 — Preparar o fluxo de aprovação de vaga

- **Rastreio:** PM-36 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 36: Aprovação de vaga)
- **Onda / ordem:** Onda 7 · depois de E175 · paralelizável com E176
- **Objetivo de negócio:** vaga só vai ao ar depois de quem tem alçada aprovar.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo (da fonte):** fluxo requisição → aprovação → publicação, com histórico e notificação; aceite: vaga só publica após aprovação quando o fluxo está ativo. D21 define quem aprova e se o fluxo é obrigatório.
- **Escopo — fazer:**
  1. Migration: configuração "fluxo de aprovação ativo" por empresa, histórico de aprovação por vaga e trava no banco que impede publicar vaga não aprovada quando o fluxo está ativo.
  2. Rollback: remover trava, histórico e configuração.
- **Escopo — NÃO fazer:** não aplicar; não ativar o fluxo por padrão (vagas atuais não podem travar).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D21 registrada (quem/quando)
  - [ ] PR aberta, sem merge, com teste SQL: fluxo ativo + vaga não aprovada → publicação recusada; fluxo inativo → publica
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E178
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E178 — Aplicar o fluxo de aprovação de vaga na tela

- **Rastreio:** PM-36 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 36)
- **Onda / ordem:** Onda 7 · depois de E177 · paralelizável com E176
- **Objetivo de negócio:** pedir, aprovar e publicar vaga com histórico visível.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo (da fonte):** ver E177.
- **Escopo — fazer:**
  1. Mergear a PR de E177, aguardar o deploy e aplicar a migration.
  2. Tela: "enviar para aprovação", fila do aprovador, aprovar/recusar com motivo, histórico na vaga, notificação ao solicitante.
- **Escopo — NÃO fazer:** não ativar o fluxo em produção para a empresa real (quem ativa é o dono, na configuração).
- **Arquivos/objetos esperados:** objetos de E177, páginas de vaga e de configuração.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Com empresa de teste e fluxo ativo: vaga não aprovada não publica; aprovada publica; histórico mostra as duas ações
  - [ ] Com fluxo inativo: publicar vaga funciona como antes
  - [ ] Inventário atualizado: PM-36 → resolvido (E178)
- **Evidência a anexar no fechamento:** capturas, registro da aprovação.
- **Rollback:** aplicar o rollback da PR de E177 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E179 — Preparar os membros por vaga com regra de acesso

- **Rastreio:** PM-38 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 38: Permissões por vaga)
- **Onda / ordem:** Onda 7 · depois de E152 e E178 · paralelizável com E176
- **Objetivo de negócio:** definir, vaga por vaga, quem conduz, quem acompanha e quem só observa.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo (da fonte):** `vaga_membros` (owner, recrutador, gestor, observador) com acesso derivado; aceite: observador não consegue mover etapa. Muda as regras de acesso de vagas e candidaturas — parte de E065 e E152.
- **Escopo — fazer:**
  1. Migration: tabela `vaga_membros` e ajuste das políticas de `vagas` e `candidaturas` para considerar o vínculo, preservando o acesso atual de admin e de quem já é responsável (preenchimento inicial a partir dos responsáveis atuais).
  2. Rollback: políticas anteriores e `drop table`.
- **Escopo — NÃO fazer:** não aplicar; ninguém que acessa hoje pode perder acesso sem estar na lista aprovada.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com tabela papel na vaga × ação permitida
  - [ ] Estado anterior registrado: definição atual das políticas alteradas
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E180
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E180 — Aplicar os membros por vaga

- **Rastreio:** PM-38 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 38)
- **Onda / ordem:** Onda 7 · depois de E179 · paralelizável com E176
- **Objetivo de negócio:** o acesso por vaga passa a valer de verdade, e não só na tela.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo (da fonte):** ver E179.
- **Escopo — fazer:**
  1. Mergear a PR de E179, aguardar o deploy e aplicar a migration.
  2. Tela de membros na vaga (adicionar, mudar papel, remover).
  3. Roteiro por papel com usuários de teste.
- **Escopo — NÃO fazer:** não alterar papéis globais do sistema.
- **Arquivos/objetos esperados:** objetos de E179, página de detalhe da vaga.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Backup/estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Observador de teste: mover etapa é recusado pelo banco (erro registrado), não só escondido na tela
  - [ ] Admin, recrutador responsável e gestor responsável mantêm o acesso que tinham (roteiro registrado)
  - [ ] Inventário atualizado: PM-38 → resolvido (E180)
- **Evidência a anexar no fechamento:** resultado do roteiro, registro da aprovação.
- **Rollback:** aplicar o rollback da PR de E179 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E181 — Preparar o modo cego por vaga

- **Rastreio:** PM-50 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 50: D&I e currículo anonimizado)
- **Onda / ordem:** Onda 7 · depois de E145 e E180 · paralelizável com E176
- **Objetivo de negócio:** triagem inicial sem ver nome, foto, idade, gênero e escola, para reduzir viés.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D22
- **Contexto mínimo (da fonte):** modo que oculta os campos até a etapa configurada; relatório agregado de diversidade sem identificação individual; aceite: modo ativo esconde os campos em todas as telas do funil. D22 define os campos e até qual etapa.
- **Escopo — fazer:**
  1. Migration: configuração por vaga (modo cego ativo, etapa de revelação) e função de leitura de candidaturas que já devolve os campos mascarados quando o modo está ativo e a etapa não foi atingida.
  2. Rollback: remover função e colunas.
- **Escopo — NÃO fazer:** não aplicar; o relatório de diversidade não entra aqui (exige coletar dado sensível: fica como decisão em D22, sem etapa).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D22 registrada (quem/quando; campos e etapa)
  - [ ] PR aberta, sem merge, com teste SQL: modo ativo antes da etapa → campos mascarados; depois → visíveis
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E182
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E182 — Aplicar o modo cego nas telas do funil

- **Rastreio:** PM-50 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 50)
- **Onda / ordem:** Onda 7 · depois de E181 · paralelizável com E176
- **Objetivo de negócio:** o recrutador avalia primeiro a competência.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D22
- **Contexto mínimo (da fonte):** ver E181. O mascaramento vem do banco; a tela não recebe o dado oculto.
- **Escopo — fazer:**
  1. Mergear a PR de E181, aguardar o deploy e aplicar a migration.
  2. Kanban, lista, perfil na vaga e scorecard passam a ler pela função de E181 e mostram marcador "oculto até a etapa X".
  3. Opção "modo cego" na configuração da vaga.
- **Escopo — NÃO fazer:** não esconder só por CSS ou no cliente.
- **Arquivos/objetos esperados:** objetos de E181, telas do funil em `src/components/` e `src/pages/`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Vaga de teste em modo cego: nas 4 telas, a resposta de rede não contém nome, foto, idade, gênero nem escola do candidato de teste (inspeção registrada)
  - [ ] Após a etapa de revelação, os campos aparecem
  - [ ] Inventário atualizado: PM-50 → resolvido (E182), exceto relatório de diversidade (D22)
- **Evidência a anexar no fechamento:** inspeção de rede, registro da aprovação.
- **Rollback:** aplicar o rollback da PR de E181 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E183 — Verificar a Onda 7

- **Rastreio:** PM-16, PM-17, PM-19, PM-20, PM-21, PM-22, PM-36, PM-38, PM-40, PM-50 (itens da onda)
- **Onda / ordem:** Onda 7 · última etapa · depois de E165, E167, E168, E170, E173, E176, E178, E180, E182 · não paralelizável
- **Objetivo de negócio:** registrar o que foi entregue e o que continua esperando decisão do dono.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** esta etapa pode ser concluída com grupos bloqueados, desde que cada um esteja registrado com a decisão que falta.
- **Escopo — fazer:**
  1. Para cada grupo (engajamento, duplicados, recomendações, convites, aprovação/membros, modo cego): "entregue e verificado" ou "bloqueado por Dxx".
  2. Nos grupos entregues, repetir a verificação em produção da última etapa do grupo.
  3. Atualizar o CSV com o status das etapas E163–E182.
- **Escopo — NÃO fazer:** não decidir pelo dono; não corrigir nada aqui.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] Tabela dos 6 grupos com situação e, se bloqueado, a decisão que falta
  - [ ] Grupos entregues: verificação repetida com "ok" ou "reabrir Exxx"
  - [ ] CSV atualizado: etapas E163–E182 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 8
- **Evidência a anexar no fechamento:** a tabela, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
