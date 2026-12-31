# Onda 6 — E137 a E162

> Objetivo da onda: atrair candidatos (vagas acháveis no Google), tornar a IA explicável e sem campos sensíveis, ligar as automações e fechar a conformidade com a LGPD. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`.
>
> **Qualidade local** = `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` sem erro novo.
> **Fecho de front** = PR mergeada na `main` + deploy confirmado (id registrado) + verificação em produção descrita na etapa.
> **Fecho de edge** = PR mergeada na `main` + função publicada pelo roteiro de E060 (versão registrada) + verificação em produção descrita na etapa.

### E137 — Publicar dados estruturados de vaga nas páginas públicas

- **Rastreio:** PM-28 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 28: Google for Jobs), G-03 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 3)
- **Onda / ordem:** Onda 6 · depois de E090 · paralelizável com E141, E143, E146
- **Objetivo de negócio:** as vagas aparecem no Google for Jobs, de graça.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** schema `JobPosting` completo (title, description, datePosted, validThrough, hiringOrganization, jobLocation, employmentType, baseSalary); aceite: Rich Results Test sem erro. Reconferência: não há `application/ld+json` de vaga em `src/pages/`.
- **Escopo — fazer:**
  1. Na página pública de vaga, emitir o JSON-LD `JobPosting` a partir dos dados reais da vaga.
  2. Omitir `baseSalary` quando a vaga não exibe salário; nunca emitir campo vazio ou inventado.
- **Escopo — NÃO fazer:** não emitir JSON-LD para vaga fechada; não incluir dado que a página não mostra.
- **Arquivos/objetos esperados:** página pública de vaga em `src/pages/` e helper de SEO.
- **Checklist de conclusão:**
  - [ ] Teste unitário: vaga com e sem salário geram JSON-LD válido; vaga fechada não gera
  - [ ] Qualidade local
  - [ ] Fecho de front: Rich Results Test na URL pública de 1 vaga aberta → 0 erros (captura)
  - [ ] Inventário atualizado: PM-28 → resolvido (E137); G-03 → parcial (multiposting em D04)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura do teste.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E138 — Completar o SEO por vaga

- **Rastreio:** PM-33 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 33: SEO das páginas de vaga)
- **Onda / ordem:** Onda 6 · depois de E137 · paralelizável com E141, E143, E146
- **Objetivo de negócio:** cada vaga compartilhada em rede social ou achada em busca mostra título e descrição próprios.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** title/description dinâmicos, canonical, OG/Twitter, H1 único, alt em imagens, LCP < 2,5 s; aceite: Lighthouse SEO ≥ 95.
- **Escopo — fazer:**
  1. Medir primeiro: Lighthouse (SEO e LCP) em 1 vaga pública e registrar o que falta da lista.
  2. Implementar só os itens ausentes.
- **Escopo — NÃO fazer:** não migrar para renderização no servidor (mudança de arquitetura: registrar como achado se o aceite não for alcançável sem ela).
- **Arquivos/objetos esperados:** página pública de vaga, helper de SEO, `index.html`.
- **Checklist de conclusão:**
  - [ ] Medição inicial registrada (nota SEO, LCP, itens ausentes)
  - [ ] Qualidade local
  - [ ] Fecho de front: Lighthouse SEO ≥ 95 e LCP < 2,5 s na mesma vaga (relatório anexado), ou achado registrado com a nota obtida
  - [ ] Inventário atualizado: PM-33 → resolvido (E138) ou parcial com motivo
- **Evidência a anexar no fechamento:** relatórios Lighthouse antes/depois, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E139 — Criar o sitemap dinâmico de vagas abertas

- **Rastreio:** PM-29 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 29: Sitemap dinâmico de vagas)
- **Onda / ordem:** Onda 6 · depois de E060 e E081 · paralelizável com E137, E141
- **Objetivo de negócio:** buscadores descobrem vaga nova no mesmo dia.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `sitemap-vagas.xml` gerado por edge function, com `lastmod` por vaga; aceite: sitemap válido, só vagas abertas. Reconferência: `public/robots.txt` existe; não há sitemap.
- **Escopo — fazer:**
  1. Função pública, somente leitura, com limite de requisições, que devolve XML com a URL pública e o `lastmod` de cada vaga aberta.
  2. Cache de resposta de pelo menos 1 hora.
- **Escopo — NÃO fazer:** não listar vaga fechada, rascunho ou interna; não expor campo além de URL e data.
- **Arquivos/objetos esperados:** `supabase/functions/sitemap-vagas/index.ts`, `supabase/config.toml`.
- **Checklist de conclusão:**
  - [ ] Teste: resposta é XML válido; vaga fechada de teste não aparece
  - [ ] Fecho de edge: chamada à função publicada devolve HTTP 200, `content-type` XML e número de URLs = número de vagas abertas (contagem conferida)
- **Evidência a anexar no fechamento:** link da PR, versão publicada, contagem.
- **Rollback:** reverter a PR e despublicar a função.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E140 — Publicar a rota do sitemap e o robots no deploy

- **Rastreio:** PM-29 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 29: "referenciado no `robots.txt`")
- **Onda / ordem:** Onda 6 · depois de E005 e E139 · paralelizável com E141, E143
- **Objetivo de negócio:** o sitemap fica no endereço do próprio site, onde os buscadores procuram.
- **Tipo:** infra · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a trilha de deploy que serve a produção vem de E005. Não há `vercel.json` na raiz hoje; criar um arquivo de configuração de deploy muda o comportamento de todas as rotas, por isso R3.
- **Escopo — fazer:**
  1. Na configuração da trilha de deploy real, adicionar a reescrita de `/sitemap-vagas.xml` para a função de E139, sem alterar as demais rotas.
  2. Acrescentar a linha `Sitemap:` em `public/robots.txt`.
- **Escopo — NÃO fazer:** não incluir cabeçalhos de segurança aqui (E185); não mudar regra de cache ou redirecionamento existente.
- **Arquivos/objetos esperados:** arquivo de configuração do deploy, `public/robots.txt`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes do merge
  - [ ] Estado anterior registrado: configuração de deploy antes da mudança
  - [ ] PR mergeada na `main` e deploy confirmado (id registrado)
  - [ ] Em produção: `/sitemap-vagas.xml` devolve HTTP 200 com XML; `/robots.txt` contém a linha `Sitemap:`
  - [ ] Em produção: página inicial, login e 1 rota interna continuam respondendo (sem regressão de rota)
  - [ ] Inventário atualizado: PM-29 → resolvido (E139, E140)
- **Evidência a anexar no fechamento:** id do deploy, respostas HTTP.
- **Rollback:** reverter a PR e confirmar o deploy anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E141 — Verificar o que a explicação do score já persiste e exibe

- **Rastreio:** PM-24 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 24: Explicabilidade do score)
- **Onda / ordem:** Onda 6 · depois de E003 · paralelizável com E143, E146
- **Objetivo de negócio:** saber em quais telas o recrutador vê um número de match sem saber de onde veio.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** persistir o detalhamento (skills 40 / experiência 35 / formação 25 + comportamental) e mostrar "por que este score"; aceite: todo score exibido tem detalhamento. Reconferência: item parcial; `ai-screening` já devolve um bloco de match por habilidades.
- **Escopo — fazer:**
  1. Listar as telas que exibem score (`rg -n "score" src/components src/pages -l` e leitura).
  2. Para cada uma: o detalhamento existe no dado? É mostrado?
  3. No banco, somente leitura: onde o detalhamento é gravado e o percentual de scores com detalhamento.
- **Escopo — NÃO fazer:** não alterar tela nem função.
- **Arquivos/objetos esperados:** `supabase/functions/match-score`, `supabase/functions/ai-screening`, componentes de score (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela tela × tem dado (sim/não) × mostra (sim/não)
  - [ ] Percentual de scores com detalhamento registrado
  - [ ] Resultado registrado no plano + decisão de fluxo: tudo "sim/sim" → fechar PM-24 e pular E142; senão → E142 com a lista
- **Evidência a anexar no fechamento:** a tabela e a consulta.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E142 — Completar o "por que este score" em todo score exibido

- **Rastreio:** PM-24 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 24), G-07 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 8 e Etapa 20, gap 7)
- **Onda / ordem:** Onda 6 · depois de E141 · paralelizável com E137, E139
- **Objetivo de negócio:** o recrutador consegue justificar por que um candidato ficou à frente de outro.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** lista de telas vem de E141.
- **Escopo — fazer:**
  1. Componente único de detalhamento (pesos e pontos por dimensão) reutilizado em cada tela da lista.
  2. Onde o dado não existe para scores antigos, mostrar "detalhamento indisponível para este cálculo" em vez de números inventados.
- **Escopo — NÃO fazer:** não mudar a fórmula nem os pesos; não recalcular scores antigos (gera custo de IA; se o dono quiser, é decisão D25).
- **Arquivos/objetos esperados:** componentes de score em `src/components/match/` e telas listadas em E141.
- **Checklist de conclusão:**
  - [ ] Tabela de E141 refeita: todas as telas "mostra = sim"
  - [ ] Teste: score sem detalhamento mostra a mensagem de indisponível
  - [ ] Qualidade local
  - [ ] Fecho de front: abrir o detalhamento em 2 telas com candidato de teste (capturas)
  - [ ] Inventário atualizado: PM-24 → resolvido (E142)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, capturas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E143 — Listar os campos enviados aos prompts de IA

- **Rastreio:** PM-27 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 27: Guardrails de viés, prioridade P0)
- **Onda / ordem:** Onda 6 · depois de E002 · paralelizável com E141, E146
- **Objetivo de negócio:** saber exatamente quais dados pessoais do candidato chegam ao modelo de IA.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D22 (esta etapa produz o dado para a decisão)
- **Contexto mínimo (da fonte):** a fonte manda remover nome, idade, gênero, foto, endereço e escola do prompt. Reconferência de 31/12/2026: o item não foi iniciado; em `supabase/functions/ai-screening/index.ts` o prompt ainda inclui o nome do candidato.
- **Escopo — fazer:**
  1. Para cada função que chama o modelo (`ai-screening`, `match-score`, `parse-resume`, `generate-scorecard` e as demais que leem a chave do provedor), listar os campos do candidato inseridos no prompt, com arquivo:linha.
  2. Marcar cada campo: sensível (lista da fonte) ou não.
- **Escopo — NÃO fazer:** não alterar prompt.
- **Arquivos/objetos esperados:** `supabase/functions/*/index.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela função × campo × sensível (sim/não) × arquivo:linha
  - [ ] Resultado registrado no plano + decisão de fluxo: tabela entregue ao dono para D22; 0 sensíveis → pular E144 e ir a E145
- **Evidência a anexar no fechamento:** a tabela.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E144 — Tirar campos sensíveis dos prompts e subir a versão do cache

- **Rastreio:** PM-27 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 27)
- **Onda / ordem:** Onda 6 · depois de E115 e E143 · paralelizável com E137, E142
- **Objetivo de negócio:** a triagem por IA avalia competência, não quem a pessoa é.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D22
- **Contexto mínimo (da fonte):** lista vem de E143; D22 confirma a lista de campos a retirar. Regra do projeto: mudança de prompt exige subir a versão do cache de IA.
- **Escopo — fazer:**
  1. Remover dos prompts os campos marcados sensíveis e confirmados em D22.
  2. Subir a versão do cache de cada função alterada.
- **Escopo — NÃO fazer:** não mudar critérios nem pesos de avaliação; não reprocessar candidaturas antigas.
- **Arquivos/objetos esperados:** funções listadas em E143.
- **Checklist de conclusão:**
  - [ ] Decisão D22 registrada (quem/quando)
  - [ ] Tabela de E143 refeita: 0 campos sensíveis nos prompts
  - [ ] Versão do cache alterada em cada função tocada (diff)
  - [ ] Fecho de edge: triagem de 1 candidatura de teste conclui com resultado válido
- **Evidência a anexar no fechamento:** link da PR, versões publicadas.
- **Rollback:** reverter a PR e republicar as versões anteriores.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E145 — Criar o teste que falha se campo sensível voltar ao prompt

- **Rastreio:** PM-27 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 27: "teste automatizado que falha se um campo sensível vazar"; aceite "teste no CI")
- **Onda / ordem:** Onda 6 · depois de E144 · paralelizável com E137, E142
- **Objetivo de negócio:** a proteção contra viés não se perde em uma mudança futura.
- **Tipo:** testes · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D22
- **Contexto mínimo (da fonte):** ver E143 e E144.
- **Escopo — fazer:**
  1. Extrair a montagem de cada prompt para função testável (sem mudar o texto).
  2. Teste que monta o prompt com um candidato fictício de valores marcados e falha se algum valor sensível aparecer.
- **Escopo — NÃO fazer:** não chamar o modelo no teste.
- **Arquivos/objetos esperados:** funções de E143 e seus testes.
- **Checklist de conclusão:**
  - [ ] Teste passa no estado atual e falha quando um campo sensível é reintroduzido de propósito (demonstração registrada e revertida)
  - [ ] Teste incluído no comando que o CI executa (se E039 concluída: id da execução)
  - [ ] PR mergeada na `main`
  - [ ] Inventário atualizado: PM-27 → resolvido (E144, E145)
- **Evidência a anexar no fechamento:** link da PR, saída do teste nos dois casos.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E146 — Verificar onde as regras de automação são executadas

- **Rastreio:** PM-41 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 41: Automações por etapa)
- **Onda / ordem:** Onda 6 · depois de E001 · paralelizável com E141, E143
- **Objetivo de negócio:** saber se as regras que o recrutador configura disparam sozinhas ou só existem no cadastro.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede ligar o motor de workflow às transições de pipeline; aceite: mover etapa dispara a automação configurada, com log. Reconferência: item parcial; existe `src/hooks/useRegrasAutomacao.ts`.
- **Escopo — fazer:**
  1. Ler `useRegrasAutomacao.ts` e os pontos que mudam a etapa de uma candidatura; registrar se algum avalia e executa as regras.
  2. Registrar onde ficaria o log de execução (tabela existente ou não).
- **Escopo — NÃO fazer:** não alterar código.
- **Arquivos/objetos esperados:** `src/hooks/useRegrasAutomacao.ts`, hooks de candidatura (leitura).
- **Checklist de conclusão:**
  - [ ] Respostas registradas: regras são executadas na mudança de etapa? (sim/não, arquivo:linha); existe log? (sim/não)
  - [ ] Resultado registrado no plano + decisão de fluxo: sim/sim → fechar PM-41 e pular E147/E148; senão → E147
- **Evidência a anexar no fechamento:** trechos de código citados.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E147 — Disparar as regras de automação na mudança de etapa

- **Rastreio:** PM-41 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 41)
- **Onda / ordem:** Onda 6 · depois de E134 e E146 · paralelizável com E137, E139
- **Objetivo de negócio:** mover o candidato de etapa envia sozinho o e-mail ou lembrete configurado.
- **Tipo:** front · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** exemplos da fonte: e-mail de recusa, lembrete de teste, pesquisa pós-processo. Regra do projeto: comunicação com candidato nunca falha em silêncio (vai para a fila de reenvio).
- **Escopo — fazer:**
  1. No ponto único de mudança de etapa (individual e em lote), avaliar as regras ativas da vaga e executar as ações pelos serviços de envio existentes.
  2. Garantir que cada regra dispara uma vez por transição (sem duplicar em re-render ou repetição).
- **Escopo — NÃO fazer:** não criar tipos novos de ação; não enviar nada para candidatos reais em teste.
- **Arquivos/objetos esperados:** `src/hooks/useRegrasAutomacao.ts`, hook de mudança de etapa.
- **Checklist de conclusão:**
  - [ ] Teste: transição com regra ativa chama o serviço de envio 1 vez; sem regra, 0 vezes
  - [ ] Qualidade local
  - [ ] Fecho de front: com vaga e candidato de teste, mover de etapa → 1 e-mail registrado no histórico de comunicações
- **Evidência a anexar no fechamento:** link da PR, id do deploy, registro da comunicação de teste.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E148 — Exibir o log das automações executadas

- **Rastreio:** PM-41 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 41: aceite "com log")
- **Onda / ordem:** Onda 6 · depois de E147 · paralelizável com E137, E139
- **Objetivo de negócio:** o recrutador confere o que o sistema enviou sozinho e quando.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** E146 informa se já existe tabela de log. Se não existir, criar tabela é mudança de banco: parar e abrir o par preparar/aplicar com aprovação, antes desta etapa.
- **Escopo — fazer:**
  1. Gravar cada execução de regra (regra, candidatura, ação, resultado, data) na tabela de log existente.
  2. Mostrar o log na tela de regras e na linha do tempo da candidatura.
- **Escopo — NÃO fazer:** não criar tabela nesta etapa.
- **Arquivos/objetos esperados:** tela de regras de automação, linha do tempo da candidatura.
- **Checklist de conclusão:**
  - [ ] Teste: execução com sucesso e com falha geram linha de log
  - [ ] Qualidade local
  - [ ] Fecho de front: a execução de teste de E147 aparece nas duas telas
  - [ ] Inventário atualizado: PM-41 → resolvido (E147, E148)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, capturas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E149 — Enviar lembretes de entrevista por e-mail e WhatsApp em duas janelas

- **Rastreio:** PM-43 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 43: Lembretes multicanal), G-09 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 9 — só a parte de comunicação por canal real; a conexão de calendário, Slack e Teams é a decisão D05)
- **Onda / ordem:** Onda 6 · depois de E057 e E081 · paralelizável com E137, E142
- **Objetivo de negócio:** menos falta em entrevista.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** estender `interview-reminders` para e-mail + WhatsApp em T-24h e T-1h, com opt-out e fila de reenvio. Reconferência: a função envia só e-mail, com janela padrão de 24 h.
- **Escopo — fazer:**
  1. Acrescentar a janela de 1 h e o envio por WhatsApp pelo serviço já existente.
  2. Marcar cada lembrete enviado (entrevista + janela + canal) para não repetir.
  3. Falha de envio vai para a fila de reenvio; respeitar a preferência de não receber, se o cadastro tiver esse campo (se não tiver, registrar e não enviar WhatsApp sem ele — depende de E157).
- **Escopo — NÃO fazer:** não agendar aqui (E150); não enviar para contatos reais em teste.
- **Arquivos/objetos esperados:** `supabase/functions/interview-reminders/index.ts`.
- **Checklist de conclusão:**
  - [ ] Teste: entrevista a 24 h e a 1 h geram 1 lembrete por canal; segunda execução não repete
  - [ ] Teste: falha do provedor gera item na fila de reenvio
  - [ ] Fecho de edge: chamada manual com entrevista de teste envia para o contato de teste (registro no histórico)
- **Evidência a anexar no fechamento:** link da PR, versão publicada, registro do envio de teste.
- **Rollback:** reverter a PR e republicar a versão anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E150 — Agendar o disparo dos lembretes de entrevista

- **Rastreio:** PM-43 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 43: aceite "lembretes entregues nas duas janelas")
- **Onda / ordem:** Onda 6 · depois de E055 e E149 · paralelizável com E137, E142
- **Objetivo de negócio:** os lembretes saem sozinhos, sem alguém apertar botão.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** hoje a função é chamada pela tela (`src/hooks/useInterviewReminders.ts`). O padrão de agendamento versionado vem de E054/E055.
- **Escopo — fazer:**
  1. Migration com o agendamento periódico da função (mesmo padrão e mesmo cofre de segredo de E054).
  2. Aplicar após aprovação e conferir um ciclo.
- **Escopo — NÃO fazer:** não escrever segredo no arquivo; não remover o disparo manual da tela.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `cron.job`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: lista de agendamentos antes
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] 1 execução agendada `succeeded` registrada; entrevista de teste recebeu os lembretes das duas janelas
  - [ ] Inventário atualizado: PM-43 → resolvido (E149, E150); G-09 → parcial (D05)
- **Evidência a anexar no fechamento:** registro do agendador, registro da aprovação.
- **Rollback:** `cron.unschedule` do job criado; reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E151 — Verificar se o gestor enxerga só as próprias vagas

- **Rastreio:** PM-35 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 35: aceite "gestor só vê suas vagas")
- **Onda / ordem:** Onda 6 · depois de E003 e E023 · paralelizável com E141, E143
- **Objetivo de negócio:** um gestor não vê candidatos e vagas de outra área.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede "RLS por gestor". O portal já usa dados reais (`useHiringManagerData`); a regra de acesso no banco não foi lida. Reconfirmar antes de mexer.
- **Escopo — fazer:**
  1. Com dois gestores de teste de áreas diferentes, consultar vagas e candidaturas pela API com a sessão de cada um.
  2. Registrar se cada um recebe linhas do outro.
- **Escopo — NÃO fazer:** não alterar política; não usar contas reais.
- **Arquivos/objetos esperados:** políticas de `vagas` e `candidaturas` (leitura).
- **Checklist de conclusão:**
  - [ ] Resultado registrado: gestor A vê linhas de B? (sim/não), e o inverso
  - [ ] Resultado registrado no plano + decisão de fluxo: não/não → fechar PM-35 e pular E152; senão → E152 e avisar o dono no mesmo dia
- **Evidência a anexar no fechamento:** contagens das consultas (sem dados pessoais).
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E152 — Ajustar a regra de acesso do gestor

- **Rastreio:** PM-35 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 35), G-08 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 8: portal do gestor real)
- **Onda / ordem:** Onda 6 · depois de E133 e E151 · paralelizável com E137, E142
- **Objetivo de negócio:** o gestor acessa só as vagas em que é responsável.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** resultado de E151. Como o sistema sabe de quem é a vaga (campo de gestor responsável) deve ser lido do schema antes de escrever a política.
- **Escopo — fazer:**
  1. PR com a migration que restringe leitura e ações do papel gestor às vagas em que ele é o responsável, com rollback.
  2. Após aprovação: merge, aplicação e repetição do teste de E151.
- **Escopo — NÃO fazer:** não alterar o acesso de admin e recrutador; não criar o conceito de membros por vaga (PM-38, decisão D21).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, políticas de `vagas` e `candidaturas`.
- **Checklist de conclusão:**
  - [ ] PR aberta com plano de rollback
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: definição das políticas alteradas
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] Teste de E151 repetido: não/não; admin e recrutador continuam vendo todas as vagas
  - [ ] Inventário atualizado: PM-35, G-08 → resolvido (E023, E134, E152)
- **Evidência a anexar no fechamento:** resultado do teste, registro da aprovação.
- **Rollback:** aplicar o SQL de rollback da PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E153 — Entregar a exportação real dos dados do titular

- **Rastreio:** AR-LGPD (`audit_report.md`, item de conformidade LGPD), AE-13-GDPR (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13: GDPR Service)
- **Onda / ordem:** Onda 6 · depois de E019 e E081 · paralelizável com E137, E142
- **Objetivo de negócio:** quando um candidato pede seus dados, a empresa consegue entregar — obrigação legal.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D07
- **Contexto mínimo (da fonte):** as auditorias marcam a conformidade como entregue. Reconferência: `src/services/gdprService.ts` é um stub — exportar devolve só uma mensagem. E019 já tirou da tela a promessa falsa. D07 define o que entra na exportação e quem pode pedir.
- **Escopo — fazer:**
  1. Função autenticada que monta o arquivo com os dados do próprio titular (cadastro, candidaturas, comunicações, avaliações visíveis a ele), conforme D07.
  2. Ligar `gdprService.exportData` à função e registrar o pedido em auditoria.
- **Escopo — NÃO fazer:** não exportar dado de terceiros (avaliadores, outros candidatos); não permitir pedir dados de outra pessoa.
- **Arquivos/objetos esperados:** `supabase/functions/<nova>/index.ts`, `src/services/gdprService.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D07 registrada (quem/quando)
  - [ ] Teste: usuário A recebe só os próprios dados; pedido em nome de B é recusado
  - [ ] Fecho de edge: candidato de teste baixa o arquivo em produção; pedido aparece no log de auditoria
- **Evidência a anexar no fechamento:** link da PR, versão publicada, estrutura do arquivo (sem dados).
- **Rollback:** reverter a PR e despublicar a função.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E154 — Preparar a exclusão ou anonimização dos dados do titular

- **Rastreio:** AR-LGPD (`audit_report.md`, item de conformidade LGPD)
- **Onda / ordem:** Onda 6 · depois de E152 e E153 · paralelizável com E137, E142
- **Objetivo de negócio:** atender ao pedido de exclusão sem perder o histórico que a empresa precisa guardar.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D07
- **Contexto mínimo (da fonte):** reconferência: `gdprService` devolve `false` na exclusão. D07 define: excluir ou anonimizar, o que é mantido por obrigação legal e por quanto tempo. Operação irreversível sobre dado pessoal.
- **Escopo — fazer:**
  1. Migration: função que anonimiza ou exclui os dados do titular conforme D07, em transação, registrando o pedido em auditoria; acionável só pelo próprio titular ou por admin.
  2. Roteiro de teste com titular fictício.
- **Escopo — NÃO fazer:** não aplicar; não testar com pessoa real.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com a lista tabela × ação (excluir / anonimizar / manter + motivo)
  - [ ] Plano de rollback descrito (remoção da função; dado já excluído não volta — dito na PR)
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E155
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E155 — Aplicar a exclusão ou anonimização e religar a tela

- **Rastreio:** AR-LGPD (`audit_report.md`), AE-13-GDPR (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13)
- **Onda / ordem:** Onda 6 · depois de E154 · paralelizável com E137, E142
- **Objetivo de negócio:** o direito de exclusão passa a funcionar de verdade.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D07
- **Contexto mínimo (da fonte):** ver E154.
- **Escopo — fazer:**
  1. Mergear a PR de E154, aguardar o deploy e aplicar a migration.
  2. Ligar `gdprService.deleteData` à função e devolver à tela a opção retirada em E019, com confirmação em dois passos.
  3. Executar o roteiro com o titular fictício.
- **Escopo — NÃO fazer:** não executar para titular real nesta etapa.
- **Arquivos/objetos esperados:** função de E154, `src/services/gdprService.ts`, tela de privacidade.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Backup/estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Titular fictício: após o pedido, consulta por e-mail/nome devolve 0 linhas identificáveis; itens "manter" de D07 preservados
  - [ ] Pedido registrado no log de auditoria
  - [ ] Inventário atualizado: AR-LGPD → resolvido (E153, E155)
- **Evidência a anexar no fechamento:** resultado do roteiro, registro da aprovação.
- **Rollback:** reverter a PR e remover a função; dados do titular fictício não precisam ser restaurados.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E156 — Preparar consentimento e retenção persistidos

- **Rastreio:** AE-13-GDPR (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13: GDPR/LGPD Consent, Data Retention Settings)
- **Onda / ordem:** Onda 6 · depois de E155 · paralelizável com E137, E142
- **Objetivo de negócio:** a empresa prova quando cada pessoa consentiu e por quanto tempo guarda os dados.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D07
- **Contexto mínimo (da fonte):** reconferência: `GDPRConsent.tsx` só mostra aviso na tela e o serviço devolve consentimento fixo; nada é gravado. D07 define os tipos de consentimento e o prazo de retenção.
- **Escopo — fazer:**
  1. Migration: tabela de consentimentos (titular, tipo, versão do texto, data, revogação) com acesso do próprio titular e leitura de admin; tabela de configuração de retenção por empresa.
  2. Rollback: `drop` das duas tabelas.
- **Escopo — NÃO fazer:** não aplicar; não criar rotina que apaga dados por prazo (irreversível; só com decisão explícita em D07 e etapa própria).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E157
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E157 — Aplicar consentimento e retenção e religar a tela

- **Rastreio:** AE-13-GDPR (`docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` §13)
- **Onda / ordem:** Onda 6 · depois de E156 · paralelizável com E137, E142
- **Objetivo de negócio:** consentimento registrado e consultável, com opção de revogar.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D07
- **Contexto mínimo (da fonte):** ver E156.
- **Escopo — fazer:**
  1. Mergear a PR de E156, aguardar o deploy e aplicar a migration.
  2. Ligar `GDPRConsent` e a tela de retenção às tabelas (ler, gravar, revogar).
- **Escopo — NÃO fazer:** não marcar consentimento em nome de quem não consentiu (sem preenchimento retroativo).
- **Arquivos/objetos esperados:** tabelas de E156, `src/components/**/GDPRConsent.tsx`, `src/services/gdprService.ts`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Em produção, com usuário de teste: consentir → recarregar → permanece; revogar → registrado com data
  - [ ] Usuário B não lê o consentimento de A (consulta devolve 0)
  - [ ] Inventário atualizado: AE-13-GDPR → resolvido (E019, E153, E155, E157)
- **Evidência a anexar no fechamento:** capturas, resultado das consultas, registro da aprovação.
- **Rollback:** aplicar o SQL de rollback da PR de E156 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E158 — Preparar o controle de gasto de IA por empresa

- **Rastreio:** PM-26 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 26: Cache e controle de custo de IA)
- **Onda / ordem:** Onda 6 · depois de E144 e E157 · paralelizável com E137, E142
- **Objetivo de negócio:** a conta de IA não estoura sem aviso.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D25
- **Contexto mínimo (da fonte):** estender o cache com hash de (vaga + currículo) e TTL, e criar teto de gasto por empresa com alerta; aceite: reprocessar a mesma dupla não chama o modelo; o teto bloqueia com mensagem clara. Reconferência: o cache existe (`_shared/aiCache.ts`); o teto não. D25 define o valor do teto e o que acontece ao atingi-lo.
- **Escopo — fazer:**
  1. Migration: tabela de consumo de IA por empresa e mês, e configuração de teto e de alerta.
  2. Rollback: `drop` das tabelas.
- **Escopo — NÃO fazer:** não aplicar; não fixar valor de teto no código.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] Decisão D25 registrada (quem/quando; valor e comportamento)
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E159
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E159 — Aplicar o controle de gasto e bloquear com mensagem clara

- **Rastreio:** PM-26 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 26)
- **Onda / ordem:** Onda 6 · depois de E158 · paralelizável com E137, E142
- **Objetivo de negócio:** ao atingir o teto, o sistema avisa e para de gastar, em vez de falhar sem explicação.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D25
- **Contexto mínimo (da fonte):** ver E158.
- **Escopo — fazer:**
  1. Mergear a PR de E158 e aplicar a migration.
  2. Nas funções de IA: registrar o consumo a cada chamada real (não nas servidas pelo cache), checar o teto antes de chamar o modelo e devolver erro com mensagem clara quando atingido.
  3. Mostrar a mensagem na tela e o consumo do mês no painel admin.
- **Escopo — NÃO fazer:** não bloquear funções que não usam IA.
- **Arquivos/objetos esperados:** `supabase/functions/_shared/aiCache.ts` (ou módulo ao lado), funções de IA, painel admin.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: versões publicadas das funções de IA
  - [ ] PR mergeada na `main`, migration aplicada e funções publicadas
  - [ ] Empresa de teste com teto baixo: a chamada seguinte ao teto devolve a mensagem e não chama o modelo (consumo não aumenta)
  - [ ] Mesma dupla vaga + currículo reprocessada: consumo não aumenta
  - [ ] Inventário atualizado: PM-26 → resolvido (E159)
- **Evidência a anexar no fechamento:** registros de consumo antes/depois, captura da mensagem.
- **Rollback:** republicar as versões anteriores das funções; aplicar o rollback da PR de E158.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E160 — Respeitar a expiração do selo "aberto a oportunidades"

- **Rastreio:** PM-18 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 18: "com expiração automática e badge no card")
- **Onda / ordem:** Onda 6 · depois de E117 · paralelizável com E137, E142
- **Objetivo de negócio:** o selo não fica ligado para sempre em quem já não procura vaga.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência: o campo existe e é usado no filtro (`useTalentSearch`); não há tratamento de expiração. Antes de codar, conferir no schema se há campo de data para a flag; se não houver, parar e abrir o par preparar/aplicar (banco, com aprovação).
- **Escopo — fazer:**
  1. Card e filtro consideram o selo ativo só se a data de ativação estiver dentro do prazo padrão (constante única no código, valor informado na PR).
  2. Ao ligar o selo no portal, gravar a data.
- **Escopo — NÃO fazer:** não criar rotina no banco aqui (a oxigenação diária é PM-20, decisão D20).
- **Arquivos/objetos esperados:** card de talento, `useTalentSearch.ts`, portal do candidato.
- **Checklist de conclusão:**
  - [ ] Teste: selo com data fora do prazo não aparece nem entra no filtro
  - [ ] Qualidade local
  - [ ] Fecho de front: candidato de teste com data antiga não mostra o selo
  - [ ] Inventário atualizado: PM-18 → resolvido (E117, E160)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E161 — Verificar as métricas do circuit breaker no painel admin

- **Rastreio:** A360-03 (`docs/AUDITORIA_CODIGO_360.md`, recomendação "Métricas de circuit breaker exportadas para dashboard admin")
- **Onda / ordem:** Onda 6 · depois de E005 · paralelizável com E141, E143
- **Objetivo de negócio:** saber, pelo painel, quando um serviço externo (e-mail, WhatsApp, IA) está fora.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** recomendação de baixa prioridade de julho/2026. Reconferência: existe `supabase/functions/_shared/metrics.ts` e a página `/status` (`StatusPage.tsx`) menciona o circuit breaker; não foi verificado o que ela mostra com dados reais.
- **Escopo — fazer:**
  1. Abrir `/status` e o painel admin em produção e registrar se o estado do circuit breaker por serviço aparece e de onde vem o dado.
- **Escopo — NÃO fazer:** não implementar métrica nova.
- **Arquivos/objetos esperados:** `src/pages/StatusPage.tsx`, `_shared/metrics.ts`, `_shared/resilience.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Resposta registrada: o estado por serviço aparece com dado real? (sim/não, com a origem do dado)
  - [ ] Resultado registrado no plano + decisão de fluxo: sim → fechar A360-03; não → registrar como achado para o dono (não há etapa de implementação neste plano)
- **Evidência a anexar no fechamento:** capturas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E162 — Verificar a Onda 6

- **Rastreio:** PM-28, PM-29, PM-24, PM-27, PM-41, PM-43, AR-LGPD, PM-26 (amostra dos itens entregues na onda)
- **Onda / ordem:** Onda 6 · última etapa · depois de E138, E140, E142, E145, E148, E150, E152, E155, E157, E159, E160, E161 · não paralelizável
- **Objetivo de negócio:** confirmar que atração, IA, automações e LGPD funcionam juntas antes de abrir funcionalidades novas.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** etapas bloqueadas por D02, D07, D22 ou D25 ficam registradas como bloqueadas.
- **Escopo — fazer:**
  1. Repetir: Rich Results Test de 1 vaga; `/sitemap-vagas.xml`; teste de viés de E145; 1 automação de teste; teste de acesso de E151; exportação de dados de 1 titular de teste; consumo de IA do mês.
  2. Atualizar o CSV com o status das etapas E137–E161.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha reabre a etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] 7 conferências registradas com "ok" ou "reabrir Exxx"
  - [ ] CSV atualizado: etapas E137–E161 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 7 (só as etapas cuja decisão do dono foi tomada)
- **Evidência a anexar no fechamento:** registro das conferências, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
