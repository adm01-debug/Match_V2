# Matriz de rastreabilidade — Match V2

> Cada item do inventário → etapas que o tratam, decisão do dono que o destrava, ou motivo de exclusão. Complementa `PLANO_200_ETAPAS.md` (mesma pasta). Conferido por script contra `plano_200_etapas.csv` em 31/12/2026.

**Totais:** 214 itens · 143 com etapa de execução ou verificação · 39 só com decisão do dono (sem etapa de execução) · 32 excluídos por já estarem resolvidos no código de 31/12/2026.

**Como ler a coluna Destino:** `E0NN` = etapa em `etapas/*.md` · `Dnn` = decisão pendente no plano · "Excluído" = fora do plano, com o motivo. As etapas de verificação de onda (E036, E062, E088, E108, E136, E162, E183, E190) aparecem quando citam o item como amostra.

## 1. Plano de melhorias de 26/07/2026 — `docs/PLANO_MELHORIAS_50_ETAPAS.md` (PM)

| ID | Item | Destino |
|---|---|---|
| PM-01 | Enums de perfil técnico | Excluído: criados na migration `20260726181749` |
| PM-02 | Colunas técnicas em `candidatos` | Excluído: criadas na migration `20260726181749` |
| PM-03 | Tabela `skills` | Excluído: criada na migration `20260726181749` |
| PM-04 | Seed de +400 skills | E109, E110, E111, E136 |
| PM-05 | `candidato_skills` no perfil | E112 |
| PM-06 | Backfill do texto livre | E113, E114, E136 |
| PM-07 | Enriquecimento no parse de currículo | E115, E116, E136 |
| PM-08 | Formulário de perfil (RH e portal) | E117 |
| PM-09 | Filtros avançados na UI | Excluído: `TalentAdvancedFilters.tsx` em uso na tela de talentos |
| PM-10 | Filtros no servidor | Excluído: função `search_candidatos` (migration `20260726183459`) |
| PM-11 | Filtro por skills com nível mínimo | E124, E125 |
| PM-12 | Busca booleana | E121, E122, E123, E135, E136 |
| PM-13 | Busca textual (GIN) | E118, E119, E120, E135, E136 |
| PM-14 | Filtros salvos | E097, E126, E127, E128, E136 |
| PM-15 | Alertas de novos perfis | D26 |
| PM-16 | Score de engajamento | E163, E164, E183 |
| PM-17 | Ocultação de inativos | E163, E165, E183 |
| PM-18 | Selo "aberto a oportunidades" | E117, E160 |
| PM-19 | Reengajamento em massa | E168, E183 |
| PM-20 | Oxigenação diária | E166, E167, E183 |
| PM-21 | Deduplicação de perfis | E169, E170, E183 |
| PM-22 | Recomendação proativa por vaga | E171, E172, E173, E183 |
| PM-23 | Perfis em destaque | D30 |
| PM-24 | Explicabilidade do score | E141, E142, E162 |
| PM-25 | Feedback loop da IA | D30 |
| PM-26 | Cache e teto de gasto de IA | E158, E159, E162 |
| PM-27 | Guardrails de viés | E143, E144, E145, E162 |
| PM-28 | Google for Jobs (JSON-LD) | E137, E162 |
| PM-29 | Sitemap dinâmico | E139, E140, E162 |
| PM-30 | Feed XML de vagas | D04 |
| PM-31 | Conector LinkedIn real | D04 (reconferido em E197) |
| PM-32 | Multiposting em 1 clique | E029 (remoção do componente órfão); construção real em D04 |
| PM-33 | SEO das páginas de vaga | E138 |
| PM-34 | Ações em lote atômicas | E132, E133, E134, E136 |
| PM-35 | Portal do gestor com dados reais | E023, E036, E151, E152 |
| PM-36 | Aprovação de vaga | E177, E178, E183 |
| PM-37 | Comentários com menções | D32 |
| PM-38 | Permissões por vaga | E179, E180, E183 |
| PM-39 | Duplicar vaga | E098 |
| PM-40 | Convites rastreáveis | E174, E175, E176, E183 |
| PM-41 | Automações por etapa | E146, E147, E148, E162 |
| PM-42 | Google Calendar / Outlook reais | D05 (reconferido em E197) |
| PM-43 | Lembretes multicanal | E149, E150, E162 |
| PM-44 | Analytics com dados reais | E024, E025, E026, E036 |
| PM-45 | Funil real por etapa | E129, E130, E131, E136 |
| PM-46 | Benchmark salarial | D24 |
| PM-47 | Exportação e relatórios agendados | E024 (botão Exportar); relatório agendado em D26 |
| PM-48 | Multi-moeda e multi-localização | D14 |
| PM-49 | API pública e webhooks | D23 (reconferido em E197) |
| PM-50 | Modo cego / D&I | E181, E182, E183 |

## 2. Benchmark de 26/07/2026 — `docs/BENCHMARK_GEEKHUNTER.md`, Etapa 20 "Falta" (G)

| ID | Item | Destino |
|---|---|---|
| G-01 | Campos técnicos e stack do candidato | E110, E111 |
| G-02 | Analytics com dados reais | E025, E026, E129, E131 |
| G-03 | Multiposting real + Google for Jobs | E137; multiposting em D04 |
| G-04 | Filtros avançados + busca booleana | E120, E123 |
| G-05 | Métricas de convite e resposta | E174, E176 |
| G-06 | Oxigenação do banco de talentos | E163, E164 |
| G-07 | Recomendação proativa de perfis | E142, E171, E173 |
| G-08 | Ações em lote e portal do gestor real | E023, E132, E134, E152 |
| G-09 | Calendário / Slack / Teams reais | E149 (lembretes por canal real); conexões em D05 |
| G-10 | Benchmark salarial | D24 |
| G-11 | Multi-moeda / multi-localização | D14 |
| G-12 | API pública + webhooks | D23 |

## 3. Melhorias pendentes — `docs/MELHORIAS_PENDENTES.md` §3 (MP)

| ID | Item | Destino |
|---|---|---|
| MP-C1 | Web Vitals | Excluído: `src/lib/webVitals.ts` grava na tabela `web_vitals` |
| MP-C2 | Limite de requisições nas funções públicas | E009, E010 |
| MP-C3 | Roadmap desatualizado | E031, E191 |
| MP-C4 | `console.*` em produção | E090, E108 |
| MP-C5 | `any` explícito | E089, E108 |
| MP-C6 | Gate de DSN do Sentry | Excluído: existe `.github/workflows/sentry-dsn-gate.yml` (execução depende de E039) |
| MP-A1 | Páginas com mais de 400 linhas | Excluído: nenhuma página acima de 400 linhas em 31/12/2026 |
| MP-A2 | Cores fixas | E091, E108 |
| MP-A3 | Circuit breaker e retry | Excluído: `supabase/functions/_shared/resilience.ts` |
| MP-A4 | Cache de IA | Excluído: `supabase/functions/_shared/aiCache.ts` |
| MP-A5 | Assinatura HMAC no `webhook-handler` | Excluído: verificação presente na função |
| MP-A6 | Report Builder dinâmico | D29 |
| MP-A7 | Fila de reenvio | E053, E058 |
| MP-A8 | Auditoria mensal de permissões | D28 |
| MP-A9 | PenTest externo | D11 (reconferido em E197) |
| MP-A10 | E2E dos job boards | D04 |
| MP-A11 | Auto-refresh de sessão e logout | Excluído: tratado em `AuthContext.tsx` (evento `TOKEN_REFRESHED`) |
| MP-M1 | ErrorBoundary por rota | E099, E108 |
| MP-M2 | Storybook | E189, E190 |
| MP-M3 | `noImplicitAny` no build | Excluído: `tsconfig.build.json` herda `strict: true` sem override |
| MP-M4 | Gate real de tamanho do bundle | Excluído: `bundle-size.yml` encerra com erro no excesso (execução depende de E039) |
| MP-M5 | A11y bloqueante no CI | E046 |
| MP-M6 | Mutation testing | D18 |
| MP-M7 | Estados vazios padronizados | E100, E101 |
| MP-M8 | Skeleton por página | E102, E103 |
| MP-M9 | Contraste no modo escuro | E104, E105 |
| MP-M10 | Documentação com o estado real | E031, E033, E191, E200 |
| MP-M11 | i18n | D14 |
| MP-M12 | Cabeçalho CSP | E185, E186, E190 |
| MP-M13 | Backup automatizado e teste de restauração | E187, E188, E190 |
| MP-M14 | Auto-merge do Dependabot só para patch | E044 |
| MP-L1 | `immersiveScenariosData.ts` grande | Excluído: arquivo já dividido |
| MP-L2 | `behavioralPillars.ts` grande | Excluído: arquivo já dividido |
| MP-L3 | `types/behavioral.ts` grande | Excluído: arquivo já dividido |
| MP-L4 | `App.tsx` grande | Excluído: `App.tsx` com 80 linhas |
| MP-L5 | TODOs em telas de autenticação | Excluído: 0 `TODO/FIXME` em `src/components/auth` |
| MP-L6 | `theme-color` dinâmico | E093 |
| MP-L7 | Prompt de instalação do PWA com A/B | D19 |
| MP-L8 | Animação nas transições de rota | Excluído: `AnimatedRoutes` em uso no `App.tsx` |
| MP-L9 | Página `/status` | Excluído: rota `/status` existe (`StatusPage.tsx`) |

## 4. Roadmap — `docs/ROADMAP.md` (RD)

| ID | Item | Destino |
|---|---|---|
| RD-W1.1 | Migrar `console.*` para o logger | E090 |
| RD-W1.2 | Web Vitals | Excluído: mesmo fato de MP-C1 |
| RD-W1.3 | HMAC no `webhook-handler` | Excluído: mesmo fato de MP-A5 |
| RD-W1.4 | Auto-logout em falha de renovação | Excluído: mesmo fato de MP-A11 |
| RD-W1.5 | Gate de `SENTRY_DSN` | Excluído: mesmo fato de MP-C6 |
| RD-W1.6 | Tornar a11y e bundle bloqueantes | E046 |
| RD-W2.1 | Limite de requisições no servidor | E009, E010 |
| RD-W2.2 | Zerar `any` em produção | E089 |
| RD-W2.3 | Refatorar páginas acima de 400 linhas | Excluído: mesmo fato de MP-A1 |
| RD-W2.4 | Migrar arquivos com cor fixa | E091 |
| RD-W2.5 | Circuit breaker e retry | Excluído: mesmo fato de MP-A3 |
| RD-W2.6 | Cache de IA | Excluído: mesmo fato de MP-A4 |
| RD-W2.7 | Fila de reenvio | E053, E058 |
| RD-W2.8 | E2E dos job boards | D04 |
| RD-W3.1 | Report Builder | D29 |
| RD-W3.2 | Auditoria mensal de permissões | D28 |
| RD-W3.3 | PenTest externo | D11 |
| RD-W3.4 | Storybook | E189 |
| RD-W3.5 | Mutation testing | D18 |
| RD-W3.6 | i18n | D14 |
| RD-W3.7 | Zerar cores fixas | E091 |
| RD-ENT-01 | "Entregue": calendários, Teams e Slack | E015, E017, E030, E031, E193 |
| RD-ENT-02 | "Entregue": job boards | E014, E030, E031, E193 |
| RD-ENT-03 | "Entregue": workflows de CI (inclui a11y) | E031, E046 |
| RD-ENT-04 | "Entregue": PDF do relatório gerado automaticamente | E031, E034, E048 |
| RD-ENT-05 | "Entregue": RLS em todas as tabelas | E063 |

## 5. Auditoria de QA de 15/07/2026 — `docs/AUDITORIA_QA_EXAUSTIVA.md` (QA)

| ID | Item | Destino |
|---|---|---|
| QA-R1 | Políticas abertas (reconfirmar antes de mexer) | E063, E064, E065, E088 |
| QA-R2 | FK direto para `auth.users` | D12 (reconferido em E197) |
| QA-R3 | Corrida de canais em tempo real | E084 |
| QA-R4 | Funções sem `search_path` | E066, E067, E068, E088 |
| QA-R5 | Imports sem versão nas funções | E081 |
| QA-R6 | Erros sem cabeçalho CORS | E082, E083 |
| QA-R7 | Erros ignorados nas notificações | E084 |
| QA-R8 | Retorno de vagas sem validação | E085 |
| QA-R9 | Funções sem verificação de sessão (reconfirmar antes de mexer) | E079, E080, E088 |
| QA-R10 | `sidebar.tsx` com 637 linhas | D13 |
| QA-R11 | `any` em testes | E092 |
| QA-R12 | TODOs em autenticação | Excluído: mesmo fato de MP-L5 |
| QA-R13 | Erro de reporter do Vitest | E106, E107, E108 |
| QA-R14 | Avisos do linter do banco | E069, E070, E071, E088, E198 |
| QA-R15 | Componentes no limiar de tamanho | D13 |

## 6. Auditoria de código de 13/07/2026 — `docs/AUDITORIA_CODIGO_360.md` (A360)

| ID | Item | Destino |
|---|---|---|
| A360-01 | Refactors recomendados sem lacuna funcional | D13 |
| A360-02 | Testes de contrato das funções | D18 |
| A360-03 | Métricas do circuit breaker no painel | E161 |
| A360-04 | Stories dos componentes de gamificação | E189 |
| A360-W | Avisos residuais do banco dados como aceitos | E069, E070 |
| A360-CRON | Agendamentos afirmados e ausentes das migrations | E053, E054, E055, E062 |

## 7. Relatório de 14/05/2026 — `audit_report.md` (AR)

| ID | Item | Destino |
|---|---|---|
| AR-01 | PenTest externo | D11 |
| AR-02 | Filas de reenvio (matriz de riscos) | E058 |
| AR-03 | Cache de resultados de IA | Excluído: mesmo fato de MP-A4 |
| AR-04 | Auditoria mensal de permissões | D28 |
| AR-05 | Relatórios customizáveis (BI) | D29 |
| AR-06 | Offline-first | D19 |
| AR-07 | Entrevista com transcrição | D19 |
| AR-08 | Integrações de job board dadas como entregues | D04 |
| AR-2.1-LI | Importação do LinkedIn | E027, E028 |
| AR-2.2-MC | Publicador multicanal | E029 |
| AR-LGPD | Direito ao esquecimento e consentimento | E153, E154, E155, E162 |
| AR-ENC | Criptografia em repouso | Excluído: característica do provedor do banco, sem ação no repositório (não verificado no banco) |

## 8. Auditoria de funcionalidades de 15/03/2026 — `docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` (AE)

A fonte marca 177 linhas como ✅. 24 delas foram reabertas e agrupadas nos 13 itens abaixo. As outras 153 não entram no plano: os arquivos citados existem no HEAD (única exceção: o caminho `src/components/behavioral/tools/` não existe, sem lacuna funcional associada).

| ID | Item | Destino |
|---|---|---|
| AE-12-LI | LinkedIn | E014, E036 |
| AE-12-IN | Indeed | E014 |
| AE-12-CA | Catho | E014 |
| AE-12-IJ | Infojobs | E014 |
| AE-12-VG | Vagas.com | E014 |
| AE-12-GC | Google Calendar | E016, E017 |
| AE-12-OC | Outlook Calendar | E015 |
| AE-12-SL | Slack | E015 |
| AE-12-TE | Teams | E015 |
| AE-13-SSO | SSO | E018, E030, E036 |
| AE-13-SLA | Painel de SLA | E022, E036 |
| AE-13-WL | White-label | E020, E021 |
| AE-13-GDPR | Consentimento, retenção e serviço LGPD | E019, E036, E153, E155, E156, E157 |

## 9. Guias dos agentes de 08/11/2026 — `AGENTS.md` e `docs/agentes/*.md` (OBS-AG)

| ID | Item | Destino |
|---|---|---|
| OBS-AG-01 | Guias dizem "privado"; o repositório é público | E008 (D01) |
| OBS-AG-02 | Regra de segredos fora do código (reconfirmar antes de mexer) | E006, E007 |
| OBS-AG-03 | CI vermelha herdada | E004, E037, E038, E039, E062, E192, E198 |
| OBS-AG-04 | Sem job de gate | E040 |
| OBS-AG-05 | Workflows duplicados | E041, E042 |
| OBS-AG-06 | Três trilhas de release | E043 |
| OBS-AG-07 | PRs do Dependabot acumuladas | E044, E045 |
| OBS-AG-08 | Funções sem deploy automatizado | E002, E059, E060, E062 |
| OBS-AG-09 | Sem guard de drift de migrations | E049, E050, E051, E052, E062 |
| OBS-AG-10 | Banco oficial não verificado | E003, E192 |
| OBS-AG-11 | Token de leitura do banco no GitHub | D17 (reconferido em E197) |
| OBS-AG-12 | Duas implementações de limite de requisições | E013 |
| OBS-AG-13 | Exceção da tela de segurança | E011, E012 |
| OBS-AG-14 | Regra do knockout em dois lugares | Excluído: regra de trabalho para quem altera o knockout, sem lacuna a executar |
| OBS-AG-15 | Política de origem das funções (reconfirmar antes de mexer) | E086, E087 |
| OBS-AG-16 | Trilha de deploy não verificada | E002, E005, E192 |
| OBS-AG-17 | `preview.yml` não publica preview | E047 |
| OBS-AG-18 | Infraestrutura declarada e não usada | E184, E190 |
| OBS-AG-19 | Resíduos na raiz | E034, E035, E048 |
| OBS-AG-20 | Arquivos-resíduo e comandos | E035 |
| OBS-AG-21 | Contagens e contradições nos guias | E001, E032, E192 |
| OBS-AG-22 | Documentos antigos contradizem o estado real | E001, E033, E196, E198, E199, E200 |
| OBS-AG-23 | `types.ts` sem checagem de atualização | E052 |
| OBS-AG-24 | Job boards: "não afirme que alguma está ativa" | E030 |
| OBS-AG-25 | Segredo do worker da fila (reconfirmar antes de mexer) | E056, E057 |
| OBS-AG-26 | Branch `contexto` desatualizada | E061, E195 |
| OBS-AG-27 | Workflows de contexto não rodam | E004, E061, E195 |

## 10. Inventário de funções de 08/11/2026 — `inventario/estado/edges.json` (INV-E)

| ID | Item | Destino |
|---|---|---|
| INV-E-01 | `ai-assistant` sem chamador | E094, E095, E096, E108 |
| INV-E-02 | `behavioral-analysis` sem chamador | E094, E095, E096 |
| INV-E-03 | `cultural-fit` sem chamador | E094, E095, E096 |
| INV-E-04 | `evolution-health` sem chamador | E094, E095, E096 |
| INV-E-05 | Inventário desatualizado (lista função removida) | E059, E061, E195 |

## 11. Contexto gerado em 13/11/2026 — branch `contexto`, `docs/contexto/regras/11-GLOSSARIO-E-LACUNAS.md` (CTX)

| ID | Item | Destino |
|---|---|---|
| CTX-01 | Exclusões da gamificação sem política | E072, E073, E074, E088 |
| CTX-02 | Funções sem `search_path` (4 nomeadas) | E066, E067, E068 |
| CTX-03 | Colunas de `vagas` usadas e ausentes | E075, E076 |
| CTX-04 | Coluna de `notificacoes_candidato` usada e ausente | E075, E076 |
| CTX-05 | Valores de status fora das listas | E077, E078 |
| CTX-06 | Colunas de status sem lista de valores | E194 (D27) |
| CTX-07 | Nenhuma regra de negócio escrita à mão | E194 (D27) |
| CTX-08 | Tabelas sem comentário | D27 |

## Apêndice — itens só com decisão (39)

PM-15, PM-23, PM-25, PM-30, PM-31, PM-37, PM-42, PM-46, PM-48, PM-49 · G-10, G-11, G-12 · MP-A6, MP-A8, MP-A9, MP-A10, MP-M6, MP-M11, MP-L7 · RD-W2.8, RD-W3.1, RD-W3.2, RD-W3.3, RD-W3.5, RD-W3.6 · QA-R2, QA-R10, QA-R15 · A360-01, A360-02 · AR-01, AR-04, AR-05, AR-06, AR-07, AR-08 · OBS-AG-11 · CTX-08.

Seis deles (PM-31, PM-42, PM-49, MP-A9, QA-R2, OBS-AG-11) são reconferidos em E197, que não os executa.
