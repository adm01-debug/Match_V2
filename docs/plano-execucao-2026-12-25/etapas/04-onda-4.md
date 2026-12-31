# Onda 4 — E089 a E108

> Objetivo da onda: fechar resíduos pequenos de qualidade, decidir o destino do que está órfão e padronizar o que o usuário vê quando não há dado ou algo falha. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`.
>
> **Qualidade local** = `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` sem erro novo.
> **Fecho de front** = PR mergeada na `main` + deploy confirmado (id registrado) + verificação em produção descrita na etapa.

### E089 — Remover os quatro any restantes do código de produção

- **Rastreio:** MP-C5 (`docs/MELHORIAS_PENDENTES.md` §3 Crítico, linha C5), RD-W2.2 (`docs/ROADMAP.md` Wave 2)
- **Onda / ordem:** Onda 4 · depois de E085 · paralelizável com E090, E091, E093
- **Objetivo de negócio:** menos erro em tela causado por dado em formato inesperado.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte contava 41 `any`. Reconferência de 31/12/2026: restam 4 fora de testes — `src/hooks/useProcessosSeletivos.ts:114`, `src/hooks/useVagas.ts:295`, `src/hooks/useScorecard.ts:26` e `:38`.
- **Escopo — fazer:**
  1. Substituir cada `any` pelo tipo real (tipos gerados do Supabase ou tipo local).
- **Escopo — NÃO fazer:** não usar `@ts-ignore` nem trocar por `unknown` com cast; não tocar em outros arquivos.
- **Arquivos/objetos esperados:** os 3 arquivos citados.
- **Checklist de conclusão:**
  - [ ] `rg -n ": any\b|as any\b|<any>" src --glob '!**/*.test.*' --glob '!**/__tests__/**' --glob '!src/integrations/**'` → 0 linhas
  - [ ] Qualidade local
  - [ ] Fecho de front: lista de vagas, processos seletivos e um scorecard abrem sem erro
  - [ ] Inventário atualizado: MP-C5, RD-W2.2 → resolvido (E089)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E090 — Trocar os dois console.error pelo logger

- **Rastreio:** MP-C4 (`docs/MELHORIAS_PENDENTES.md` §3 Crítico, linha C4), RD-W1.1 (`docs/ROADMAP.md` Wave 1)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E089, E091, E093
- **Objetivo de negócio:** erros passam pelo registro central, que filtra dado sensível, e não pelo console do navegador.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte contava 83 `console.*`. Reconferência de 31/12/2026: restam 2 fora do próprio logger — `src/pages/AplicarVagaPage.tsx:152` e `src/hooks/useRegrasAutomacao.ts:173`.
- **Escopo — fazer:**
  1. Trocar as duas chamadas por `logger.error` com o mesmo contexto.
- **Escopo — NÃO fazer:** não alterar o `logger`; não mexer no tratamento de erro em volta.
- **Arquivos/objetos esperados:** os 2 arquivos citados.
- **Checklist de conclusão:**
  - [ ] `rg -n "console\.(log|error|warn|info|debug)" src --glob '!**/logger*' --glob '!**/*.test.*'` → 0 linhas
  - [ ] Qualidade local
  - [ ] Fecho de front: página pública de candidatura abre e envia
  - [ ] Inventário atualizado: MP-C4, RD-W1.1 → resolvido (E090)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E091 — Migrar três arquivos com cor fixa para tokens

- **Rastreio:** MP-A2 (`docs/MELHORIAS_PENDENTES.md` §3 Alto, linha A2), RD-W2.4, RD-W3.7 (`docs/ROADMAP.md` Waves 2 e 3)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E089, E090, E093
- **Objetivo de negócio:** as telas de gamificação e o quiz de valores seguem o tema claro/escuro como o resto do sistema.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte contava 155 arquivos com cor fixa. Reconferência de 31/12/2026 com o mesmo padrão de busca: restam 3 — `gamification/AchievementNotification.tsx`, `gamification/LevelUpCelebration.tsx` e `match/candidateValuesQuiz/constants.tsx` (em `src/components/`).
- **Escopo — fazer:**
  1. Trocar cada classe de cor fixa pelo token semântico equivalente do design system.
- **Escopo — NÃO fazer:** não criar token novo sem necessidade; não redesenhar os componentes.
- **Arquivos/objetos esperados:** os 3 arquivos citados.
- **Checklist de conclusão:**
  - [ ] `rg -l "(bg|text|border)-(red|blue|green|yellow|purple|pink|orange|indigo)-[0-9]" src` → 0 arquivos
  - [ ] Qualidade local
  - [ ] Fecho de front: conquista, subida de nível e quiz de valores conferidos nos dois temas (capturas)
  - [ ] Inventário atualizado: MP-A2, RD-W2.4, RD-W3.7 → resolvido (E091)
- **Evidência a anexar no fechamento:** link da PR, capturas claro/escuro, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E092 — Remover any dos testes

- **Rastreio:** QA-R11 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R11)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E089, E090, E091
- **Objetivo de negócio:** os testes passam a quebrar quando o formato dos dados muda, que é para o que servem.
- **Tipo:** testes · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte contava 16 usos, concentrados em `services/__tests__/*`. Reconferência de 31/12/2026: 7 usos em arquivos de teste.
- **Escopo — fazer:**
  1. Tipar os mocks e retornos nos arquivos de teste que ainda usam `any`.
- **Escopo — NÃO fazer:** não alterar código de produção; não apagar teste.
- **Arquivos/objetos esperados:** `src/**/__tests__/*`, `src/**/*.test.ts(x)`.
- **Checklist de conclusão:**
  - [ ] `rg -c ": any\b|as any\b" src --glob '**/*.test.*' --glob '**/__tests__/**'` → sem resultado
  - [ ] `npx vitest run` dos arquivos tocados: mesmos testes passando que antes (contagem antes/depois)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: QA-R11 → resolvido (E092)
- **Evidência a anexar no fechamento:** link da PR, saída do Vitest.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E093 — Tornar o theme-color dinâmico conforme o tema

- **Rastreio:** MP-L6 (`docs/MELHORIAS_PENDENTES.md` §3 Baixo, linha L6)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E089, E090, E091
- **Objetivo de negócio:** no celular, a barra do navegador acompanha o tema escolhido.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência: `index.html:16` tem `theme-color` fixo.
- **Escopo — fazer:**
  1. No provedor de tema, atualizar o conteúdo da meta `theme-color` quando o tema muda, usando a cor de fundo do token.
- **Escopo — NÃO fazer:** não alterar o manifesto do PWA.
- **Arquivos/objetos esperados:** provedor de tema em `src/`, `index.html`.
- **Checklist de conclusão:**
  - [ ] Teste unitário: trocar o tema altera o atributo `content` da meta
  - [ ] Qualidade local
  - [ ] Fecho de front: em produção, alternar o tema muda o valor da meta (inspecionado)
  - [ ] Inventário atualizado: MP-L6 → resolvido (E093)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E094 — Verificar chamadas reais às edge functions sem chamador no repositório

- **Rastreio:** INV-E-01, INV-E-02, INV-E-03, INV-E-04 (`inventario/estado/edges.json`, lista `sem_chamador_no_repo`: `ai-assistant`, `behavioral-analysis`, `cultural-fit`, `evolution-health`)
- **Onda / ordem:** Onda 4 · depois de E059 · paralelizável com E097, E100
- **Objetivo de negócio:** saber se quatro funções publicadas servem a alguém antes de decidir mantê-las.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D08 (esta etapa produz o dado para a decisão)
- **Contexto mínimo (da fonte):** o inventário de 08/11/2026 não acha chamada a essas 4 funções em `src/`, migrations, outras funções, e2e ou CI. Três delas usam o provedor de IA (custo por chamada). As outras da lista têm gatilho externo conhecido (agendador ou webhook) e não entram aqui.
- **Escopo — fazer:**
  1. Reexecutar a busca no HEAD: `rg -n "<nome>" src supabase e2e .github` para cada uma.
  2. Nos logs do projeto oficial: contar invocações de cada uma nos últimos 30 dias (ou no período disponível).
- **Escopo — NÃO fazer:** não remover nem despublicar.
- **Arquivos/objetos esperados:** `supabase/functions/{ai-assistant,behavioral-analysis,cultural-fit,evolution-health}` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela função × chamadas no código × invocações no período (período informado)
  - [ ] Resultado registrado no plano + decisão de fluxo: tabela entregue ao dono para D08; seguir para E095
- **Evidência a anexar no fechamento:** saída do `rg`, contagem dos logs.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E095 — Preparar a remoção ou a ligação das edge functions órfãs

- **Rastreio:** INV-E-01, INV-E-02, INV-E-03, INV-E-04 (`inventario/estado/edges.json`)
- **Onda / ordem:** Onda 4 · depois de E094 · paralelizável com E098, E099
- **Objetivo de negócio:** não manter no ar função que ninguém usa e que pode gerar custo.
- **Tipo:** edge function · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D08
- **Contexto mínimo (da fonte):** resultado de E094; D08 define, por função, "remover" ou "manter e ligar à tela".
- **Escopo — fazer:**
  1. Para cada "remover": PR que apaga a pasta e a entrada em `supabase/config.toml`, com o roteiro de despublicação.
  2. Para cada "manter": registrar qual tela vai chamá-la e abrir a etapa de ligação como achado para o dono (não implementar aqui).
- **Escopo — NÃO fazer:** não despublicar nesta etapa; não criar tela nova.
- **Arquivos/objetos esperados:** `supabase/functions/<nome>/`, `supabase/config.toml`.
- **Checklist de conclusão:**
  - [ ] Decisão D08 registrada por função (quem/quando)
  - [ ] PR aberta, sem merge, com o roteiro de despublicação e de rollback
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E096
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E096 — Aplicar a remoção ou a ligação das edge functions órfãs

- **Rastreio:** INV-E-01, INV-E-02, INV-E-03, INV-E-04 (`inventario/estado/edges.json`)
- **Onda / ordem:** Onda 4 · depois de E095 · paralelizável com E098, E099
- **Objetivo de negócio:** o que está publicado passa a ser só o que o sistema usa.
- **Tipo:** edge function · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D08
- **Contexto mínimo (da fonte):** ver E094 e E095.
- **Escopo — fazer:**
  1. Mergear a PR de E095 e despublicar as funções marcadas "remover".
  2. Regerar `inventario/estado/edges.json`.
- **Escopo — NÃO fazer:** não remover função fora da decisão registrada.
- **Arquivos/objetos esperados:** os da PR de E095, `inventario/estado/edges.json`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da despublicação
  - [ ] Estado anterior registrado: versão publicada de cada função removida (para republicar)
  - [ ] PR mergeada na `main`
  - [ ] Listagem de funções publicadas não contém as removidas
  - [ ] `sem_chamador_no_repo` do inventário regerado contém só funções com gatilho externo documentado
  - [ ] Inventário atualizado: INV-E-01..04 → resolvido (E096) ou "mantida por decisão"
- **Evidência a anexar no fechamento:** listagem de funções, diff do inventário.
- **Rollback:** reverter a PR e republicar a versão registrada.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E097 — Verificar filtros salvos entre tabela no banco e armazenamento local

- **Rastreio:** PM-14 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 14: Filtros salvos)
- **Onda / ordem:** Onda 4 · depois de E003 e E051 · paralelizável com E094, E100
- **Objetivo de negócio:** saber se o que o recrutador salva hoje fica só no navegador dele e se já existe tabela para isso.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** o plano pede a tabela `buscas_salvas` com acesso por usuário. Reconferência: `src/hooks/useSavedFilters.ts` grava em `localStorage`; a migration `20241231000000_saved_filters.sql` cria uma tabela que não aparece em `src/integrations/supabase/types.ts`.
- **Escopo — fazer:**
  1. No banco, somente leitura: a tabela criada por aquela migration existe? Tem linhas? Tem RLS?
  2. Registrar quais telas usam `useSavedFilters`.
- **Escopo — NÃO fazer:** não criar nem apagar tabela.
- **Arquivos/objetos esperados:** `src/hooks/useSavedFilters.ts`, `supabase/migrations/20241231000000_saved_filters.sql` (leitura).
- **Checklist de conclusão:**
  - [ ] Respostas registradas: tabela existe (sim/não), linhas, RLS (sim/não), telas que usam o hook
  - [ ] Resultado registrado no plano + decisão de fluxo: informar em E126 se a tabela antiga será reaproveitada ou substituída
- **Evidência a anexar no fechamento:** saída das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E098 — Duplicar vaga com um clique usando o hook existente

- **Rastreio:** PM-39 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 39: Duplicar vaga)
- **Onda / ordem:** Onda 4 · depois de E085 · paralelizável com E099, E101
- **Objetivo de negócio:** abrir uma vaga parecida com outra leva segundos, não um recadastro.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** aceite da fonte: "cópia fiel em 1 clique", com pipeline, knockout, interview kits e scorecards, sem candidatos. Reconferência: `src/hooks/useDuplicate.ts` existe e só é usado para provas.
- **Escopo — fazer:**
  1. Acrescentar a ação "Duplicar" no menu da vaga, usando `useDuplicate`.
  2. Copiar vaga, etapas do pipeline, perguntas knockout, kits e scorecards; a cópia nasce em rascunho, sem candidaturas.
- **Escopo — NÃO fazer:** não copiar candidatos, comunicações nem métricas; não publicar a cópia automaticamente.
- **Arquivos/objetos esperados:** `src/hooks/useDuplicate.ts`, menu de ações da vaga em `src/components/vagas/`.
- **Checklist de conclusão:**
  - [ ] Teste unitário: a cópia tem o mesmo número de etapas, perguntas, kits e scorecards e 0 candidaturas
  - [ ] Qualidade local
  - [ ] Fecho de front: duplicar uma vaga de teste em produção e conferir os 4 conjuntos copiados
  - [ ] Inventário atualizado: PM-39 → resolvido (E098)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura da cópia.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E099 — Aplicar ErrorBoundary por grupo de rotas

- **Rastreio:** MP-M1 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M1)
- **Onda / ordem:** Onda 4 · depois de E012 · paralelizável com E098, E101
- **Objetivo de negócio:** um erro em uma tela não derruba o sistema inteiro; o usuário continua navegando.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede ErrorBoundary granular por rota. Reconferência: não há `ErrorBoundary` em `src/routes/`; existe só o global.
- **Escopo — fazer:**
  1. Envolver cada grupo de rotas (admin, recrutador, gestor, candidato, públicas) com o `ErrorBoundary` existente, com mensagem e botão de tentar de novo.
- **Escopo — NÃO fazer:** não criar componente de erro novo; não alterar as rotas em si.
- **Arquivos/objetos esperados:** `src/routes/*`.
- **Checklist de conclusão:**
  - [ ] `rg -c "ErrorBoundary" src/routes` ≥ 5
  - [ ] Teste: componente que lança erro dentro de um grupo mostra a mensagem do grupo e o menu lateral continua visível
  - [ ] Qualidade local
  - [ ] Fecho de front: navegação pelos 5 grupos sem regressão
  - [ ] Inventário atualizado: MP-M1 → resolvido (E099)
- **Evidência a anexar no fechamento:** link da PR, saída do teste, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E100 — Listar as telas de lista sem estado vazio padronizado

- **Rastreio:** MP-M7 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M7)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E102, E104
- **Objetivo de negócio:** saber onde o usuário vê uma tela em branco em vez de uma orientação.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede empty states padronizados "em todas as listas", sem listar quais. Reconferência: 15 arquivos de `src/` usam `EmptyState`; há 48 páginas em `src/pages/`.
- **Escopo — fazer:**
  1. Listar as páginas que exibem lista ou tabela e marcar, para cada uma, se usa `EmptyState`, outra mensagem própria ou nada.
- **Escopo — NÃO fazer:** não alterar tela.
- **Arquivos/objetos esperados:** `src/pages/*` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela página × situação (padrão / própria / nada) registrada
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 em "própria/nada" → fechar MP-M7 e pular E101; senão → E101 com a lista
- **Evidência a anexar no fechamento:** a tabela.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E101 — Aplicar o estado vazio padronizado nas listas levantadas

- **Rastreio:** MP-M7 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M7)
- **Onda / ordem:** Onda 4 · depois de E100 · paralelizável com E098, E099
- **Objetivo de negócio:** toda lista vazia explica o que fazer em seguida.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista vem de E100.
- **Escopo — fazer:**
  1. Em cada página da lista, usar o componente `EmptyState` existente com título, descrição e ação principal da tela.
- **Escopo — NÃO fazer:** não criar ilustração nova; não alterar a lógica de carregamento.
- **Arquivos/objetos esperados:** páginas listadas em E100.
- **Checklist de conclusão:**
  - [ ] Tabela de E100 refeita: 0 páginas em "própria/nada"
  - [ ] Qualidade local
  - [ ] Fecho de front: 3 páginas da lista conferidas com usuário de teste sem dados (capturas)
  - [ ] Inventário atualizado: MP-M7 → resolvido (E101)
- **Evidência a anexar no fechamento:** link da PR, capturas, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E102 — Listar as páginas que usam spinner em vez de skeleton

- **Rastreio:** MP-M8 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M8)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E100, E104
- **Objetivo de negócio:** saber onde o carregamento ainda "pisca" em vez de mostrar o formato da tela.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte diz que "algumas" páginas usam spinner. Reconferência: 27 das 48 páginas referenciam `Skeleton`.
- **Escopo — fazer:**
  1. Para cada página de `src/pages/`, registrar o indicador de carregamento usado: skeleton, spinner ou nenhum.
- **Escopo — NÃO fazer:** não alterar tela.
- **Arquivos/objetos esperados:** `src/pages/*` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela página × indicador registrada
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 com spinner → fechar MP-M8 e pular E103; senão → E103 com a lista
- **Evidência a anexar no fechamento:** a tabela.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E103 — Padronizar skeleton nas páginas levantadas

- **Rastreio:** MP-M8 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M8)
- **Onda / ordem:** Onda 4 · depois de E101 e E102 · paralelizável com E105
- **Objetivo de negócio:** carregamento com a mesma aparência em todo o sistema.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista vem de E102.
- **Escopo — fazer:**
  1. Trocar o spinner de página pelo skeleton do design system nas páginas listadas.
- **Escopo — NÃO fazer:** não trocar spinner de botão ou de ação pontual.
- **Arquivos/objetos esperados:** páginas listadas em E102.
- **Checklist de conclusão:**
  - [ ] Tabela de E102 refeita: 0 páginas com spinner de página
  - [ ] Qualidade local
  - [ ] Fecho de front: 3 páginas da lista conferidas com rede lenta simulada (capturas)
  - [ ] Inventário atualizado: MP-M8 → resolvido (E103)
- **Evidência a anexar no fechamento:** link da PR, capturas, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E104 — Medir o contraste do modo escuro

- **Rastreio:** MP-M9 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M9)
- **Onda / ordem:** Onda 4 · depois de E001 · paralelizável com E100, E102
- **Objetivo de negócio:** saber onde o texto fica difícil de ler no tema escuro.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede revisão de contraste WCAG AA no modo escuro; não há medição registrada.
- **Escopo — fazer:**
  1. Rodar axe (regra `color-contrast`) no tema escuro em: dashboard, lista de vagas, kanban, perfil do candidato, portal do candidato e página pública de vaga.
- **Escopo — NÃO fazer:** não alterar cores.
- **Arquivos/objetos esperados:** nenhum arquivo alterado.
- **Checklist de conclusão:**
  - [ ] Tabela página × número de violações de contraste × elemento
  - [ ] Resultado registrado no plano + decisão de fluxo: 0 violações → fechar MP-M9 e pular E105; senão → E105
- **Evidência a anexar no fechamento:** relatório do axe.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E105 — Corrigir os contrastes reprovados no modo escuro

- **Rastreio:** MP-M9 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M9)
- **Onda / ordem:** Onda 4 · depois de E091 e E104 · paralelizável com E103
- **Objetivo de negócio:** o tema escuro fica legível para todos.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista vem de E104.
- **Escopo — fazer:**
  1. Ajustar os tokens do tema escuro (ou a classe do elemento) até cada violação atingir 4,5:1 (texto normal) ou 3:1 (texto grande).
- **Escopo — NÃO fazer:** não mexer no tema claro; não trocar a paleta da marca.
- **Arquivos/objetos esperados:** `src/index.css` (tokens) e componentes apontados em E104.
- **Checklist de conclusão:**
  - [ ] axe `color-contrast` repetido nas 6 páginas no tema escuro → 0 violações
  - [ ] As mesmas 6 páginas no tema claro → sem violação nova
  - [ ] Qualidade local
  - [ ] Fecho de front: capturas das 6 páginas no tema escuro
  - [ ] Inventário atualizado: MP-M9 → resolvido (E105)
- **Evidência a anexar no fechamento:** relatórios do axe antes/depois, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E106 — Reproduzir o erro de reporter da suíte Vitest

- **Rastreio:** QA-R13 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R13)
- **Onda / ordem:** Onda 4 · depois de E037 · paralelizável com E100, E102
- **Objetivo de negócio:** saber se os testes rodam até o fim e reportam resultado confiável.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte registra "testes Vitest com erro de reporter" em `vitest.config.ts`, sem a mensagem. Os testes não foram executados na montagem deste plano. E037 já traz o código de saída de `npm run test:run`.
- **Escopo — fazer:**
  1. Rodar `npm run test:run` e copiar a primeira mensagem de erro ligada a reporter, se houver.
  2. Registrar: total de testes, passando, falhando.
- **Escopo — NÃO fazer:** não alterar configuração.
- **Arquivos/objetos esperados:** `vitest.config.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Mensagem de erro copiada ou "não reproduz" registrado
  - [ ] Totais registrados
  - [ ] Resultado registrado no plano + decisão de fluxo: não reproduz → fechar QA-R13 e pular E107; senão → E107
- **Evidência a anexar no fechamento:** saída do comando.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E107 — Corrigir a configuração do Vitest conforme a reprodução

- **Rastreio:** QA-R13 (`docs/AUDITORIA_QA_EXAUSTIVA.md`, linha R13)
- **Onda / ordem:** Onda 4 · depois de E092 e E106 · paralelizável com E103, E105
- **Objetivo de negócio:** o resultado dos testes volta a ser um sinal confiável.
- **Tipo:** testes · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** mensagem vem de E106.
- **Escopo — fazer:**
  1. Corrigir em `vitest.config.ts` a causa apontada em E106.
- **Escopo — NÃO fazer:** não desabilitar teste; não subir versão maior do Vitest.
- **Arquivos/objetos esperados:** `vitest.config.ts`.
- **Checklist de conclusão:**
  - [ ] `npm run test:run` termina sem a mensagem registrada em E106
  - [ ] Total de testes passando ≥ o registrado em E106
  - [ ] PR mergeada na `main` e `ci.yml` com o job de teste em sucesso (id registrado), se E039 estiver concluída
  - [ ] Inventário atualizado: QA-R13 → resolvido (E107)
- **Evidência a anexar no fechamento:** link da PR, saída do comando.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E108 — Verificar a Onda 4

- **Rastreio:** MP-C5, MP-C4, MP-A2, INV-E-01, MP-M1, QA-R13 (amostra dos itens entregues na onda)
- **Onda / ordem:** Onda 4 · última etapa · depois de E089, E090, E091, E093, E096, E098, E099, E101, E103, E105, E107 · não paralelizável
- **Objetivo de negócio:** confirmar que a limpeza não quebrou nada antes de começar funcionalidade nova.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** etapas bloqueadas por D08 ficam registradas como bloqueadas.
- **Escopo — fazer:**
  1. Repetir os comandos de checklist de E089, E090, E091 e E099.
  2. Rodar `npm run test:run` e comparar com os totais de E106.
  3. Atualizar o CSV com o status das etapas E089–E107.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha reabre a etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] 4 comandos repetidos com o resultado esperado ou "reabrir Exxx"
  - [ ] Total de testes passando ≥ o de E106
  - [ ] CSV atualizado: etapas E089–E107 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 5
- **Evidência a anexar no fechamento:** saída dos comandos, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
