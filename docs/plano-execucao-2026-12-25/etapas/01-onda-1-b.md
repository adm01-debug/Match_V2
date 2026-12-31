# Onda 1 (parte B) — E017 a E036

> Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`. "Qualidade local" = `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` sem erro novo, com a saída anexada.

### E017 — Alinhar a tela do Google Calendar ao resultado da verificação

- **Rastreio:** AE-12-GC (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §12), RD-ENT-01 (`docs/ROADMAP.md` §Entregue)
- **Onda / ordem:** Onda 1 · depois de E016 · paralelizável com E014, E018
- **Objetivo de negócio:** a opção de agenda do Google mostra só o que realmente acontece.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para o caminho seguro (D05 decide a integração real)
- **Contexto mínimo (da fonte):** `src/services/googleCalendarService.ts` devolve "Google Calendar not configured"; o que o componente grava sai de E016.
- **Escopo — fazer:**
  1. Se E016 = "simulado": mostrar estado fixo "Indisponível — integração não configurada" e remover a simulação.
  2. Se E016 = "persiste": manter o que persiste e retirar qualquer aviso de "conectado" que não dependa de resposta do Google.
- **Escopo — NÃO fazer:** não implementar OAuth; não tocar nos outros conectores.
- **Arquivos/objetos esperados:** `src/components/settings/GoogleCalendarConnect.tsx`.
- **Checklist de conclusão:**
  - [ ] `rg -n "conectado" src/components/settings/GoogleCalendarConnect.tsx` só devolve linhas condicionadas a resposta real (trecho citado) ou 0 ocorrências
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: o conector não muda para "conectado" sem credencial (captura)
  - [ ] Inventário atualizado: AE-12-GC → resolvido (E017) como "tela honesta"
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E018 — Bloquear o "salvar" de SSO que não persiste

- **Rastreio:** AE-13-SSO (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13 e "O que depende de configuração externa")
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E014, E015, E019
- **Objetivo de negócio:** o administrador não sai da tela achando que o login único da empresa está ativo.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para o caminho seguro (D06 decide o SSO real)
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: em `src/components/admin/SSOSettings.tsx:15` o botão salvar só exibe "Configuração SSO salva"; nada é gravado. O `README.md` anuncia "SSO (SAML 2.0 / OIDC)".
- **Escopo — fazer:**
  1. Desabilitar o formulário e o botão, com o texto "SSO ainda não disponível".
  2. Remover o aviso de sucesso.
- **Escopo — NÃO fazer:** não implementar SAML/OIDC; não alterar o README (E030).
- **Arquivos/objetos esperados:** `src/components/admin/SSOSettings.tsx`.
- **Checklist de conclusão:**
  - [ ] `rg -c "Configuração SSO salva" src/components/admin/SSOSettings.tsx` → 0
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: o botão salvar de SSO está desabilitado (captura)
  - [ ] Inventário atualizado: AE-13-SSO → resolvido (E018) como "tela honesta"; SSO real segue em D06
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E019 — Bloquear o "salvar" de privacidade e retenção que não persiste

- **Rastreio:** AE-13-GDPR (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13: GDPR/LGPD Consent, Data Retention Settings, GDPR Service)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E014, E015, E018
- **Objetivo de negócio:** a empresa para de registrar, só na tela, uma política de privacidade que o sistema não aplica.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para o caminho seguro (D07 decide a implementação real, E153–E157)
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: em `src/components/admin/GDPRConsent.tsx:13-14` e `:56` os botões "Salvar Preferências" e "Atualizar Política" só exibem aviso; `src/services/gdprService.ts` devolve valores fixos e não exporta nem exclui dado algum.
- **Escopo — fazer:**
  1. Desabilitar os dois botões, com o texto "Em implantação — nada é gravado ainda".
  2. Remover os dois avisos de sucesso.
- **Escopo — NÃO fazer:** não implementar exportação, exclusão, consentimento ou retenção (E153–E157); não alterar `gdprService.ts`.
- **Arquivos/objetos esperados:** `src/components/admin/GDPRConsent.tsx`.
- **Checklist de conclusão:**
  - [ ] `rg -c "Preferências de privacidade salvas|Política de retenção atualizada" src/components/admin/GDPRConsent.tsx` → 0
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: os dois botões estão desabilitados (captura)
  - [ ] Inventário atualizado: AE-13-GDPR → parcial (E019 tela honesta; conclusão em E157)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E020 — Verificar onde a marca white label é gravada e quem a lê

- **Rastreio:** AE-13-WL (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13 e §16 `useWhiteLabel`)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E016
- **Objetivo de negócio:** saber se a marca configurada pelo administrador vale para todos os usuários ou só para o navegador dele.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `src/hooks/useWhiteLabel.ts:25-41` lê e grava em `localStorage`. Existe a tabela `empresa_branding` em `src/integrations/supabase/types.ts`, usada pela página de carreiras. `⚠ confirmar na execução` se algum outro ponto lê a configuração local.
- **Escopo — fazer:**
  1. `rg -n "useWhiteLabel" src` e listar os consumidores.
  2. `rg -n "empresa_branding" src supabase/functions` e listar quem grava e quem lê.
- **Escopo — NÃO fazer:** não alterar código.
- **Arquivos/objetos esperados:** `src/hooks/useWhiteLabel.ts`, `src/components/admin/WhiteLabelSettings.tsx` (leitura).
- **Checklist de conclusão:**
  - [ ] Lista de consumidores de `useWhiteLabel` e de `empresa_branding` registrada
  - [ ] Conclusão binária: "marca do Admin é só local" ou "marca do Admin chega ao banco"
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E021 com o caminho correspondente
- **Evidência a anexar no fechamento:** saída dos dois comandos.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E021 — Corrigir a tela de white label conforme a verificação

- **Rastreio:** AE-13-WL (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13)
- **Onda / ordem:** Onda 1 · depois de E020 · paralelizável com E018, E019
- **Objetivo de negócio:** "Configurações de marca salvas" passa a significar que a marca vale para a empresa.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** ver E020; `src/components/admin/WhiteLabelSettings.tsx:15-17` salva pelo hook e exibe o aviso.
- **Escopo — fazer:**
  1. Se E020 = "só local": gravar e ler pela tabela `empresa_branding` (já existente), respeitando a política de acesso dela; se a política não permitir, parar e registrar (vira etapa de banco fora desta).
  2. Se não for possível sem mudança de banco: trocar o aviso por "Salvo apenas neste navegador".
- **Escopo — NÃO fazer:** não criar tabela, coluna ou política; não redesenhar a tela.
- **Arquivos/objetos esperados:** `src/hooks/useWhiteLabel.ts`, `src/components/admin/WhiteLabelSettings.tsx`.
- **Checklist de conclusão:**
  - [ ] Ou `rg -c "localStorage" src/hooks/useWhiteLabel.ts` → 0, ou o aviso da tela contém "apenas neste navegador" (trecho citado)
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: marca salva em um navegador aparece (ou não, conforme o caminho) em outro navegador com outro usuário (resultado registrado)
  - [ ] Inventário atualizado: AE-13-WL → resolvido (E021)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, resultado do teste entre navegadores.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E022 — Ligar o dashboard de SLA do Admin às consultas reais

- **Rastreio:** AE-13-SLA (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13: SLA Dashboard)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E014, E023
- **Objetivo de negócio:** o administrador deixa de ver "15 em triagem, 3 em risco" inventados e passa a ver os atrasos reais.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `SLADashboard` em `src/components/admin/SLAConfig.tsx:46-51` usa a lista fixa `mockData`. Já existem as RPCs `hr_funnel_sla` e `hr_sla_overdue_list` (migrations `20260726192651` e `20260726193022`) e a aba "SLA de Resposta" em `src/components/analytics/FunnelSlaTab.tsx`.
- **Escopo — fazer:**
  1. Trocar `mockData` pela mesma consulta usada em `FunnelSlaTab.tsx`.
  2. Tratar carregando, erro e vazio.
- **Escopo — NÃO fazer:** não alterar as RPCs; não mexer no formulário `SLAConfig` do mesmo arquivo.
- **Arquivos/objetos esperados:** `src/components/admin/SLAConfig.tsx`.
- **Checklist de conclusão:**
  - [ ] `rg -c "mockData" src/components/admin/SLAConfig.tsx` → 0
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: os totais do painel = resultado de `select * from hr_funnel_sla(30, 48)` no mesmo momento (os dois registrados)
  - [ ] Inventário atualizado: AE-13-SLA → resolvido (E022)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, comparação tela × consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E023 — Remover o gráfico com dados fixos do portal do gestor

- **Rastreio:** PM-35 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 35: "nenhum import de mock"), G-08 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E022, E024
- **Objetivo de negócio:** o gestor não vê mais uma curva de progresso que não é dele.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: vagas, candidatos e entrevistas do portal já vêm de `src/hooks/useHiringManagerData.ts`; resta `progressData`, importado de `hiringManagerMockData.ts` em `src/components/hiring-manager/HiringManagerSidebar.tsx:10,58`. O arquivo de mock ainda exporta `mockVagas`, `mockCandidatos` e `mockEntrevistas`.
- **Escopo — fazer:**
  1. Alimentar o gráfico com dado real derivado de `useHiringManagerData` ou, se não houver série real, remover o gráfico.
  2. Mover os tipos `ManagerVaga`, `ManagerCandidato` e `ManagerEntrevista` para um arquivo de tipos e apagar `hiringManagerMockData.ts`.
- **Escopo — NÃO fazer:** não mexer na regra de acesso do gestor (E151/E152).
- **Arquivos/objetos esperados:** `src/components/hiring-manager/HiringManagerSidebar.tsx`, `src/components/hiring-manager/hiringManagerMockData.ts` (remoção), `src/hooks/useHiringManagerData.ts` e os 2 componentes que importam os tipos.
- **Checklist de conclusão:**
  - [ ] `rg -n "hiringManagerMockData|progressData" src` → 0 ocorrências
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: o portal do gestor abre sem erro e sem gráfico de dados fixos (captura)
  - [ ] Inventário atualizado: PM-35 → parcial (E023; regra de acesso em E152)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E024 — Ligar o botão Exportar do Analytics avançado

- **Rastreio:** PM-44 (etapa 44), PM-47 (etapa 47: "export respeita filtros ativos") de `docs/PLANO_MELHORIAS_50_ETAPAS.md`
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E022, E023
- **Objetivo de negócio:** o botão Exportar da tela de indicadores passa a entregar um arquivo.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma (relatório agendado por e-mail fica em D26)
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `src/pages/AdvancedAnalyticsPage.tsx:60` tem `<Button variant="outline">…Exportar</Button>` sem `onClick`. Já existem `src/services/exportService.ts` e `src/hooks/useExportData.ts`.
- **Escopo — fazer:**
  1. Ligar o botão ao export CSV existente, com os dados do período selecionado.
  2. Desabilitar o botão enquanto carrega ou quando não há dado.
- **Escopo — NÃO fazer:** não criar agendamento de relatório; não adicionar formato novo.
- **Arquivos/objetos esperados:** `src/pages/AdvancedAnalyticsPage.tsx`.
- **Checklist de conclusão:**
  - [ ] O botão tem `onClick` (trecho citado com arquivo:linha)
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: clicar em Exportar baixa um CSV cujo número de linhas corresponde ao período escolhido (arquivo anexado)
  - [ ] Inventário atualizado: PM-47 → parcial (E024; agendamento em D26)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, CSV.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E025 — Verificar a origem de cada número do Analytics avançado

- **Rastreio:** PM-44 (etapa 44: "zero mock; números batem com consulta manual"), G-02 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 15)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E020, E027
- **Objetivo de negócio:** confirmar que nenhum indicador mostrado ao cliente é estimado ou fixo.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte apontava a página como "100% hardcoded". Reconferência de 31/12/2026: a página usa `src/hooks/useAdvancedAnalytics.ts` (comentado "Etapa 44"), que consulta o banco. `⚠ confirmar na execução` de onde saem `costPerHireData` e `qualityOfHire`: não foi localizada tabela de custo.
- **Escopo — fazer:**
  1. Para cada campo devolvido pelo hook, registrar a tabela e a fórmula.
  2. Marcar os campos sem fonte no banco.
  3. Comparar 2 indicadores com consulta manual ao banco no mesmo período.
- **Escopo — NÃO fazer:** não alterar o hook.
- **Arquivos/objetos esperados:** `src/hooks/useAdvancedAnalytics.ts`, `src/components/analytics/*` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela campo × fonte × fórmula registrada
  - [ ] Lista de campos sem fonte real registrada (pode ser vazia)
  - [ ] 2 indicadores comparados com consulta manual (valores registrados)
  - [ ] Resultado registrado no plano + decisão de fluxo: lista vazia → fechar PM-44 após E024; senão → E026
- **Evidência a anexar no fechamento:** tabela, saída das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E026 — Mostrar "N/D" onde o Analytics não tem fonte real

- **Rastreio:** PM-44, G-02
- **Onda / ordem:** Onda 1 · depois de E024 e E025 · paralelizável com E028
- **Objetivo de negócio:** o cliente que conferir um número não encontra diferença entre a tela e o banco.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a página já exibe "N/D" para KPI nulo (`AdvancedAnalyticsPage.tsx:31-32`); falta aplicar o mesmo aos campos sem fonte apontados em E025.
- **Escopo — fazer:**
  1. Fazer o hook devolver nulo/lista vazia para cada campo sem fonte.
  2. Garantir que os gráficos mostram estado vazio nesses casos.
- **Escopo — NÃO fazer:** não criar tabela de custos; não inventar fórmula.
- **Arquivos/objetos esperados:** `src/hooks/useAdvancedAnalytics.ts`, componentes de `src/components/analytics/` apontados em E025.
- **Checklist de conclusão:**
  - [ ] Para cada campo sem fonte de E025: o hook não devolve número (trecho citado)
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: os indicadores sem fonte aparecem como "N/D" ou vazio (captura)
  - [ ] Inventário atualizado: PM-44 → resolvido (E024, E026); G-02 → parcial (funil em E131)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E027 — Verificar se a importação de perfil do LinkedIn é real

- **Rastreio:** AR-2.1-LI (`audit_report.md` §2.1: Parser de Currículo IA, ação "Import LinkedIn")
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E025
- **Objetivo de negócio:** saber se o recrutador que cola um endereço do LinkedIn recebe dados daquele perfil ou dados fabricados.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** existe `src/components/candidatos/LinkedInImportDialog.tsx` com passos `input → preview → done`; `linkedinService` devolve "LinkedIn API not configured". `⚠ confirmar na execução` de onde vem o conteúdo do passo `preview`.
- **Escopo — fazer:**
  1. Ler o diálogo e o hook que ele usa; registrar a origem dos dados do `preview`.
  2. Registrar se há chamada de rede e para onde.
- **Escopo — NÃO fazer:** não alterar código.
- **Arquivos/objetos esperados:** `src/components/candidatos/LinkedInImportDialog.tsx` e o hook importado por ele (leitura).
- **Checklist de conclusão:**
  - [ ] Origem dos dados do `preview` registrada com arquivo:linha
  - [ ] Conclusão binária: "dados reais do perfil" ou "dados não vêm do LinkedIn"
  - [ ] Resultado registrado no plano + decisão de fluxo: reais → fechar AR-2.1-LI; senão → E028
- **Evidência a anexar no fechamento:** trechos citados.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E028 — Ocultar ou rotular a importação do LinkedIn conforme a verificação

- **Rastreio:** AR-2.1-LI (`audit_report.md` §2.1)
- **Onda / ordem:** Onda 1 · depois de E027 · paralelizável com E026
- **Objetivo de negócio:** nenhum candidato é cadastrado com dados que não são dele.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para o caminho seguro (D04 decide a integração real)
- **Contexto mínimo (da fonte):** ver E027. Só executar se E027 concluir "dados não vêm do LinkedIn".
- **Escopo — fazer:**
  1. Remover a entrada de UI que abre o diálogo (ou trocá-la por colar o texto do perfil para o parser de currículo, se esse caminho já existir).
  2. Remover o diálogo se ficar sem uso.
- **Escopo — NÃO fazer:** não fazer scraping do LinkedIn; não chamar API não contratada.
- **Arquivos/objetos esperados:** `src/components/candidatos/LinkedInImportDialog.tsx` e o componente que o abre (`⚠ confirmar` em E027).
- **Checklist de conclusão:**
  - [ ] `rg -n "LinkedInImportDialog" src` → 0 ocorrências, ou o diálogo só usa texto colado pelo usuário (trecho citado)
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Em produção: não existe mais ação que gere candidato a partir de um endereço do LinkedIn (captura)
  - [ ] Inventário atualizado: AR-2.1-LI → resolvido (E028)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E029 — Remover o publicador multicanal sem uso

- **Rastreio:** AR-2.2-MC (`audit_report.md` §2.2: Multi-Channel Publisher ✅), PM-32 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 32)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E023, E028
- **Objetivo de negócio:** some do código uma tela pronta para "publicar no LinkedIn e no Indeed" que só devolveria falha.
- **Tipo:** limpeza · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para a remoção (D04 decide se o multiposting real será construído)
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `src/components/vagas/MultiChannelJobPublisher.tsx` só é referenciado por `src/components/vagas/index.ts`; nenhuma página ou rota o usa. Os conectores que ele chamaria são vazios. `e2e/job-publisher.spec.ts` só abre as páginas de vagas.
- **Escopo — fazer:**
  1. Reconfirmar que não há uso: `rg -n "MultiChannelJobPublisher" src e2e`.
  2. Remover o componente, a pasta `src/components/vagas/publisher/` e a exportação em `index.ts`.
- **Escopo — NÃO fazer:** não apagar `src/services/jobBoardService.ts` nem os serviços dos portais (dependem de D04); não apagar a spec e2e.
- **Arquivos/objetos esperados:** `src/components/vagas/MultiChannelJobPublisher.tsx`, `src/components/vagas/publisher/`, `src/components/vagas/index.ts`.
- **Checklist de conclusão:**
  - [ ] `rg -n "MultiChannelJobPublisher" src` → 0 ocorrências
  - [ ] `npm run build` termina sem erro
  - [ ] Qualidade local sem erro novo
  - [ ] PR mergeada na `main` + deploy confirmado (id registrado)
  - [ ] Inventário atualizado: AR-2.2-MC → resolvido (E029, removido); PM-32 → bloqueado por D04
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída do build.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E030 — Corrigir integrações e SSO anunciados no README

- **Rastreio:** RD-ENT-01, RD-ENT-02 (`docs/ROADMAP.md` §Entregue), AE-13-SSO, OBS-AG-24 (`docs/agentes/servicos.md` §Job boards e calendários: "não afirme que alguma está ativa")
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E031, E032, E033
- **Objetivo de negócio:** quem lê a página inicial do repositório (público) não encontra promessa de integração que não existe.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `README.md` lista "SSO (SAML 2.0 / OIDC)", "Job Boards: LinkedIn, Indeed, Catho, Vagas.com.br, InfoJobs" e "Calendários: Google Calendar, Outlook Calendar" como funcionalidades. Reconferência: todas são estrutura sem integração.
- **Escopo — fazer:**
  1. Mover esses itens para uma seção "Planejado (não disponível)".
  2. Não acrescentar nada que não esteja no código.
- **Escopo — NÃO fazer:** não reescrever o README inteiro; não mexer nos selos de versão.
- **Arquivos/objetos esperados:** `README.md`.
- **Checklist de conclusão:**
  - [ ] As linhas de SSO, job boards e calendários aparecem só sob o título "Planejado (não disponível)" (trecho citado)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-24 → resolvido (E030)
- **Evidência a anexar no fechamento:** link da PR, diff.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E031 — Atualizar o ROADMAP com o estado reconferido

- **Rastreio:** MP-C3, MP-M10 (`docs/MELHORIAS_PENDENTES.md` §3), RD-ENT-01, RD-ENT-02, RD-ENT-03, RD-ENT-04 (`docs/ROADMAP.md` §Entregue)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E030, E032, E033
- **Objetivo de negócio:** o roteiro do produto volta a dizer a verdade sobre o que está entregue.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `docs/ROADMAP.md` (11/07/2026) marca como entregues as integrações de calendário, Slack/Teams e job boards, o workflow de acessibilidade e o PDF de auditoria automático; e mantém como pendentes itens da Wave 1 e 2 que a reconferência de 31/12/2026 achou feitos (lista no apêndice "Excluídos" do plano).
- **Escopo — fazer:**
  1. Desmarcar as quatro linhas de "Entregue" que não se sustentam, com nota "estrutura sem integração".
  2. Marcar como feitos os itens das Waves listados como resolvidos no apêndice "Excluídos".
  3. Atualizar a tabela de métricas com os valores medidos: `any` 4, `console.*` 2, arquivos com cor fixa 3, especificações E2E 36.
- **Escopo — NÃO fazer:** não acrescentar itens novos ao roteiro; não alterar datas das Waves.
- **Arquivos/objetos esperados:** `docs/ROADMAP.md`.
- **Checklist de conclusão:**
  - [ ] `rg -n "\[x\] (Google Calendar|LinkedIn)" docs/ROADMAP.md` → 0 ocorrências
  - [ ] Tabela de métricas com os 4 valores acima
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: MP-C3 → resolvido (E031); RD-ENT-01, RD-ENT-02, RD-ENT-03 → resolvido (E031)
- **Evidência a anexar no fechamento:** link da PR, diff.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E032 — Corrigir contagens e contradições em docs/agentes

- **Rastreio:** OBS-AG-21 (`docs/agentes/mapa-repo.md` §Mapa rápido × `docs/agentes/banco.md` §Edge functions × `docs/agentes/contexto-autonomo.md`)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E030, E031, E033
- **Objetivo de negócio:** o agente que seguir o mapa do repositório não parte de números errados.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `mapa-repo.md` diz "27 edge functions" e "`scripts/`: só `setup.sh` e `deploy.sh` (não há pasta `scripts/ci/`)"; `banco.md` diz 25 funções; `contexto-autonomo.md` descreve `scripts/ai-context/`, `scripts/inventario/` e `scripts/regras_negocio/`. Reconferência: 25 funções e as quatro pastas de scripts existem.
- **Escopo — fazer:**
  1. Corrigir em `mapa-repo.md` a contagem de funções e a linha de `scripts/`.
  2. Conferir as demais contagens do arquivo com `ls … | wc -l` e corrigir as divergentes.
- **Escopo — NÃO fazer:** não tocar em `AGENTS.md` nem em `github-ci.md` (E008).
- **Arquivos/objetos esperados:** `docs/agentes/mapa-repo.md`.
- **Checklist de conclusão:**
  - [ ] Cada número do arquivo = saída do comando correspondente (tabela número × comando × saída anexada)
  - [ ] `rg -c "não há pasta" docs/agentes/mapa-repo.md` → 0
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-21 → resolvido (E032)
- **Evidência a anexar no fechamento:** link da PR, tabela de conferência.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E033 — Marcar auditorias e planos antigos como histórico

- **Rastreio:** OBS-AG-22 (`AGENTS.md` §Onde olhar primeiro: "são histórico … e podem contradizer"), MP-M10 (`docs/MELHORIAS_PENDENTES.md` §3 Médio)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E030, E032
- **Objetivo de negócio:** ninguém toma "10/10, aprovado sem restrições" de julho como retrato de hoje.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** as auditorias de `docs/` se contradizem: `MELHORIAS_PENDENTES.md` (texto datado 13/11/2026, commit de 11/07/2026) conta 41 `any`; `AUDITORIA_CODIGO_360.md` (13/07/2026) conta 0; hoje são 4. `AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` afirma "todas as 400+ funcionalidades implementadas".
- **Escopo — fazer:**
  1. Inserir no topo de cada `docs/AUDITORIA_*.md`, `docs/MELHORIAS_PENDENTES.md`, `docs/PLANO_MELHORIAS_50_ETAPAS.md`, `docs/BENCHMARK_GEEKHUNTER.md`, `docs/COMPLETE_INVENTORY.md`, `docs/SYSTEM_FEATURES.md` e `docs/LEVANTAMENTO_FUNCIONALIDADES_COMPLETO.md` uma linha: "Documento histórico de <data do commit>. Estado atual: `docs/plano-execucao-2026-12-25/`".
  2. Atualizar `docs/index.md` apontando o plano como referência vigente.
- **Escopo — NÃO fazer:** não editar o conteúdo dos documentos; não apagar nenhum (as cópias duplicadas saem em E034).
- **Arquivos/objetos esperados:** os 10 arquivos acima em `docs/` e `docs/index.md`.
- **Checklist de conclusão:**
  - [ ] `rg -l "Documento histórico de" docs/*.md | wc -l` ≥ 10
  - [ ] `rg -c "plano-execucao-2026-12-25" docs/index.md` ≥ 1
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-22 → parcial (E033; reconciliação final em E196); MP-M10 → parcial (E031, E033; fecha em E191)
- **Evidência a anexar no fechamento:** link da PR, saída dos comandos.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E034 — Remover as cópias duplicadas do relatório de auditoria

- **Rastreio:** OBS-AG-19 (`docs/agentes/mapa-repo.md` §Lixo conhecido na raiz: `audit_report.md`), RD-ENT-04 (`docs/ROADMAP.md` §Entregue → Documentação: "`audit_report.pdf` gerado automaticamente")
- **Onda / ordem:** Onda 1 · depois de E033 · paralelizável com E035
- **Objetivo de negócio:** fica uma só cópia do relatório antigo, marcada como histórica.
- **Tipo:** limpeza · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `audit_report.md`, `docs/audit_report.md` e `docs/AUDITORIA_ENTERPRISE_PEOPLE_LOVERS.md` são idênticos byte a byte (mesmo md5). `.github/workflows/generate-audit-pdf.yml` dispara em mudanças de `audit_report.md` na raiz; não existe `audit_report.pdf` no repositório.
- **Escopo — fazer:**
  1. Apagar `audit_report.md` (raiz) e `docs/audit_report.md`; manter `docs/AUDITORIA_ENTERPRISE_PEOPLE_LOVERS.md`.
  2. Corrigir as referências a esses dois caminhos em `docs/`.
- **Escopo — NÃO fazer:** não editar nem apagar o workflow (é R3: E048).
- **Arquivos/objetos esperados:** `audit_report.md`, `docs/audit_report.md` (remoção); referências em `docs/*.md`.
- **Checklist de conclusão:**
  - [ ] `ls audit_report.md docs/audit_report.md 2>/dev/null | wc -l` → 0
  - [ ] `rg -n "audit_report\.md" docs --glob '!plano-execucao-2026-12-25/**'` → 0 ocorrências
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: RD-ENT-04 → parcial (E034; workflow em E048)
- **Evidência a anexar no fechamento:** link da PR, saída dos comandos.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E035 — Remover os arquivos-resíduo da raiz

- **Rastreio:** OBS-AG-19, OBS-AG-20 (`docs/agentes/mapa-repo.md` §Lixo conhecido na raiz e §Comandos)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E034
- **Objetivo de negócio:** a raiz do repositório público deixa de carregar saídas de varredura e um script de teste apontado para outro banco.
- **Tipo:** limpeza · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte lista como lixo: `has_cors.txt`, `has_jwt.txt`, `has_options.txt`, `has_try_catch.txt`, `rls_enabled.txt`, `tables_created.txt`, `security_definer.txt`, `find_no_rls.py`, `test-supabase.mjs`, `bun.lock`, `bun.lockb`. Nenhum workflow usa bun.
- **Escopo — fazer:**
  1. Reconfirmar que nada referencia os 11 arquivos: `rg -n "has_cors|has_jwt|has_options|has_try_catch|rls_enabled\.txt|tables_created|security_definer\.txt|find_no_rls|test-supabase|bun\.lock" --glob '!docs/**' .`
  2. Apagar os 11 arquivos.
- **Escopo — NÃO fazer:** não apagar `package-lock.json`; não tocar em `audit_report.md` (E034); não mexer em `Dockerfile*`, `k8s/`, `terraform/` (E184).
- **Arquivos/objetos esperados:** os 11 arquivos listados (remoção).
- **Checklist de conclusão:**
  - [ ] `ls has_*.txt rls_enabled.txt tables_created.txt security_definer.txt find_no_rls.py test-supabase.mjs bun.lock bun.lockb 2>/dev/null | wc -l` → 0
  - [ ] `npm ci && npm run build` terminam sem erro
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-19, OBS-AG-20 → resolvido (E034, E035)
- **Evidência a anexar no fechamento:** link da PR, saída dos comandos.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E036 — Verificar a Onda 1 em produção

- **Rastreio:** AE-12-LI, AE-13-SSO, AE-13-GDPR, AE-13-SLA, PM-35, PM-44 (amostra dos itens entregues na onda)
- **Onda / ordem:** Onda 1 · última etapa · depois de E005, E010, E013–E015, E017–E019, E021–E023, E026, E028, E029 · não paralelizável
- **Objetivo de negócio:** confirmar, no sistema em uso, que nenhuma tela da onda mostra algo falso.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a trilha de deploy válida vem de E005. Etapas bloqueadas (E008, E012) não impedem esta verificação: são registradas como bloqueadas.
- **Escopo — fazer:**
  1. Conferir que o commit em produção contém os merges da onda.
  2. Repetir, em produção, o último item de checklist de E014, E015, E018, E019, E022, E023 e E026.
  3. Atualizar o CSV com o status de cada etapa da onda.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha vira reabertura da etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] Commit em produção registrado e posterior ao último merge da onda
  - [ ] 7 reverificações registradas com resultado "ok" ou "reabrir Exxx"
  - [ ] CSV atualizado: etapas E006–E035 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 2
- **Evidência a anexar no fechamento:** id do deploy, capturas, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
