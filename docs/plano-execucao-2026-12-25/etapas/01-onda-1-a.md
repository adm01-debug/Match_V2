# Onda 1 (parte A) — E006 a E016

> Objetivo da onda: parar de expor o que não devia estar exposto e de mostrar como pronto o que não funciona. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`.

### E006 — Preparar a rotação da credencial exposta em arquivo versionado

- **Rastreio:** OBS-AG-02 (`docs/agentes/banco.md` §Banco OFICIAL, último parágrafo; `AGENTS.md` §Postura, item "Segredos")
- **Onda / ordem:** Onda 1 · depois de E002 · paralelizável com E009, E011
- **Objetivo de negócio:** fechar um acesso ao banco que hoje depende só de ninguém ter lido um arquivo do repositório.
- **Tipo:** segurança · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma para preparar; D01 trata da visibilidade do repositório
- **Contexto mínimo (da fonte):** a própria fonte descreve que um arquivo de configuração de conector versionado carrega credencial no endereço. Reconferência de 31/12/2026: o arquivo está versionado desde o commit `d545e2cb` (11/08/2026) e o repositório está público. Detalhe técnico fora deste documento: foi reportado ao dono. **Reconfirmar antes de mexer.**
- **Escopo — fazer:**
  1. Confirmar com o dono qual serviço emite a credencial e quem pode trocá-la.
  2. Escrever o roteiro de troca: ordem (emitir nova → atualizar quem usa → revogar antiga), quem usa hoje, janela.
  3. Preparar a PR que tira o arquivo do versionamento e o inclui no `.gitignore`, sem mergear.
  4. Listar onde a credencial antiga continua visível (histórico do Git) e o que isso exige.
- **Escopo — NÃO fazer:** não trocar a credencial nesta etapa; não reescrever histórico; não colar o endereço em PR, issue, log ou neste plano.
- **Arquivos/objetos esperados:** `.gitignore`, o arquivo de configuração citado em `docs/agentes/banco.md` (`⚠ confirmar` o nome na execução), roteiro de troca anexado à etapa.
- **Checklist de conclusão:**
  - [ ] Roteiro de troca anexado com os 3 passos na ordem e o responsável por cada um
  - [ ] PR aberta, sem merge, contendo só a remoção do arquivo e a linha no `.gitignore`
  - [ ] `rg -n "workers.dev/" <descrição da PR>` → 0 ocorrências (a credencial não foi copiada)
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E007
- **Evidência a anexar no fechamento:** link da PR, roteiro, registro da aprovação.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E007 — Aplicar a rotação e retirar o arquivo do versionamento

- **Rastreio:** OBS-AG-02 (`docs/agentes/banco.md` §Banco OFICIAL)
- **Onda / ordem:** Onda 1 · depois de E006 · paralelizável com E009, E011
- **Objetivo de negócio:** a credencial que esteve exposta deixa de valer.
- **Tipo:** segurança · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** ver E006. Tirar o arquivo sem trocar a credencial não resolve: o valor antigo continua no histórico.
- **Escopo — fazer:**
  1. Executar o roteiro de E006 com o dono: emitir a nova credencial, atualizar os usos, revogar a antiga.
  2. Mergear a PR de E006.
  3. Testar que o endereço antigo deixou de responder (uma requisição, sem registrar o endereço).
- **Escopo — NÃO fazer:** não reescrever o histórico do Git sem decisão do dono; não guardar a credencial nova em arquivo versionado.
- **Arquivos/objetos esperados:** `.gitignore`, arquivo removido, segredo novo guardado só no serviço que o usa.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da troca
  - [ ] Estado anterior registrado: data de emissão da credencial antiga e lista de usos
  - [ ] Requisição ao endereço antigo devolve erro de autenticação (status registrado, endereço omitido)
  - [ ] `git ls-files | rg -c "^\.mcp\.json$"` → 0
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-02 → resolvido (E007)
- **Evidência a anexar no fechamento:** link da PR, status da requisição, registro da aprovação.
- **Rollback:** emitir nova credencial de novo; o arquivo não volta ao versionamento.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E008 — Corrigir a visibilidade do repositório nos documentos de agentes

- **Rastreio:** OBS-AG-01 (`AGENTS.md` §Fluxo Git: "`main`, **privado**"; `docs/agentes/github-ci.md` §Escrita no GitHub)
- **Onda / ordem:** Onda 1 · depois de E007 · paralelizável com E030, E031
- **Objetivo de negócio:** quem trabalha no repositório passa a saber que tudo o que commita fica visível para qualquer pessoa (ou o repositório volta a ser privado).
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D01
- **Contexto mínimo (da fonte):** os dois documentos dizem "privado". Reconferência de 31/12/2026 pela API do GitHub: `visibility = public`. O mesmo `github-ci.md` diz "34 arquivos" em `.github/workflows/`; hoje são 36.
- **Escopo — fazer:**
  1. Se D01 = tornar privado: registrar que o dono fez a troca e manter o texto; se D01 = manter público: trocar "privado" por "público" nos dois arquivos e acrescentar a consequência (nada sensível em commit, PR ou issue).
  2. Corrigir a contagem de workflows em `github-ci.md` para o valor de `ls .github/workflows | wc -l`.
- **Escopo — NÃO fazer:** não mudar a visibilidade do repositório (é ação do dono); não reescrever outras seções.
- **Arquivos/objetos esperados:** `AGENTS.md`, `docs/agentes/github-ci.md`.
- **Checklist de conclusão:**
  - [ ] Texto dos dois arquivos igual ao valor de `visibility` devolvido pela API no dia da execução
  - [ ] Contagem de workflows no documento = saída de `ls .github/workflows | wc -l`
  - [ ] `node scripts/ci/check-agents-md-integrity.mjs` termina com código 0
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-01 → resolvido (E008)
- **Evidência a anexar no fechamento:** link da PR, saída da API, saída do script.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E009 — Verificar a cobertura de rate limit nas edge functions

- **Rastreio:** MP-C2 (`docs/MELHORIAS_PENDENTES.md` §3 Crítico), RD-W2.1 (`docs/ROADMAP.md` Wave 2)
- **Onda / ordem:** Onda 1 · depois de E002 · paralelizável com E006, E011
- **Objetivo de negócio:** saber quais portas de entrada do sistema aceitam chamadas sem limite.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pedia rate limit "em todas as edge functions públicas" e media "0/17". Reconferência de 31/12/2026: existem 25 funções; a maioria já usa `supabase/functions/_shared/rateLimit.ts`, mas não todas. A lista das que faltam não é publicada aqui. **Reconfirmar antes de mexer.**
- **Escopo — fazer:**
  1. Para cada pasta de `supabase/functions/` (exceto `_shared`), rodar `rg -c "enforceRateLimit" <pasta>/index.ts`.
  2. Cruzar com as funções públicas listadas em `docs/agentes/banco.md` §Edge functions.
  3. Classificar cada função sem limite: pública, chamada por agendamento, ou autenticada.
- **Escopo — NÃO fazer:** não alterar nenhuma função; não publicar a lista fora desta etapa.
- **Arquivos/objetos esperados:** `supabase/functions/*/index.ts`, `supabase/config.toml` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela com as 25 funções: usa limitador (sim/não), tipo de acesso
  - [ ] Número de funções públicas sem limitador registrado
  - [ ] Resultado registrado no plano + decisão de fluxo: se o número for 0 → fechar MP-C2; senão → seguir para E010
- **Evidência a anexar no fechamento:** saída dos comandos.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E010 — Completar o rate limit nas edge functions sem cobertura

- **Rastreio:** MP-C2, RD-W2.1 · cluster com a regra de `docs/agentes/regras-dominio.md` §Rate limit
- **Onda / ordem:** Onda 1 · depois de E009 · paralelizável com E014, E015
- **Objetivo de negócio:** ninguém consegue derrubar ou encarecer o sistema repetindo chamadas a uma função aberta.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o padrão do projeto é `enforceRateLimit(req, { route, max })` de `_shared/rateLimit.ts`, que já devolve a resposta 429.
- **Escopo — fazer:**
  1. Em cada função apontada por E009 como pública ou autenticada sem limitador, chamar `enforceRateLimit` no início do handler, com `route` igual ao nome da função.
  2. Em função chamada só por agendamento, não aplicar limite por IP: registrar o motivo na etapa.
  3. Publicar as funções alteradas e conferir a versão publicada.
- **Escopo — NÃO fazer:** não mexer no `ip-guard` (E013); não alterar `verify_jwt` (E079/E080); não mudar cabeçalhos CORS (E086).
- **Arquivos/objetos esperados:** `supabase/functions/<função>/index.ts` das funções listadas em E009.
- **Checklist de conclusão:**
  - [ ] Para cada função alterada: `rg -c "enforceRateLimit" supabase/functions/<função>/index.ts` ≥ 1
  - [ ] `npm run lint` e `npm run type-check` sem erro novo (saída anexada)
  - [ ] PR mergeada na `main`
  - [ ] Deploy de cada função confirmado (versão publicada registrada)
  - [ ] Em produção: chamadas repetidas acima do `max` a uma função alterada devolvem HTTP 429 (status registrado)
  - [ ] Inventário atualizado: MP-C2 → resolvido (E010); RD-W2.1 → resolvido (E010)
- **Evidência a anexar no fechamento:** link da PR, versões publicadas, status 429.
- **Rollback:** reverter a PR e republicar a versão anterior das funções.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E011 — Verificar o que a tela de segurança permite a quem não é admin

- **Rastreio:** OBS-AG-13 (`docs/agentes/regras-dominio.md` §Rotas públicas, "Exceção")
- **Onda / ordem:** Onda 1 · depois de E002 · paralelizável com E006, E009
- **Objetivo de negócio:** saber se um usuário comum consegue mudar uma configuração de segurança que vale para a empresa inteira.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D09 (esta etapa produz o fato)
- **Contexto mínimo (da fonte):** `/configuracoes/seguranca` usa `ProtectedRoute` sem `requiredRoles` e sem `Admin2FAGuard` (`src/routes/AdminRoutes.tsx:28`); a página tem 5 abas (`src/pages/settings/SecuritySettingsPage.tsx`).
- **Escopo — fazer:**
  1. Para cada aba, listar as ações de escrita e a tabela ou RPC que cada uma chama.
  2. Para cada ação, registrar se o efeito é só da própria conta ou global.
  3. Para as globais, conferir no banco (somente leitura) se a política da tabela barra quem não é admin.
- **Escopo — NÃO fazer:** não alterar rota, página nem política.
- **Arquivos/objetos esperados:** `src/routes/AdminRoutes.tsx`, `src/pages/settings/SecuritySettingsPage.tsx` e componentes das abas (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela aba × ação × alcance (própria conta / global) × barrada no banco (sim/não)
  - [ ] Número de ações globais acessíveis a não-admin registrado
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 → fechar OBS-AG-13; >0 → levar a D09 e seguir para E012
- **Evidência a anexar no fechamento:** tabela, saída das consultas de política.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E012 — Restringir os controles globais da tela de segurança

- **Rastreio:** OBS-AG-13 (`docs/agentes/regras-dominio.md` §Rotas públicas, "Exceção")
- **Onda / ordem:** Onda 1 · depois de E011 · paralelizável com E014, E015
- **Objetivo de negócio:** só o administrador, com segundo fator, altera segurança que afeta todos.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D09
- **Contexto mínimo (da fonte):** as demais rotas administrativas usam `ProtectedRoute requiredRoles={["admin"]}` + `Admin2FAGuard`.
- **Escopo — fazer:**
  1. Conforme D09, mover as ações globais apontadas em E011 para dentro da guarda de admin + 2FA, mantendo abertas as ações da própria conta.
  2. Ajustar o teste de rota existente, se houver.
- **Escopo — NÃO fazer:** não criar política de banco aqui (se E011 mostrar falta de barreira no banco, abrir achado para a Onda 3); não redesenhar a página.
- **Arquivos/objetos esperados:** `src/routes/AdminRoutes.tsx`, `src/pages/settings/SecuritySettingsPage.tsx`.
- **Checklist de conclusão:**
  - [ ] Para cada ação global de E011: o componente só renderiza dentro de `Admin2FAGuard` (trecho citado)
  - [ ] `npm run lint`, `npm run type-check` e `npx vitest run src/routes` sem erro novo
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Em produção: usuário sem papel admin abre `/configuracoes/seguranca` e não vê as ações globais (captura)
  - [ ] Inventário atualizado: OBS-AG-13 → resolvido (E012)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E013 — Trocar o contador em memória do ip-guard pelo limitador padrão

- **Rastreio:** OBS-AG-12 (`docs/agentes/regras-dominio.md` §Rate limit: há duas implementações diferentes)
- **Onda / ordem:** Onda 1 · depois de E010 · paralelizável com E014, E015
- **Objetivo de negócio:** o limite de chamadas do guarda de IP passa a valer de verdade, e não só enquanto a função não reinicia.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `supabase/functions/ip-guard/index.ts:9-11` guarda a contagem em um `Map` local (`RATE_LIMIT = 100`, `WINDOW_MS = 60000`), que zera a cada instância fria.
- **Escopo — fazer:**
  1. Substituir o `Map` por `enforceRateLimit` de `_shared/rateLimit.ts`, mantendo o limite de 100 por minuto.
  2. Publicar a função e conferir a versão.
- **Escopo — NÃO fazer:** não mudar a regra de bloqueio de IP nem as tabelas `allowed_ips`/`blocked_ips`.
- **Arquivos/objetos esperados:** `supabase/functions/ip-guard/index.ts`.
- **Checklist de conclusão:**
  - [ ] `rg -c "new Map" supabase/functions/ip-guard/index.ts` → 0
  - [ ] `rg -c "enforceRateLimit" supabase/functions/ip-guard/index.ts` ≥ 1
  - [ ] PR mergeada na `main`
  - [ ] Deploy da função confirmado (versão registrada)
  - [ ] Em produção: a 101ª chamada em um minuto devolve HTTP 429 (status registrado)
  - [ ] Inventário atualizado: OBS-AG-12 → resolvido (E013)
- **Evidência a anexar no fechamento:** link da PR, versão publicada, status 429.
- **Rollback:** reverter a PR e republicar a versão anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E014 — Tirar o estado "conectado" falso dos job boards no Admin

- **Rastreio:** AE-12-LI, AE-12-IN, AE-12-CA, AE-12-IJ, AE-12-VG (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §12, nota "operam em modo stub/log"), RD-ENT-02 (`docs/ROADMAP.md` §Entregue → Integrações)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E015, E018, E019
- **Objetivo de negócio:** o administrador deixa de ver "LinkedIn conectado com sucesso" em uma integração que não existe.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para este caminho seguro (D04 decide se a integração real será feita)
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `src/components/settings/LinkedInConnect.tsx`, `IndeedConnect.tsx` e `JobBoardConnects.tsx` (Catho, InfoJobs, Vagas.com) marcam "conectado" com um `setTimeout` e um aviso, sem chamar serviço algum; os serviços em `src/services/` devolvem "not configured". Os componentes aparecem em `src/pages/AdminPage.tsx`.
- **Escopo — fazer:**
  1. Nos três componentes, trocar o botão de conectar por um estado fixo "Indisponível — integração não contratada", sem simular conexão.
  2. Remover o `setTimeout` e o aviso de sucesso.
- **Escopo — NÃO fazer:** não implementar OAuth nem chamar API externa; não apagar os serviços de `src/services/`; não mexer nos conectores de Slack, Teams, Outlook e Google (E015–E017).
- **Arquivos/objetos esperados:** `src/components/settings/LinkedInConnect.tsx`, `src/components/settings/IndeedConnect.tsx`, `src/components/settings/JobBoardConnects.tsx`.
- **Checklist de conclusão:**
  - [ ] `rg -c "setTimeout" src/components/settings/LinkedInConnect.tsx src/components/settings/IndeedConnect.tsx src/components/settings/JobBoardConnects.tsx` → 0 em cada arquivo
  - [ ] `rg -n "conectado com sucesso" src/components/settings` → 0 ocorrências nesses três arquivos
  - [ ] `npm run lint` e `npm run type-check` sem erro novo
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Em produção: a tela Admin mostra os 5 job boards como indisponíveis e nenhum botão muda para "conectado" (captura)
  - [ ] Inventário atualizado: AE-12-LI, AE-12-IN, AE-12-CA, AE-12-IJ, AE-12-VG → resolvido (E014) como "tela honesta"; integração real segue em D04
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E015 — Tirar o estado "conectado" falso de Slack, Teams e Outlook

- **Rastreio:** AE-12-SL, AE-12-TE, AE-12-OC (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §12), RD-ENT-01 (`docs/ROADMAP.md` §Entregue → Integrações)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E014, E018, E019
- **Objetivo de negócio:** o administrador deixa de acreditar que avisos e agenda estão integrados quando não estão.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma para este caminho seguro (D05 decide a integração real)
- **Contexto mínimo (da fonte):** reconferência de 31/12/2026: `SlackConnect.tsx`, `TeamsConnect.tsx` e `OutlookCalendarConnect.tsx` em `src/components/settings/` simulam a conexão com `setTimeout`; `slackService`, `teamsService` e `outlookService` devolvem "not configured".
- **Escopo — fazer:**
  1. Nos três componentes, trocar o botão de conectar por um estado fixo "Indisponível — integração não configurada".
  2. Remover o `setTimeout` e o aviso de sucesso.
- **Escopo — NÃO fazer:** não implementar OAuth; não mexer no conector do Google Calendar (E016/E017).
- **Arquivos/objetos esperados:** `src/components/settings/SlackConnect.tsx`, `src/components/settings/TeamsConnect.tsx`, `src/components/settings/OutlookCalendarConnect.tsx`.
- **Checklist de conclusão:**
  - [ ] `rg -c "setTimeout" src/components/settings/SlackConnect.tsx src/components/settings/TeamsConnect.tsx src/components/settings/OutlookCalendarConnect.tsx` → 0 em cada arquivo
  - [ ] `npm run lint` e `npm run type-check` sem erro novo
  - [ ] PR mergeada na `main`
  - [ ] Deploy confirmado (id registrado)
  - [ ] Em produção: os três conectores aparecem como indisponíveis (captura)
  - [ ] Inventário atualizado: AE-12-SL, AE-12-TE, AE-12-OC → resolvido (E015) como "tela honesta"; integração real segue em D05
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E016 — Verificar se o conector do Google Calendar persiste algo

- **Rastreio:** AE-12-GC (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §12)
- **Onda / ordem:** Onda 1 · depois de E001 · paralelizável com E014, E015
- **Objetivo de negócio:** saber se a opção de agenda do Google faz alguma coisa de verdade antes de decidir o que mostrar.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `src/components/settings/GoogleCalendarConnect.tsx` (101 linhas) é maior que os outros conectores; `src/services/googleCalendarService.ts` devolve "Google Calendar not configured". `⚠ confirmar na execução` o que o componente grava.
- **Escopo — fazer:**
  1. Ler o componente e listar cada chamada de escrita (tabela, storage local ou serviço).
  2. Registrar se algum dado sai do navegador.
- **Escopo — NÃO fazer:** não alterar o componente.
- **Arquivos/objetos esperados:** `src/components/settings/GoogleCalendarConnect.tsx`, `src/services/googleCalendarService.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Lista de chamadas de escrita do componente registrada (pode ser vazia)
  - [ ] Conclusão binária: "simulado" ou "persiste em <onde>"
  - [ ] Resultado registrado no plano + decisão de fluxo: seguir para E017 com o caminho correspondente
- **Evidência a anexar no fechamento:** trechos citados com arquivo:linha.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
