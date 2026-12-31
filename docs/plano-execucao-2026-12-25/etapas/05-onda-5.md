# Onda 5 — E109 a E136

> Objetivo da onda: completar o perfil técnico do candidato e a busca de talentos, que o plano de 26/07/2026 deixou pela metade. Leia antes as "Regras globais de execução" em `../PLANO_200_ETAPAS.md`. Etapas de banco exigem E003 e E051 concluídas e a decisão D02.
>
> **Qualidade local** = `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` sem erro novo.
> **Fecho de front** = PR mergeada na `main` + deploy confirmado (id registrado) + verificação em produção descrita na etapa.
> **Par preparar/aplicar:** toda mudança de banco tem uma etapa que abre a PR (sem merge, sem aplicar) e outra que aplica depois da aprovação. A ordem do projeto é arquivo → PR → merge → deploy do código → apply, e toda migration nova atualiza `src/integrations/supabase/types.ts` na mesma PR.

### E109 — Contar as skills cadastradas no banco

- **Rastreio:** PM-04 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 4: Seed de +400 skills)
- **Onda / ordem:** Onda 5 · depois de E003 e E051 · paralelizável com E118, E129
- **Objetivo de negócio:** saber se o catálogo de habilidades que alimenta filtros e match existe de fato.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** aceite da fonte: `select count(*) from skills` ≥ 400, sem slug duplicado. Reconferência: as tabelas foram criadas na migration `20260726181749`, mas não há nenhum seed de skills no repositório.
- **Escopo — fazer:**
  1. No banco, somente leitura: `select count(*) from skills`; contagem por categoria; slugs duplicados.
  2. `select count(*) from candidato_skills`.
- **Escopo — NÃO fazer:** não inserir dados.
- **Arquivos/objetos esperados:** tabelas `skills`, `candidato_skills` (leitura).
- **Checklist de conclusão:**
  - [ ] 3 números registrados: skills, duplicados, vínculos candidato–skill
  - [ ] Resultado registrado no plano + decisão de fluxo: ≥ 400 sem duplicado → fechar PM-04 e pular E110/E111; senão → E110
- **Evidência a anexar no fechamento:** saída das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E110 — Preparar o seed de skills por categoria com aliases

- **Rastreio:** PM-04 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 4), G-01 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 1: stack do candidato)
- **Onda / ordem:** Onda 5 · depois de E109 · paralelizável com E121
- **Objetivo de negócio:** recrutador filtra por habilidade padronizada em vez de texto livre.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** categorias pedidas: Backend, Frontend, Mobile, Data, DevOps/SRE, Security, QA, Design, Produto, Cloud; com aliases (`node`→`Node.js`, `js`→`JavaScript`).
- **Escopo — fazer:**
  1. Migration de dados idempotente (`on conflict do nothing`) com ≥ 400 skills nas 10 categorias e aliases.
  2. Rollback: `delete` restrito aos slugs inseridos e sem vínculo em `candidato_skills`.
- **Escopo — NÃO fazer:** não alterar a estrutura das tabelas; não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>_seed_skills.sql`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge; contagem de linhas do seed ≥ 400 e 0 slug repetido no arquivo (comando anexado)
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E111
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E111 — Aplicar o seed de skills

- **Rastreio:** PM-04 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 4), G-01 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 1)
- **Onda / ordem:** Onda 5 · depois de E110 · paralelizável com E121
- **Objetivo de negócio:** o catálogo de habilidades passa a existir em produção.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E109 e E110.
- **Escopo — fazer:**
  1. Mergear a PR de E110 e aplicar a migration.
  2. Repetir as consultas de E109.
- **Escopo — NÃO fazer:** não inserir skill fora do arquivo aprovado.
- **Arquivos/objetos esperados:** tabela `skills`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: contagem de E109
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] `select count(*) from skills` ≥ 400 e 0 slugs duplicados
  - [ ] Inventário atualizado: PM-04 → resolvido (E111)
- **Evidência a anexar no fechamento:** saída das consultas, registro da aprovação.
- **Rollback:** executar o `delete` de rollback da PR de E110.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E112 — Exibir e editar skills tipadas no perfil do candidato

- **Rastreio:** PM-05 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 5: aceite "perfil renderiza skills tipadas em vez de texto livre")
- **Onda / ordem:** Onda 5 · depois de E111 · paralelizável com E113, E115, E121
- **Objetivo de negócio:** o perfil mostra habilidades com nível e anos de experiência, comparáveis entre candidatos.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a tabela `candidato_skills` (nível 1–5, anos de experiência) já existe; a tela ainda depende do catálogo de E111 para ser útil.
- **Escopo — fazer:**
  1. No perfil do candidato (visão RH), listar as skills de `candidato_skills` com nível e anos.
  2. Permitir adicionar (busca no catálogo, incluindo aliases), editar nível/anos e remover.
- **Escopo — NÃO fazer:** não remover o campo de texto livre antigo (o backfill de E113 ainda precisa dele).
- **Arquivos/objetos esperados:** `src/components/candidatos/CandidatoTechProfileForm.tsx`, `CandidatoDetailSheet`, hook de skills.
- **Checklist de conclusão:**
  - [ ] Teste: adicionar, editar e remover uma skill persiste em `candidato_skills`
  - [ ] Qualidade local
  - [ ] Fecho de front: em um candidato de teste, adicionar "React nível 4" e recarregar a página → permanece
  - [ ] Inventário atualizado: PM-05 → resolvido (E112)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E113 — Criar o script de backfill de skills com simulação e relatório

- **Rastreio:** PM-06 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 6: Backfill a partir do texto livre)
- **Onda / ordem:** Onda 5 · depois de E111 · paralelizável com E112, E115, E121
- **Objetivo de negócio:** os candidatos já cadastrados entram nos filtros novos sem redigitação.
- **Tipo:** banco · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** casar `candidatos.habilidades`/currículo com `skills.aliases` e popular `candidato_skills`; aceite: ≥ 80% dos termos mapeados e log dos não casados.
- **Escopo — fazer:**
  1. Script SQL ou Node em `scripts/` com modo simulação (não grava) e modo execução, idempotente.
  2. Relatório: termos distintos, casados, não casados (lista), vínculos que seriam criados.
  3. Rodar só a simulação contra o banco oficial (leitura).
- **Escopo — NÃO fazer:** não rodar o modo execução (isso é E114); não apagar o texto livre.
- **Arquivos/objetos esperados:** `scripts/backfill-skills.*`.
- **Checklist de conclusão:**
  - [ ] Simulação executada: 4 números do relatório registrados; percentual de termos casados informado
  - [ ] Rodar a simulação duas vezes dá o mesmo resultado
  - [ ] PR mergeada na `main` (só o script)
  - [ ] Resultado registrado no plano + decisão de fluxo: ≥ 80% → E114; < 80% → completar aliases (nova PR de seed) antes de E114
- **Evidência a anexar no fechamento:** relatório da simulação.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E114 — Executar o backfill de skills em produção

- **Rastreio:** PM-06 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 6)
- **Onda / ordem:** Onda 5 · depois de E113 · paralelizável com E112, E115
- **Objetivo de negócio:** a base atual de talentos aparece nas buscas por habilidade.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** relatório de simulação vem de E113.
- **Escopo — fazer:**
  1. Mostrar o relatório de E113 ao dono e obter a aprovação.
  2. Rodar o modo execução; guardar a lista de vínculos criados (ids) para rollback.
- **Escopo — NÃO fazer:** não alterar `candidatos`; não rodar sem a lista de rollback.
- **Arquivos/objetos esperados:** tabela `candidato_skills`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da execução
  - [ ] Estado anterior registrado: `count(*)` de `candidato_skills` antes
  - [ ] Execução concluída: vínculos criados = número previsto na simulação (± novos cadastros)
  - [ ] Lista de ids criados guardada fora do repositório
  - [ ] Inventário atualizado: PM-06 → resolvido (E114)
- **Evidência a anexar no fechamento:** contagens antes/depois, registro da aprovação.
- **Rollback:** apagar de `candidato_skills` os ids da lista guardada.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E115 — Extrair senioridade, inglês, pretensão e skills no parse de currículo

- **Rastreio:** PM-07 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 7: Enriquecimento no parse de currículo)
- **Onda / ordem:** Onda 5 · depois de E081 e E111 · paralelizável com E112, E113, E121
- **Objetivo de negócio:** subir um currículo preenche o perfil técnico sem digitação.
- **Tipo:** edge function · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `parse-resume` deve devolver senioridade, nível de inglês, pretensão salarial e skills normalizadas. Regra do projeto: mudança de prompt ou formato exige subir a versão do cache de IA (`docs/agentes/regras-dominio.md`).
- **Escopo — fazer:**
  1. Acrescentar os 4 campos ao esquema de saída de `parse-resume`, normalizando skills contra o catálogo (slug ou alias).
  2. Subir a versão do cache dessa função.
  3. Publicar pelo roteiro de E060.
- **Escopo — NÃO fazer:** não enviar ao modelo campos fora do currículo; não gravar no cadastro aqui (E116).
- **Arquivos/objetos esperados:** `supabase/functions/parse-resume/index.ts`.
- **Checklist de conclusão:**
  - [ ] Teste da função com 2 currículos de exemplo fictícios: os 4 campos vêm preenchidos e as skills existem no catálogo
  - [ ] Versão do cache alterada no diff
  - [ ] PR mergeada na `main` e função publicada (versão registrada)
  - [ ] Verificação em produção: upload de um currículo de teste devolve os 4 campos (resposta registrada sem dados pessoais)
- **Evidência a anexar no fechamento:** link da PR, versão publicada.
- **Rollback:** reverter a PR e republicar a versão anterior.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E116 — Gravar os campos extraídos no cadastro após o upload

- **Rastreio:** PM-07 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 7: aceite "upload de currículo preenche os campos sem digitação manual")
- **Onda / ordem:** Onda 5 · depois de E115 · paralelizável com E113, E121
- **Objetivo de negócio:** o que a IA leu do currículo fica salvo no perfil, com revisão do recrutador.
- **Tipo:** front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** ver E115.
- **Escopo — fazer:**
  1. Após o parse, pré-preencher senioridade, inglês, pretensão e skills no formulário e gravar ao confirmar.
  2. Marcar visualmente os campos vindos da IA até o usuário confirmar.
- **Escopo — NÃO fazer:** não gravar sem confirmação do usuário; não sobrescrever campo já preenchido à mão.
- **Arquivos/objetos esperados:** componentes de upload de currículo e formulário do candidato em `src/components/candidatos/`.
- **Checklist de conclusão:**
  - [ ] Teste: resposta simulada do parse preenche os 4 campos; campo já preenchido não é sobrescrito
  - [ ] Qualidade local
  - [ ] Fecho de front: upload de currículo de teste → confirmar → recarregar → 4 campos gravados
  - [ ] Inventário atualizado: PM-07 → resolvido (E115, E116)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E117 — Permitir que o candidato edite o próprio perfil técnico no portal

- **Rastreio:** PM-08 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 8: campos novos "no cadastro RH e no portal do candidato"), PM-18 (etapa 18: flag no portal do candidato)
- **Onda / ordem:** Onda 5 · depois de E112 · paralelizável com E113, E116, E121
- **Objetivo de negócio:** o candidato mantém o próprio perfil atualizado, sem depender do RH.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** reconferência: `CandidatoTechProfileForm` só é usado em `CandidatoDetailSheet` (visão RH); o portal do candidato não tem o formulário nem o seletor "aberto a oportunidades".
- **Escopo — fazer:**
  1. Incluir no portal do candidato o formulário de perfil técnico (mesmos campos, validação Zod) e as skills de E112.
  2. Incluir o seletor "aberto a oportunidades".
  3. Antes de codar, confirmar por leitura das políticas que o candidato só altera a própria linha; se não, parar e registrar (a correção é de banco, com aprovação).
- **Escopo — NÃO fazer:** não criar política de banco nesta etapa; não usar cor fixa.
- **Arquivos/objetos esperados:** páginas do portal do candidato em `src/pages/` e `src/components/candidato*/`.
- **Checklist de conclusão:**
  - [ ] Teste: candidato logado salva os campos e a flag
  - [ ] Qualidade local
  - [ ] Fecho de front: com candidato de teste, editar senioridade e ligar a flag → visível na visão RH
  - [ ] Inventário atualizado: PM-08 → resolvido (E117); PM-18 → parcial (expiração em E160)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, capturas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E118 — Verificar coluna, gatilho e dicionário da busca textual

- **Rastreio:** PM-13 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 13: Full-text search GIN)
- **Onda / ordem:** Onda 5 · depois de E003 e E051 · paralelizável com E109, E129
- **Objetivo de negócio:** saber o que já existe no banco para a busca por texto e o que falta.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede coluna `search_vector`, índice GIN, trigger e dicionário `portuguese`. Reconferência: `20251226000023_fts_indexes.sql` cria colunas de busca, mas a consulta de talentos (`search_candidatos`) não as usa.
- **Escopo — fazer:**
  1. No banco, somente leitura: a coluna existe em `candidatos`? Há índice GIN? Há trigger? Qual dicionário?
  2. Percentual de linhas com a coluna preenchida.
- **Escopo — NÃO fazer:** não criar índice nem trigger.
- **Arquivos/objetos esperados:** `information_schema`, `pg_indexes`, `pg_trigger` (leitura).
- **Checklist de conclusão:**
  - [ ] 5 respostas registradas (coluna, índice, trigger, dicionário, % preenchido)
  - [ ] Resultado registrado no plano + decisão de fluxo: lista do que falta entregue a E119
- **Evidência a anexar no fechamento:** saída das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E119 — Preparar a migration da busca textual em português

- **Rastreio:** PM-13 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 13)
- **Onda / ordem:** Onda 5 · depois de E111 e E118 · paralelizável com E112, E121
- **Objetivo de negócio:** buscar candidato por qualquer palavra do perfil, rápido.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** lista do que falta vem de E118.
- **Escopo — fazer:**
  1. Migration que completa o que falta (coluna gerada ou trigger, índice GIN criado de forma concorrente, dicionário `portuguese`) e acrescenta o parâmetro de texto à função `search_candidatos` usando a coluna.
  2. Rollback: versão anterior da função e `drop` dos objetos novos.
- **Escopo — NÃO fazer:** não aplicar; não alterar os filtros existentes da função.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `src/integrations/supabase/types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge
  - [ ] Estado anterior registrado: definição atual de `search_candidatos`
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E120
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E120 — Aplicar a busca textual e ligá-la à consulta de talentos

- **Rastreio:** PM-13 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 13), G-04 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 4: filtros avançados + busca booleana)
- **Onda / ordem:** Onda 5 · depois de E119 · paralelizável com E112, E121
- **Objetivo de negócio:** a caixa de busca da tela de talentos encontra por texto do perfil inteiro.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E118 e E119. A tela usa `src/hooks/useTalentSearch.ts`.
- **Escopo — fazer:**
  1. Mergear a PR de E119, aguardar o deploy e aplicar a migration.
  2. Em `useTalentSearch`, enviar o texto digitado ao novo parâmetro.
- **Escopo — NÃO fazer:** não mudar o layout dos filtros.
- **Arquivos/objetos esperados:** função `search_candidatos`, `src/hooks/useTalentSearch.ts`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Em produção: buscar um termo que só existe no resumo de um candidato de teste → ele aparece
  - [ ] `explain analyze` da consulta com texto usa o índice GIN (plano anexado)
  - [ ] Inventário atualizado: PM-13 → resolvido (E120); desempenho medido em E135
- **Evidência a anexar no fechamento:** plano da consulta, id do deploy.
- **Rollback:** aplicar o SQL de rollback da PR de E119 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E121 — Criar o parser de busca booleana com testes

- **Rastreio:** PM-12 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 12: Busca booleana)
- **Onda / ordem:** Onda 5 · depois de E001 · paralelizável com E112, E113, E115
- **Objetivo de negócio:** recrutador escreve `(react OR vue) AND NOT junior` e o sistema entende.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** parser de `AND`/`OR`/`NOT`/parênteses/aspas convertendo para `tsquery`; expressão inválida não pode quebrar a página.
- **Escopo — fazer:**
  1. Função pura em `src/lib/` que converte a expressão em texto `tsquery` ou devolve erro amigável.
  2. Testes: os exemplos da fonte, aspas, parênteses desbalanceados, operador solto, entrada vazia, caracteres especiais.
- **Escopo — NÃO fazer:** não ligar à tela ainda (E123); não montar SQL por concatenação.
- **Arquivos/objetos esperados:** `src/lib/booleanSearch.ts` e teste.
- **Checklist de conclusão:**
  - [ ] ≥ 12 casos de teste passando, incluindo 4 de entrada inválida
  - [ ] Qualidade local
  - [ ] PR mergeada na `main`
- **Evidência a anexar no fechamento:** link da PR, saída dos testes.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E122 — Preparar o parâmetro booleano na consulta de talentos

- **Rastreio:** PM-12 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 12)
- **Onda / ordem:** Onda 5 · depois de E120 e E121 · paralelizável com E116, E117
- **Objetivo de negócio:** deixar o banco pronto para receber a expressão booleana.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E121; a coluna e o índice vêm de E120.
- **Escopo — fazer:**
  1. Migration que acrescenta a `search_candidatos` um parâmetro de expressão, convertido com `to_tsquery('portuguese', …)` dentro de bloco que devolve erro controlado para expressão inválida.
  2. Rollback: versão anterior da função.
- **Escopo — NÃO fazer:** não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E123
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E123 — Aplicar a busca booleana e expô-la na tela

- **Rastreio:** PM-12 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 12), G-04 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 4)
- **Onda / ordem:** Onda 5 · depois de E122 · paralelizável com E116, E117
- **Objetivo de negócio:** busca avançada disponível para o recrutador.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** aceite: `(react OR vue) AND NOT junior` funciona; expressão inválida não quebra a página.
- **Escopo — fazer:**
  1. Mergear a PR de E122, aguardar o deploy e aplicar a migration.
  2. Na tela de talentos, campo de expressão que usa o parser de E121 e mostra a mensagem de erro abaixo do campo.
- **Escopo — NÃO fazer:** não remover a busca simples.
- **Arquivos/objetos esperados:** função `search_candidatos`, `src/components/candidatos/TalentAdvancedFilters.tsx`, `useTalentSearch.ts`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: definição da função antes da mudança
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Em produção: a expressão de exemplo devolve só perfis que cumprem a regra (3 conferidos à mão)
  - [ ] Em produção: `react AND (` mostra mensagem de erro e a página continua utilizável
  - [ ] Inventário atualizado: PM-12, G-04 → resolvido (E123)
- **Evidência a anexar no fechamento:** capturas, id do deploy.
- **Rollback:** aplicar o SQL de rollback da PR de E122 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E124 — Preparar o nível mínimo por skill na consulta de talentos

- **Rastreio:** PM-11 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 11: aceite "React E TypeScript, nível ≥3")
- **Onda / ordem:** Onda 5 · depois de E123 · paralelizável com E116, E117
- **Objetivo de negócio:** filtrar quem domina a habilidade, não só quem a citou.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** reconferência: o filtro por skills com modo E/OU existe (`search_candidatos`, migration `20260726183459`); falta o nível mínimo por skill.
- **Escopo — fazer:**
  1. Migration que acrescenta à função um parâmetro de nível mínimo por skill (padrão: sem mínimo, comportamento atual).
  2. Rollback: versão anterior da função.
- **Escopo — NÃO fazer:** não aplicar; não mudar o resultado quando o parâmetro não é enviado.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E125
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E125 — Aplicar o nível mínimo por skill e expô-lo no filtro

- **Rastreio:** PM-11 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 11)
- **Onda / ordem:** Onda 5 · depois de E124 · paralelizável com E116, E117
- **Objetivo de negócio:** o recrutador escolhe "React, nível 3 ou mais" na tela.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E124. O filtro de skills fica em `src/components/candidatos/TalentSkillsFilter.tsx`.
- **Escopo — fazer:**
  1. Mergear a PR de E124, aguardar o deploy e aplicar a migration.
  2. No filtro de skills, seletor de nível mínimo (1–5) por skill escolhida.
- **Escopo — NÃO fazer:** não alterar o modo E/OU existente.
- **Arquivos/objetos esperados:** função `search_candidatos`, `TalentSkillsFilter.tsx`, `useTalentSearch.ts`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado: definição da função antes da mudança
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Em produção: "React E TypeScript, nível ≥ 3" devolve só perfis com as duas skills em nível ≥ 3 (3 conferidos)
  - [ ] Sem nível informado, o resultado é igual ao de antes (contagem comparada)
  - [ ] Inventário atualizado: PM-11 → resolvido (E125)
- **Evidência a anexar no fechamento:** capturas, contagens, id do deploy.
- **Rollback:** aplicar o SQL de rollback da PR de E124 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E126 — Preparar a tabela de buscas salvas

- **Rastreio:** PM-14 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 14: Filtros salvos)
- **Onda / ordem:** Onda 5 · depois de E097 e E125 · paralelizável com E116, E117
- **Objetivo de negócio:** a busca salva acompanha o recrutador em qualquer computador.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** `buscas_salvas` (nome, filtros jsonb, user_id) com acesso só do próprio usuário. E097 diz se a tabela antiga existe e se será reaproveitada.
- **Escopo — fazer:**
  1. Migration: criar `buscas_salvas` (ou adequar a tabela existente, conforme E097) com RLS por `auth.uid()` para ler, criar, alterar e apagar.
  2. Rollback: `drop table` (se criada aqui) ou reversão das alterações.
- **Escopo — NÃO fazer:** não aplicar; não migrar dados do navegador.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com as 4 políticas descritas
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E127
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E127 — Aplicar a tabela de buscas salvas

- **Rastreio:** PM-14 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 14)
- **Onda / ordem:** Onda 5 · depois de E126 · paralelizável com E116, E117
- **Objetivo de negócio:** o banco fica pronto para guardar as buscas.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E126.
- **Escopo — fazer:**
  1. Mergear a PR de E126 e aplicar a migration.
  2. Testar com dois usuários de teste: um não enxerga a busca do outro.
- **Escopo — NÃO fazer:** não alterar a tela (E128).
- **Arquivos/objetos esperados:** tabela `buscas_salvas`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado (resultado de E097)
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] Usuário A cria 1 linha; consulta como usuário B devolve 0 linhas
- **Evidência a anexar no fechamento:** saída do teste, registro da aprovação.
- **Rollback:** aplicar o SQL de rollback da PR de E126.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E128 — Trocar o armazenamento local das buscas salvas pelo banco

- **Rastreio:** PM-14 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 14: aceite "filtro salvo reaplica exatamente o mesmo resultado")
- **Onda / ordem:** Onda 5 · depois de E127 · paralelizável com E116, E117
- **Objetivo de negócio:** salvar, aplicar e excluir buscas funciona igual em qualquer aparelho.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** `src/hooks/useSavedFilters.ts` usa `localStorage` hoje.
- **Escopo — fazer:**
  1. Fazer o hook ler e gravar em `buscas_salvas`.
  2. Na primeira carga, enviar ao banco as buscas que estiverem no navegador e limpar a chave local.
  3. Incluir os filtros novos (texto, expressão booleana, nível por skill) no que é salvo.
- **Escopo — NÃO fazer:** não criar alertas por e-mail (PM-15, decisão D26).
- **Arquivos/objetos esperados:** `src/hooks/useSavedFilters.ts` e a tela de talentos.
- **Checklist de conclusão:**
  - [ ] Teste: salvar, aplicar e excluir; migração do `localStorage` roda uma única vez
  - [ ] Qualidade local
  - [ ] Fecho de front: salvar uma busca em um navegador e aplicá-la em outro → mesma contagem de resultados
  - [ ] Inventário atualizado: PM-14 → resolvido (E128)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, capturas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E129 — Verificar o que a consulta atual do funil entrega

- **Rastreio:** PM-45 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 45: Funil real por etapa), G-02 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 2: analytics com dados reais)
- **Onda / ordem:** Onda 5 · depois de E003 e E051 · paralelizável com E109, E118
- **Objetivo de negócio:** saber se o funil mostrado bate com o pipeline real e o que falta do pedido original.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a fonte pede conversão e tempo médio por etapa, por vaga e por departamento, com atualização agendada. Reconferência: existe a função `hr_funnel_sla` (migration `20260726192651`) e o hook `useFunnelSla`.
- **Escopo — fazer:**
  1. Ler a definição de `hr_funnel_sla` e listar o que ela devolve: conversão? tempo médio? por vaga? por departamento?
  2. Conferir uma vaga de teste: números da função × contagem manual das candidaturas por etapa.
  3. Medir o tempo de execução com o volume atual.
- **Escopo — NÃO fazer:** não alterar a função.
- **Arquivos/objetos esperados:** função `hr_funnel_sla`, `src/hooks/useFunnelSla.ts` (leitura).
- **Checklist de conclusão:**
  - [ ] Tabela pedido da fonte × entregue (sim/não) para as 4 dimensões
  - [ ] Conferência manual de 1 vaga registrada (bate / não bate)
  - [ ] Tempo de execução registrado
  - [ ] Resultado registrado no plano + decisão de fluxo: tudo entregue e bate → fechar PM-45 e pular E130/E131; senão → E130
- **Evidência a anexar no fechamento:** saída das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E130 — Preparar a visão agregada do funil com atualização agendada

- **Rastreio:** PM-45 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 45)
- **Onda / ordem:** Onda 5 · depois de E055, E127 e E129 · paralelizável com E128
- **Objetivo de negócio:** o gestor vê em qual etapa as vagas emperram, por vaga e por departamento.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** lacunas vêm de E129; o agendador versionado vem de E055.
- **Escopo — fazer:**
  1. Migration: view materializada com conversão e tempo médio por etapa, por vaga e por departamento, e função de leitura que respeita o papel de quem consulta.
  2. Agendamento da atualização no mesmo padrão de E054.
  3. Rollback: remover agendamento, função e view.
- **Escopo — NÃO fazer:** não aplicar; não expor a view direto ao cliente sem a função de leitura.
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E131
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E131 — Aplicar a visão do funil e ligá-la à aba Funil

- **Rastreio:** PM-45 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 45), G-02 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 2)
- **Onda / ordem:** Onda 5 · depois de E130 · paralelizável com E128
- **Objetivo de negócio:** funil confiável na tela de analytics.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** aceite: "funil reflete o pipeline real; identifica gargalo".
- **Escopo — fazer:**
  1. Mergear a PR de E130, aguardar o deploy e aplicar a migration.
  2. Ligar a aba Funil à função nova, destacando a etapa de menor conversão.
- **Escopo — NÃO fazer:** não remover `hr_funnel_sla` nesta etapa.
- **Arquivos/objetos esperados:** view e função novas, `src/hooks/useFunnelSla.ts`, aba Funil.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado (resultado de E129)
  - [ ] PR mergeada na `main`, deploy confirmado e migration aplicada
  - [ ] Atualização agendada com 1 execução `succeeded` registrada
  - [ ] Em produção: números da aba para 1 vaga de teste = contagem manual
  - [ ] Inventário atualizado: PM-45 → resolvido (E131)
- **Evidência a anexar no fechamento:** conferência manual, id do deploy.
- **Rollback:** aplicar o SQL de rollback da PR de E130 e reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E132 — Preparar a função atômica de ações em lote

- **Rastreio:** PM-34 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 34: Seleção múltipla e ações em lote), G-08 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 8)
- **Onda / ordem:** Onda 5 · depois de E078 e E131 · paralelizável com E128
- **Objetivo de negócio:** mover 50 candidatos de uma vez sem risco de ficar pela metade.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** a fonte pede mover etapa, reprovar com motivo e adicionar tag em lote, "com RPC atômica e undo". Reconferência: `src/hooks/useBulkActions.ts` faz uma atualização por candidato, em laço, sem transação e sem desfazer.
- **Escopo — fazer:**
  1. Migration: função que recebe a lista de candidaturas e a ação, valida o acesso de quem chama a cada linha, executa tudo em uma transação e devolve um identificador do lote com o estado anterior de cada linha.
  2. Função de desfazer por identificador de lote, válida por tempo limitado.
  3. Rollback: `drop` das duas funções e da tabela de lotes.
- **Escopo — NÃO fazer:** não aplicar; não contornar as regras de acesso (a função respeita o papel de quem chama).
- **Arquivos/objetos esperados:** `supabase/migrations/<novo>.sql`, `types.ts`.
- **Checklist de conclusão:**
  - [ ] PR aberta, sem merge, com teste SQL: 1 linha inválida no lote → nenhuma linha alterada
  - [ ] Plano de rollback descrito
  - [ ] Aprovação humana registrada (quem/quando) para seguir a E133
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR sem merge.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E133 — Aplicar a função de ações em lote

- **Rastreio:** PM-34 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 34)
- **Onda / ordem:** Onda 5 · depois de E132 · paralelizável com E128
- **Objetivo de negócio:** o banco passa a garantir "tudo ou nada" nas ações em lote.
- **Tipo:** banco · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo (da fonte):** ver E132.
- **Escopo — fazer:**
  1. Mergear a PR de E132 e aplicar a migration.
  2. Testar com candidaturas de teste: lote válido, lote com 1 linha sem acesso, desfazer.
- **Escopo — NÃO fazer:** não testar com candidaturas reais.
- **Arquivos/objetos esperados:** funções de lote e de desfazer.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) antes da aplicação
  - [ ] Estado anterior registrado
  - [ ] PR mergeada na `main` e migration aplicada
  - [ ] 3 testes registrados: lote válido altera todas; lote com linha sem acesso altera 0; desfazer restaura o estado anterior
- **Evidência a anexar no fechamento:** saída dos testes, registro da aprovação.
- **Rollback:** aplicar o SQL de rollback da PR de E132.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E134 — Usar a função atômica e o desfazer nas ações em lote da tela

- **Rastreio:** PM-34 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 34: aceite "50 candidatos movidos em uma operação; falha parcial não corrompe"), G-08 (`docs/BENCHMARK_GEEKHUNTER.md` Etapa 20, gap 8)
- **Onda / ordem:** Onda 5 · depois de E133 · paralelizável com E128
- **Objetivo de negócio:** ações em lote rápidas, seguras e reversíveis para o recrutador.
- **Tipo:** front · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** ver E132. Hooks existentes: `useBulkActions`, `useBulkSelection`.
- **Escopo — fazer:**
  1. Trocar o laço de `useBulkActions` pela chamada única à função de lote.
  2. Mostrar aviso com "Desfazer" após a ação, chamando a função de desfazer.
- **Escopo — NÃO fazer:** não incluir envio de e-mail em lote aqui (envio não é reversível; fica como achado para o dono).
- **Arquivos/objetos esperados:** `src/hooks/useBulkActions.ts`, barra de ações em lote do Kanban/lista.
- **Checklist de conclusão:**
  - [ ] `rg -n "for \(|forEach|Promise.all" src/hooks/useBulkActions.ts` não mostra mais atualização por candidato
  - [ ] Teste: erro da função mostra mensagem e nenhuma linha muda na tela
  - [ ] Qualidade local
  - [ ] Fecho de front: mover 50 candidaturas de teste em uma operação e desfazer → estado original
  - [ ] Inventário atualizado: PM-34 → resolvido (E134); G-08 → parcial (gestor em E152)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, captura.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E135 — Medir o desempenho da busca de talentos

- **Rastreio:** PM-12, PM-13 (`docs/PLANO_MELHORIAS_50_ETAPAS.md` etapa 13: aceite "busca textual <200ms em 50k registros")
- **Onda / ordem:** Onda 5 · depois de E125 · paralelizável com E128, E134
- **Objetivo de negócio:** garantir que a busca continua rápida quando a base crescer.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** a meta da fonte é para 50 mil registros; o volume real do banco é desconhecido (não lido).
- **Escopo — fazer:**
  1. Registrar `count(*)` de `candidatos`.
  2. `explain (analyze, buffers)` de 3 consultas: texto simples, expressão booleana, skills com nível.
- **Escopo — NÃO fazer:** não gerar dados fictícios em produção; não criar índice aqui.
- **Arquivos/objetos esperados:** função `search_candidatos` (leitura).
- **Checklist de conclusão:**
  - [ ] Volume e 3 tempos de execução registrados
  - [ ] Resultado registrado no plano + decisão de fluxo: todos < 200 ms → ok; senão → abrir achado com o plano da consulta para o dono decidir
- **Evidência a anexar no fechamento:** planos das 3 consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E136 — Verificar a Onda 5

- **Rastreio:** PM-04, PM-06, PM-07, PM-12, PM-13, PM-14, PM-34, PM-45 (amostra dos itens entregues na onda)
- **Onda / ordem:** Onda 5 · última etapa · depois de E112, E114, E116, E117, E125, E128, E131, E134, E135 · não paralelizável
- **Objetivo de negócio:** confirmar, de ponta a ponta, que o recrutador cadastra, encontra e move talentos com as funcionalidades novas.
- **Tipo:** verificação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo (da fonte):** etapas bloqueadas por D02 ficam registradas como bloqueadas; as de front que dependem delas também.
- **Escopo — fazer:**
  1. Roteiro em produção com dados de teste: subir currículo → perfil preenchido → achar por skill com nível → achar por expressão booleana → salvar a busca → mover em lote → desfazer → conferir o funil.
  2. Atualizar o CSV com o status das etapas E109–E135.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha reabre a etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`.
- **Checklist de conclusão:**
  - [ ] 8 passos do roteiro registrados com "ok" ou "reabrir Exxx"
  - [ ] CSV atualizado: etapas E109–E135 com status final
  - [ ] Resultado registrado no plano + decisão de fluxo: liberar a Onda 6
- **Evidência a anexar no fechamento:** registro do roteiro, diff do CSV.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
