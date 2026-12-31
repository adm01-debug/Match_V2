# Fechamento — E191 a E200

> Objetivo: deixar a documentação dizendo a verdade sobre o sistema, reconciliar o inventário item a item e entregar ao dono o relatório final. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`. Nenhuma etapa do fechamento altera código de produto.

### E191 — Atualizar o ROADMAP com o resultado das ondas

- **Rastreio:** MP-C3 (`docs/MELHORIAS_PENDENTES.md` §3 Crítico, linha C3: "Roadmap desatualizado"), MP-M10 (§3 Médio, linha M10)
- **Onda / ordem:** Fechamento · depois de E190 · paralelizável com E192, E193, E194
- **Objetivo de negócio:** quem lê o roadmap sabe o que está entregue, o que está em andamento e o que espera decisão.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** E032 já corrigiu as afirmações falsas da seção "Entregue"; aqui entra o resultado das ondas 1 a 8.
- **Escopo — fazer:**
  1. Reescrever as seções de `docs/ROADMAP.md` em três listas: entregue e verificado (com a etapa), bloqueado por decisão (com Dxx), não planejado.
- **Escopo — NÃO fazer:** não listar como entregue item sem etapa concluída no CSV; não prometer data.
- **Arquivos/objetos esperados:** `docs/ROADMAP.md`.
- **Checklist de conclusão:**
  - [ ] Cada linha de "entregue" cita uma etapa com status concluída no CSV (conferência por script ou à mão, anexada)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: MP-C3 → resolvido (E032, E191)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E192 — Atualizar AGENTS.md e docs/agentes com o estado final

- **Rastreio:** OBS-AG-21, OBS-AG-03, OBS-AG-10, OBS-AG-16 (`AGENTS.md`; `docs/agentes/github-ci.md`, `banco.md`, `vercel-deploy.md`)
- **Onda / ordem:** Fechamento · depois de E190 · paralelizável com E191, E193, E194
- **Objetivo de negócio:** o próximo agente ou desenvolvedor começa com instruções que batem com a realidade.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** os guias de 08/11/2026 registram "CI vermelha herdada", "banco oficial não verificado" e "trilha de deploy não verificada"; as etapas E003, E005, E039 e E060 produziram as respostas.
- **Escopo — fazer:**
  1. Substituir cada "NÃO VERIFICADO" respondido pelas etapas por fato com data e etapa de origem.
  2. Atualizar o estado da CI, o banco oficial, a trilha de deploy e o roteiro de publicação de funções.
- **Escopo — NÃO fazer:** não escrever identificador de projeto, endereço de conector ou qualquer valor que sirva de credencial; não remover aviso que continua verdadeiro.
- **Arquivos/objetos esperados:** `AGENTS.md`, `docs/agentes/*.md`.
- **Checklist de conclusão:**
  - [ ] `rg -c "NÃO FOI VERIFICADO|NÃO VERIFICADO" AGENTS.md docs/agentes` registrado antes e depois; cada ocorrência restante tem motivo
  - [ ] `rg -n "workers.dev|eyJ" AGENTS.md docs/agentes` → 0 ocorrências
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-21 → resolvido (E033, E192)
- **Evidência a anexar no fechamento:** link da PR, contagens.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E193 — Atualizar o README com o que existe de fato

- **Rastreio:** RD-ENT-01, RD-ENT-02 (`docs/ROADMAP.md` §Entregue → Integrações, repetido no `README.md`)
- **Onda / ordem:** Fechamento · depois de E190 · paralelizável com E191, E192, E194
- **Objetivo de negócio:** quem conhece o sistema pelo README não é induzido a esperar integração que não existe.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** E031 corrigiu as afirmações sobre integrações e SSO; aqui o README passa a refletir o resultado final das decisões D04, D05 e D06.
- **Escopo — fazer:**
  1. Para cada integração citada, escrever "ativa", "disponível mediante configuração" ou remover, conforme o CSV e as decisões.
  2. Atualizar números citados (funções, testes, páginas) com contagens do HEAD.
- **Escopo — NÃO fazer:** não acrescentar funcionalidade que não tem etapa concluída.
- **Arquivos/objetos esperados:** `README.md`.
- **Checklist de conclusão:**
  - [ ] Tabela integração × situação no README × etapa/decisão que comprova
  - [ ] Cada número do README acompanhado do comando que o gera (na PR)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: RD-ENT-01, RD-ENT-02 → resolvido (E031, E032, E193)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E194 — Registrar as regras de negócio respondidas pelo dono

- **Rastreio:** CTX-06, CTX-07 (branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md`: colunas de status sem lista de valores válidos; nenhuma regra escrita à mão)
- **Onda / ordem:** Fechamento · depois de E190 · paralelizável com E191, E192, E193
- **Objetivo de negócio:** as regras que hoje só existem na cabeça do dono ficam escritas onde os agentes leem.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D27
- **Contexto mínimo (da fonte):** o contexto de 13/11/2026 aponta 17 colunas de status sem lista de valores válidos e nenhuma regra de negócio registrada manualmente. D27 é a lista de perguntas ao dono (incluindo os valores sem equivalente achados em E078).
- **Escopo — fazer:**
  1. Transcrever as respostas de D27 para o arquivo de regras manuais previsto em `docs/agentes/contexto-autonomo.md`, cada uma com data e quem respondeu.
  2. Listar as perguntas sem resposta como pendência.
- **Escopo — NÃO fazer:** não deduzir regra do código e registrá-la como decisão do dono; não criar restrição no banco aqui.
- **Arquivos/objetos esperados:** arquivo de regras manuais em `docs/`.
- **Checklist de conclusão:**
  - [ ] Decisão D27 registrada (quem/quando), com o número de perguntas respondidas e pendentes
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: CTX-06, CTX-07 → resolvido (E194) ou parcial com a lista pendente
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E195 — Regerar inventário e contexto no HEAD final

- **Rastreio:** INV-E-05 (`inventario/estado/edges.json`), OBS-AG-26, OBS-AG-27 (`docs/agentes/contexto-autonomo.md`)
- **Onda / ordem:** Fechamento · depois de E191, E192 e E193 · paralelizável com E194
- **Objetivo de negócio:** os retratos automáticos do sistema ficam com a data do fim do ciclo.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** mesmos comandos de E061.
- **Escopo — fazer:**
  1. Rodar `npm run inventario:rotas` e `npm run inventario:edges`; commitar em PR.
  2. Disparar a geração da branch `contexto`.
- **Escopo — NÃO fazer:** não editar os JSON à mão.
- **Arquivos/objetos esperados:** `inventario/estado/*.json`.
- **Checklist de conclusão:**
  - [ ] `gerado_em` dos dois JSON = data desta etapa
  - [ ] `rotas.json` com 0 problemas; `sem_chamador_no_repo` só com funções de gatilho externo documentado
  - [ ] Branch `contexto` com commit gerado a partir do HEAD final (hashes registrados)
  - [ ] PR mergeada na `main`
- **Evidência a anexar no fechamento:** link da PR, hashes.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E196 — Reconciliar o inventário de itens

- **Rastreio:** OBS-AG-22 (`AGENTS.md` §Onde olhar primeiro: documentos antigos "podem contradizer" o estado real)
- **Onda / ordem:** Fechamento · depois de E195 · paralelizável com E197
- **Objetivo de negócio:** cada item levantado no início tem um destino final conhecido.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a matriz de rastreabilidade (`../matriz_rastreabilidade.md`) lista os 214 itens e as etapas de cada um.
- **Escopo — fazer:**
  1. Acrescentar à matriz a coluna "situação final": resolvido (etapa), bloqueado (decisão), descartado por decisão, não resolvido (motivo).
  2. Conferir que cada "resolvido" tem a linha "Inventário atualizado" marcada na etapa citada.
- **Escopo — NÃO fazer:** não marcar resolvido sem evidência na etapa.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/matriz_rastreabilidade.md`.
- **Checklist de conclusão:**
  - [ ] 214 itens com situação final preenchida (contagem por situação registrada)
  - [ ] 0 itens "resolvido" sem etapa concluída no CSV
  - [ ] PR mergeada na `main`
- **Evidência a anexar no fechamento:** link da PR, contagens.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E197 — Reconferir decisões pendentes e etapas bloqueadas

- **Rastreio:** OBS-AG-11, MP-A9, QA-R2, PM-31, PM-42, PM-49 (amostra dos itens que ficaram só como decisão do dono, sem etapa de execução)
- **Onda / ordem:** Fechamento · depois de E195 · paralelizável com E196
- **Objetivo de negócio:** o dono recebe uma lista curta e atual do que ainda depende dele.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** as decisões D01–D33 estão em `../PLANO_200_ETAPAS.md`; parte dos itens não tem etapa porque depende só de escolha (por exemplo PenTest externo, API pública, calendários).
- **Escopo — fazer:**
  1. Para cada decisão: respondida (quando, por quem, o que) ou pendente.
  2. Para cada etapa com status bloqueada no CSV: a decisão que falta e se o contexto mudou (reconferir o item no código do HEAD).
- **Escopo — NÃO fazer:** não tomar decisão pelo dono; não executar etapa bloqueada.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/PLANO_200_ETAPAS.md` (seção de decisões), CSV.
- **Checklist de conclusão:**
  - [ ] Tabela das 33 decisões com situação
  - [ ] Lista das etapas bloqueadas com a decisão que falta e a reconferência do item
  - [ ] Resultado registrado no plano + decisão de fluxo: lista entregue a E199
- **Evidência a anexar no fechamento:** as duas tabelas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E198 — Fazer a mini-auditoria dos itens tocados

- **Rastreio:** OBS-AG-22, QA-R14, OBS-AG-03 (amostra: documentação × realidade, avisos do banco, CI)
- **Onda / ordem:** Fechamento · depois de E196 e E197 · não paralelizável
- **Objetivo de negócio:** confirmar que o que foi dado como resolvido continua resolvido no fim do ciclo.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** os comandos de verificação estão nos checklists das etapas.
- **Escopo — fazer:**
  1. Sortear 20 etapas concluídas (pelo menos 2 por onda) e repetir o comando ou teste do checklist de cada uma no HEAD e em produção.
  2. Repetir sempre: `ci.yml` na `main`, comparação de migrations (E049), advisors do banco (E069), busca por valor com formato de credencial nos arquivos versionados.
- **Escopo — NÃO fazer:** não corrigir aqui; regressão reabre a etapa de origem e entra no relatório.
- **Arquivos/objetos esperados:** nenhum arquivo de código.
- **Checklist de conclusão:**
  - [ ] Tabela das 20 etapas com "mantém" ou "regrediu"
  - [ ] 4 verificações fixas registradas
  - [ ] Resultado registrado no plano + decisão de fluxo: regressões reabertas no CSV e levadas a E199
- **Evidência a anexar no fechamento:** saída dos comandos.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E199 — Emitir o relatório final de cobertura para o dono

- **Rastreio:** OBS-AG-22 (`AGENTS.md` §Onde olhar primeiro)
- **Onda / ordem:** Fechamento · depois de E198 · não paralelizável
- **Objetivo de negócio:** o dono lê em uma página o que mudou no negócio, o que ficou de fora e o que depende dele.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** insumos: CSV final, matriz reconciliada (E196), decisões (E197), mini-auditoria (E198).
- **Escopo — fazer:**
  1. Escrever `RELATORIO_FINAL.md` na pasta do plano: números (itens resolvidos, bloqueados, descartados, não resolvidos; etapas concluídas e bloqueadas), efeitos no negócio por onda, regressões, decisões pendentes, o que não foi verificado e por quê.
- **Escopo — NÃO fazer:** não afirmar "funcionando" sem citar a evidência; não detalhar falha de segurança aberta (repositório público: citar o ID e "reconfirmar antes de mexer").
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/RELATORIO_FINAL.md`.
- **Checklist de conclusão:**
  - [ ] Os números do relatório batem com o CSV e a matriz (conferência anexada)
  - [ ] Cada afirmação de resultado cita etapa e evidência
  - [ ] PR mergeada na `main`
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E200 — Arquivar o plano e listar o que fica para o próximo ciclo

- **Rastreio:** OBS-AG-22 (`AGENTS.md` §Onde olhar primeiro), MP-M10 (`docs/MELHORIAS_PENDENTES.md` §3 Médio, linha M10)
- **Onda / ordem:** Fechamento · última etapa · depois de E199 · não paralelizável
- **Objetivo de negócio:** o próximo ciclo começa de uma lista limpa, sem reabrir o que já foi tratado.
- **Tipo:** docs · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** as fontes antigas (`docs/MELHORIAS_PENDENTES.md`, `docs/PLANO_MELHORIAS_50_ETAPAS.md`, auditorias de 03 a 07/2026) continuam no repositório e podem ser lidas como pendência atual.
- **Escopo — fazer:**
  1. Marcar o cabeçalho de `PLANO_200_ETAPAS.md` como "encerrado em <data>" com link para o relatório final.
  2. Acrescentar no topo de cada fonte antiga um aviso de uma linha: "histórico; o estado atual está em `docs/plano-execucao-2026-12-25/`".
  3. Criar `PROXIMO_CICLO.md` com os itens bloqueados, não resolvidos e os "Achados fora de escopo" registrados durante a execução.
- **Escopo — NÃO fazer:** não apagar as fontes antigas; não criar novo plano.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/PLANO_200_ETAPAS.md`, `PROXIMO_CICLO.md`, cabeçalho das fontes antigas.
- **Checklist de conclusão:**
  - [ ] Aviso de "histórico" presente nas 11 fontes listadas no cabeçalho do plano (`rg -l` anexado)
  - [ ] `PROXIMO_CICLO.md` contém todos os itens com situação final diferente de "resolvido" ou "descartado por decisão" (contagem = a de E196)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: OBS-AG-22, MP-M10 → resolvido (E033, E191, E200)
- **Evidência a anexar no fechamento:** link da PR, contagens.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
