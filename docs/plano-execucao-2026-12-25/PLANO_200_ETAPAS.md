# Plano de 200 etapas — Match V2

## 1. Cabeçalho

| Campo | Valor |
|---|---|
| Sistema | Match V2 (People Lovers / Match ATS) |
| Repositório | `adm01-debug/Match_V2`, branch base `main` (repositório público) |
| Data do plano | 31/12/2026 (pedido de 25/12/2026, que dá nome à pasta) |
| HEAD atual | `465c9d5`, de 12/12/2026 |
| HEAD auditado | As fontes não citam um HEAD único. A mais recente (contexto) foi gerada no commit `50668ae`, de 13/11/2026 |
| Itens no inventário | 214 · 182 em aberto (143 com etapa, 39 só com decisão do dono) · 32 excluídos por já estarem resolvidos |
| Etapas | 200 (E001–E200) · 8 ondas + preparação + fechamento |
| Decisões pendentes | 33 (D01–D33) |
| Etapas de risco R3 | 79 (todas com aprovação humana no checklist) |
| Etapas que nascem bloqueadas por decisão | 83 |
| Executores | Não informados no pedido; o plano serve a qualquer agente ou pessoa |

**Não existe neste repositório uma auditoria "planejado × não executado".** A fonte do escopo é composta pelos 11 conjuntos abaixo, os mais completos e recentes sobre o que foi planejado e não executado. Como todos são anteriores ao HEAD atual, cada item foi reconferido no código de 31/12/2026 antes de virar etapa; o que já estava resolvido foi excluído.

| Fonte (lida por inteiro) | Data | Tamanho | Prefixo |
|---|---|---|---|
| `docs/PLANO_MELHORIAS_50_ETAPAS.md` | 26/07/2026 | 13,7 KB | PM |
| `docs/BENCHMARK_GEEKHUNTER.md` | 26/07/2026 | 10,7 KB | G |
| `docs/MELHORIAS_PENDENTES.md` | 11/07/2026 | 10,1 KB | MP |
| `docs/ROADMAP.md` | 11/07/2026 | 4,8 KB | RD |
| `docs/AUDITORIA_QA_EXAUSTIVA.md` | 15/07/2026 | 4,0 KB | QA |
| `docs/AUDITORIA_CODIGO_360.md` | 13/07/2026 | 5,9 KB | A360 |
| `audit_report.md` (3 cópias idênticas) | 14/05/2026 | 5,2 KB | AR |
| `docs/AUDITORIA_EXAUSTIVA_FUNCIONALIDADES.md` | 15/03/2026 | 15,8 KB | AE |
| `AGENTS.md` + `docs/agentes/*.md` (7 arquivos) | 08/11/2026 | 9,2 + 31,5 KB | OBS-AG |
| `inventario/estado/edges.json` e `rotas.json` | 08/11/2026 | 5,8 + 103 KB | INV-E |
| branch `contexto`: `docs/contexto/00-INDEX.md` e `regras/11-GLOSSARIO-E-LACUNAS.md` | 13/11/2026 | 51,6 KB | CTX |

**Não lidos (não usados como fonte de itens):** `docs/LEVANTAMENTO_FUNCIONALIDADES_COMPLETO.md` (44 KB), `docs/COMPLETE_INVENTORY.md` (26 KB), `docs/SYSTEM_FEATURES.md` (28 KB), `CHANGELOG.md` (131 KB) e, na branch `contexto`, `regras/07-REGRAS-DE-NEGOCIO.md` e `regras/10-ACESSO-E-SEGURANCA.md`. São inventários do que existe e histórico, não listas de pendência; se trouxerem pendência nova, ela entra em "Achados fora de escopo".

**Limites desta montagem (não verificado e por quê):**

- **Banco de dados:** nenhuma consulta foi feita (não havia acesso ao banco do Match nesta sessão). Todo item de banco começa por uma etapa de verificação somente leitura.
- **Produção:** qual commit está no ar e qual trilha de deploy o serve não foram verificados (E005).
- **CI:** nos últimos commits da `main` (30/11 a 12/12/2026) não há execução de workflow de CI ou deploy registrada; o motivo não foi verificado (E004, E037).
- **Funções publicadas:** quais versões estão no ar não foi verificado (E059).
- **Testes:** não foram executados (sem instalação de dependências).
- Os números de código citados nas etapas vêm de buscas no HEAD `465c9d5`.

**Onde estão as etapas:** pelo tamanho (cerca de 330 KB), as 200 etapas ficam em `etapas/*.md`, no formato completo; a seção 6 traz o índice. O rastreador é `plano_200_etapas.csv` e a matriz é `matriz_rastreabilidade.md`.

## 2. Resumo para o dono

1. **Onda 1** tira da tela o que promete e não entrega: integrações que fingem "conectado", SSO e LGPD que só mostram aviso, painel de SLA e progresso do gestor com números fixos, e corrige README e roadmap.
2. **Onda 2** repõe o básico de segurança operacional: testes automáticos rodando, deploy rastreável, histórico do banco batendo com o repositório e reenvio de mensagens agendado de verdade.
3. **Onda 3** revisa quem enxerga o quê no banco e corrige telas que pedem campos inexistentes.
4. **Onda 4** fecha resíduos baratos e decide o destino de 4 funções publicadas que ninguém chama.
5. **Onda 5** completa o perfil técnico e a busca de talentos (catálogo de skills, busca por texto e booleana, buscas salvas, ações em lote seguras, funil real).
6. **Onda 6** põe as vagas no Google, explica o score da IA, tira dados pessoais dos prompts, liga as automações e entrega exportação e exclusão de dados (LGPD).
7. **Onda 7** são funcionalidades novas (engajamento, duplicados, recomendações, convites, aprovação de vaga, modo cego): **só andam com o seu sim**, grupo a grupo.
8. **Onda 8** trata infraestrutura, CSP, backup e Storybook, também por decisão sua.
9. **Depende de você:** 33 decisões; 5 destravam a maior parte — D02 (banco oficial), D03 (CI), D01 (repositório público ou privado), D07 (LGPD) e D20 (banco de talentos vivo). 79 etapas mexem em banco, CI, segredos ou infraestrutura e pedem a sua aprovação registrada.
10. Nada deste plano foi executado: ele só descreve. O banco não foi lido; por isso tantas etapas começam verificando.

## 3. Decisões pendentes

Formato: pergunta · itens · opções · recomendação · etapas bloqueadas · o que acontece sem resposta.

**D01 — O repositório fica público ou passa a privado?**
Itens: OBS-AG-01, OBS-AG-02. Opções: (A) tornar privado — sem custo, reduz exposição; (B) manter público — exige que nada sensível exista no histórico. Recomendação: (A). Etapas bloqueadas: E008. Sem resposta: E006 e E007 seguem (regra de segredos); os guias continuam dizendo "privado", o que é falso.

**D02 — Qual é o banco oficial e quem aprova mudança nele?**
Itens: OBS-AG-10, OBS-AG-09 e todos os itens de banco. Opções: (A) confirmar o projeto indicado em `supabase/config.toml`; (B) indicar outro. Há sinal de dois projetos (o check do provedor na `main` aponta divergência de migrations). Recomendação: confirmar um só e nomear quem aprova. Etapas bloqueadas: E050, E051, E054, E055, E064, E065, E067, E068, E070, E071, E073, E074, E110, E111, E114, E119, E120, E122–E127, E130–E133, E150, E152 (E003 produz o fato). Sem resposta: só as verificações de leitura andam.

**D03 — Religar e enxugar o CI?**
Itens: OBS-AG-03 a 07, OBS-AG-17, MP-M5, MP-M14. Opções: (A) reparar o pipeline principal e remover duplicados (36 workflows hoje); (B) manter como está, sem verificação automática. Recomendação: (A). Etapas bloqueadas: E038–E044, E046–E048, E052, E060. Sem resposta: cada etapa usa a prova local (regra P2 da seção 4).

**D04 — Job boards (LinkedIn, Indeed, Catho, Infojobs, Vagas.com): credenciar ou retirar?**
Itens: AE-12-LI/IN/CA/IJ/VG, PM-30, PM-31, PM-32, MP-A10, RD-W2.8, AR-08, AR-2.2-MC, G-03. Opções: (A) contratar acesso de parceiro e construir os conectores — custo e prazo altos; (B) retirar da tela e da documentação e usar Google for Jobs (E137). Recomendação: (B) agora. Etapas bloqueadas: nenhuma; o caminho seguro está em E014, E028, E029, E030. Sem resposta: vale (B).

**D05 — Calendários, Slack e Teams: integrar de verdade?**
Itens: AE-12-GC/OC/SL/TE, PM-42, G-09. Opções: (A) integrar (exige apps e credenciais em cada provedor); (B) retirar o "conectado" falso e manter convite por e-mail. Recomendação: (B) agora; (A) só para o calendário que a equipe usa. Etapas bloqueadas: nenhuma; caminho seguro em E015–E017. Sem resposta: vale (B).

**D06 — SSO corporativo: oferecer?**
Itens: AE-13-SSO. Opções: (A) contratar o recurso no provedor de autenticação (custo); (B) retirar a tela. Recomendação: (B) até haver cliente que peça. Etapas bloqueadas: nenhuma; caminho seguro em E018. Sem resposta: vale (B).

**D07 — LGPD: o que entra na exportação, excluir ou anonimizar, quais consentimentos e por quanto tempo guardar?**
Itens: AR-LGPD, AE-13-GDPR. Opções: (A) anonimizar mantendo histórico de processos; (B) excluir tudo. Recomendação: (A), com o prazo definido pelo jurídico. Etapas bloqueadas: E153–E157. Sem resposta: a tela continua sem prometer (E019) e os pedidos de titulares são atendidos à mão.

**D08 — Quatro funções publicadas sem uso: remover ou ligar?**
Itens: INV-E-01 a 04. Opções: (A) remover; (B) ligar a uma tela. Recomendação: (A) para as que tiverem 0 chamadas em E094. Etapas bloqueadas: E095, E096 (E094 produz o dado). Sem resposta: ficam como estão.

**D09 — Quem pode mudar as configurações de segurança da empresa?**
Itens: OBS-AG-13. Opções: (A) só admin; (B) qualquer usuário logado, como hoje. Recomendação: (A). Etapas bloqueadas: E012 (E011 produz o fato). Sem resposta: nada muda.

**D10 — Restringir a origem das chamadas às funções?**
Itens: OBS-AG-15. Opções: (A) aceitar só os endereços do sistema, mantendo abertas as funções de webhook e de candidatura pública; (B) manter. Recomendação: (A). Etapas bloqueadas: E086, E087. Sem resposta: nada muda.

**D11 — Contratar PenTest externo?**
Itens: MP-A9, AR-01, RD-W3.3. Opções: (A) contratar após a Onda 3 (custo); (B) não contratar. Recomendação: (A), depois das ondas 1 a 3. Etapas bloqueadas: nenhuma (item só de decisão). Sem resposta: não é feito.

**D12 — Trocar as referências diretas à tabela de usuários do provedor?**
Itens: QA-R2. Opções: (A) refatorar (48 referências em 31 migrations; risco alto, sem ganho visível); (B) não fazer agora. Recomendação: (B). Etapas bloqueadas: nenhuma. Sem resposta: vale (B).

**D13 — Refatorações sem lacuna funcional (arquivos grandes)?**
Itens: QA-R10, QA-R15, A360-01. Opções: (A) fazer; (B) não fazer. Recomendação: (B). Etapas bloqueadas: nenhuma. Sem resposta: vale (B).

**D14 — Outros idiomas e moedas?**
Itens: MP-M11, RD-W3.6, PM-48, G-11. Opções: (A) preparar o sistema para inglês e outras moedas (esforço grande); (B) manter português e real. Recomendação: (B) até haver cliente fora do Brasil. Etapas bloqueadas: nenhuma. Sem resposta: vale (B).

**D15 — Infraestrutura declarada e não usada, e CSP?**
Itens: OBS-AG-18, MP-M12. Opções: (A) remover os arquivos de Docker, Kubernetes, Grafana e Nginx e aplicar o CSP no deploy real; (B) manter os arquivos como alternativa documentada. Recomendação: (A). Etapas bloqueadas: E184–E186. Sem resposta: nada muda.

**D16 — Backup: onde fica, por quanto tempo e quem acessa?**
Itens: MP-M13. Opções: (A) usar o backup do provedor do banco e registrar um teste de restauração; (B) rotina própria em destino privado. Recomendação: (A) primeiro. Em qualquer opção, **cópia do banco nunca vai para repositório público**. Etapas bloqueadas: E187, E188. Sem resposta: não há teste de restauração.

**D17 — Cadastrar no GitHub um token de leitura do banco?**
Itens: OBS-AG-11. Opções: (A) cadastrar para gerar o retrato do banco e o aviso de divergência; (B) não cadastrar enquanto o repositório for público, porque o retrato seria publicado. Recomendação: (B) até D01. Etapas bloqueadas: nenhuma (parte de E052 depende). Sem resposta: vale (B).

**D18 — Storybook/Chromatic, mutation testing e testes de contrato: usar ou remover?**
Itens: MP-M2, MP-M6, RD-W3.4, RD-W3.5, A360-02, A360-04. Opções: (A) remover o Storybook (0 histórias hoje) e não adotar as outras duas; (B) ativar com lista de componentes. Recomendação: (A). Etapas bloqueadas: E189. Sem resposta: nada muda.

**D19 — Itens de futuro: uso offline, entrevista com transcrição, teste A/B do PWA?**
Itens: AR-06, AR-07, MP-L7. Recomendação: não fazer agora. Etapas bloqueadas: nenhuma. Sem resposta: não são feitos.

**D20 — Banco de talentos "vivo": pesos do engajamento, prazo de inatividade e reengajamento?**
Itens: PM-16 a PM-20, G-06. Opções: (A) aprovar com os sinais da fonte e você define pesos e prazo; (B) não fazer. Recomendação: (A), depois da Onda 6 (a campanha depende do consentimento registrado). Etapas bloqueadas: E163–E168. Sem resposta: não são feitas.

**D21 — Aprovação de vaga e membros por vaga?**
Itens: PM-36, PM-38. Opções: (A) fluxo opcional por empresa, desligado por padrão; (B) não fazer. Recomendação: (A). Etapas bloqueadas: E177–E180. Sem resposta: não são feitas.

**D22 — IA e dados pessoais: quais campos saem dos prompts e modo cego?**
Itens: PM-27, PM-50. Opções: (A) retirar nome, idade, gênero, foto, endereço e escola dos prompts e oferecer modo cego por vaga; (B) só os prompts. Recomendação: prompts agora (prioridade máxima na fonte); modo cego depois. O relatório de diversidade exige coletar dado sensível e fica fora até você pedir. Etapas bloqueadas: E144, E145, E181, E182 (E143 produz a lista). Sem resposta: os prompts continuam como estão.

**D23 — API pública e webhooks para clientes?**
Itens: PM-49, G-12. Recomendação: não fazer agora (abre superfície pública antes de fechar a Onda 3). Etapas bloqueadas: nenhuma.

**D24 — Benchmark salarial interno?**
Itens: PM-46, G-10. Recomendação: não fazer agora (depende de volume de dados). Etapas bloqueadas: nenhuma.

**D25 — Teto de gasto de IA: valor e o que acontece ao atingir?**
Itens: PM-26. Opções: (A) bloquear com mensagem; (B) só alertar. Recomendação: alerta em 80% e bloqueio em 100% de um valor mensal definido por você. Etapas bloqueadas: E158, E159. Sem resposta: sem teto.

**D26 — Envios automáticos: alertas de busca salva e relatórios agendados?**
Itens: PM-15, PM-47. Recomendação: não fazer agora; primeiro entregar buscas salvas (E128) e exportação (E024). Etapas bloqueadas: nenhuma.

**D27 — Regras de negócio e valores válidos de status.**
Itens: CTX-06, CTX-07, CTX-08. O que se pede: responder a lista de perguntas (valores válidos de cada status, quem pode o quê). Recomendação: responder em uma sessão única. Etapas bloqueadas: E194. Sem resposta: os agentes continuam deduzindo regra a partir do código.

**D28 — Auditoria mensal automática de permissões?**
Itens: MP-A8, AR-04, RD-W3.2. Recomendação: não fazer agora; reavaliar depois da Onda 3. Etapas bloqueadas: nenhuma.

**D29 — Construtor de relatórios (BI)?**
Itens: MP-A6, AR-05, RD-W3.1. Recomendação: não fazer agora (esforço grande; o analytics real e a exportação cobrem o uso atual). Etapas bloqueadas: nenhuma.

**D30 — Recomendação de talentos por vaga, destaques e aprendizado com o feedback: com IA ou só por skills?**
Itens: PM-22, PM-23, PM-25, G-07. Opções: (A) por skills (sem custo de IA); (B) com IA (custo, sujeito ao teto de D25). Recomendação: (A) primeiro; PM-23 e PM-25 não agora. Etapas bloqueadas: E171–E173. Sem resposta: não são feitas.

**D31 — Convites com rastreio de abertura e resposta?**
Itens: PM-40, G-05. Opções: (A) aprovar, com aviso ao candidato sobre o rastreio; (B) não fazer. Recomendação: (A). Etapas bloqueadas: E174–E176.

**D32 — Comentários com menções entre a equipe?**
Itens: PM-37. Recomendação: não fazer agora. Etapas bloqueadas: nenhuma.

**D33 — Duplicados: o que conta como o mesmo candidato e quem pode unir?**
Itens: PM-21. Opções: (A) mesmo e-mail ou telefone, união confirmada por recrutador; (B) não fazer. Recomendação: (A). Etapas bloqueadas: E169, E170.

## 4. Regras globais de execução

Valem para todos os executores. Cada etapa pressupõe que estas regras foram lidas.

1. Uma etapa por vez por agente. Marque a etapa como "em andamento — <agente> — <data/hora>" antes de começar; não pegue etapa já marcada por outro.
2. Antes de começar: liste PRs abertas no repositório. Se existir PR aberta tocando os mesmos arquivos, **pare e reporte** — não trabalhe em cima dela.
3. Branch nova a partir da base atualizada, nome único: `<prefixo>/<tipo>-E<NNN>-<slug>-<AAMMDD-HHMM>` (tipo = fix | feat | chore | infra | docs). Nunca commit na branch base. Nunca escrever em branch de outro agente.
4. Diff mínimo: só o que a etapa pede. Achou outro problema? Anote em "Achados fora de escopo" do plano. Não corrija.
5. Commits curtos com prefixo do tipo. PR com: etapa (`E<NNN>`), IDs da auditoria, o que mudou, o que foi verificado de verdade.
6. Risco R3 (DDL, deleção, RLS, segredo, CI, infra, custo, arquitetura): abrir PR e **não mergear** sem aprovação humana registrada.
7. Nunca afirmar que testou/validou algo que não rodou. Se não conseguiu verificar, marque o item como `não verificado — motivo`.
8. Ao concluir: marque os checkboxes, anexe evidências, atualize o inventário e o status da etapa (`✅ concluída` / `⛔ bloqueada — motivo` / `↩️ revertida`).
9. Respeite as RESTRIÇÕES DO DONO declaradas nos parâmetros; elas prevalecem sobre este plano.

**Restrições do dono (prevalecem):**

- Nunca commitar na `main`. Toda mudança nasce em branch própria, criada pelo próprio executor naquela sessão, com data e hora no nome; uma tarefa = uma branch = uma PR.
- Ficam com PR aberta, esperando o sim do dono: mudança de banco em produção, CI e workflows, segredos, Dockerfile e infraestrutura, deleção de dado, mudança de arquitetura ou de custo, e conflito com PR de outro agente.
- Merge na `main` publica o front em produção. Funções e migrations **não** sobem com o merge: são publicadas à parte, e a etapa só fecha com a confirmação.
- "Pronto" = PR mergeada + deploy confirmado + comportamento verificado com log, consulta ou requisição real.
- Segredo nunca entra em código, commit, PR ou relato — só em variável de ambiente ou cofre do serviço.
- Os tipos de commit aceitos pelo repositório estão em `commitlint.config.cjs` (não existe `infra`; para workflow e infraestrutura use `ci`, `build` ou `chore`), com assunto em minúsculas até 72 caracteres.

**Regras próprias deste plano:**

- **P1 — Banco.** Nenhuma etapa de banco começa sem E003 (banco oficial confirmado) e E051 (histórico reconciliado) concluídas. Ordem obrigatória: arquivo → PR → merge → deploy do código → aplicação. Toda migration nova atualiza `src/integrations/supabase/types.ts` na mesma PR.
- **P2 — Prova de qualidade enquanto o CI não roda.** Até E039 fechar, "CI verde" significa a saída local de `npm run lint`, `npm run type-check` e `npx vitest run <caminho tocado>` anexada à PR. Só erro novo conta.
- **P3 — Repositório público.** Não escreva em arquivo, PR ou comentário: valor de segredo, endereço que sirva de credencial (inclusive de conector), dado pessoal, nem detalhe de falha de segurança aberta além do que a fonte já publica. Cite o ID do item e "reconfirmar antes de mexer"; o detalhe vai ao dono por canal privado.
- **P4 — Testes só com dados fictícios.** Nenhuma etapa envia mensagem, convite ou campanha a pessoa real, nem une ou exclui cadastro real.
- **P5 — Etapa de verificação que dá "nada a fazer".** Registre o resultado, marque as etapas seguintes do item como concluídas por "sem lacuna" e atualize o inventário.
- **P6 — Etapa com decisão pendente** fica `bloqueada` no CSV até a resposta do dono ser registrada na própria etapa (quem e quando).

## 5. Mapa de ondas

| Onda | Objetivo | Etapas | R3 | Começa depois de | Paralelismo |
|---|---|---|---|---|---|
| Preparação | Confirmar HEAD, acessos, banco oficial, CI e trilha de deploy | E001–E005 | 0 | — | E001 ∥ E002; E003–E005 após E002 |
| 1 | Parar de expor promessa falsa e dado simulado | E006–E036 | 2 | E001, E002 | Quase toda paralela (arquivos distintos); E036 ao fim |
| 2 | CI, deploy e banco confiáveis | E037–E062 | 18 | E003, E004 | 3 trilhas paralelas: CI (E037–E048), migrations e agendamentos (E049–E058), funções (E059–E061) |
| 3 | Regras de acesso e consistência com o banco | E063–E088 | 11 | E051, E060 | Verificações em paralelo; aplicações de banco em série (E065 → E068 → E071 → E074) |
| 4 | Ganhos rápidos e órfãos | E089–E108 | 2 | E085, E059 | Quase toda paralela |
| 5 | Perfil técnico e busca de talentos | E109–E136 | 15 | E051, E081 | Front e funções em paralelo; mudanças em `search_candidatos` em série (E120 → E123 → E125) |
| 6 | Atração, IA explicável, automações e LGPD | E137–E162 | 9 | E060, E081, E134 | 5 trilhas independentes: SEO, score, prompts, automações, LGPD |
| 7 | Funcionalidades novas aprovadas pelo dono | E163–E183 | 16 | E159, decisões D20–D22, D30, D31, D33 | Grupos em série no banco; telas em paralelo |
| 8 | Infraestrutura e ferramentas (R3 por último) | E184–E190 | 6 | E062, decisões D15, D16, D18 | 3 trilhas paralelas |
| Fechamento | Documentação verdadeira, inventário reconciliado, relatório | E191–E200 | 0 | E190 | E191–E194 em paralelo; depois em série |

### Diagramas de dependência (idênticos à coluna `depende_de` do CSV)

**Preparação e Onda 1**

```mermaid
graph LR
  E002 --> E003 & E004 & E005
  E002 --> E006 --> E007 --> E008
  E002 --> E009 --> E010 --> E013
  E002 --> E011 --> E012
  E001 --> E014 & E015 & E018 & E019 & E022 & E023 & E029 & E030 & E031 & E032 & E035
  E001 --> E016 --> E017
  E001 --> E020 --> E021
  E001 --> E024 & E025
  E024 & E025 --> E026
  E001 --> E027 --> E028
  E001 --> E033 --> E034
  E005 & E010 & E013 & E014 & E015 & E017 & E018 & E019 & E021 & E022 & E023 & E026 & E028 & E029 --> E036
```

**Onda 2**

```mermaid
graph LR
  E004 --> E037 --> E038 --> E039 --> E040 --> E041
  E039 --> E042 & E043 & E044 & E046 & E047
  E039 & E044 --> E045
  E034 & E039 --> E048
  E003 --> E049 --> E050 --> E051
  E040 & E051 --> E052
  E003 --> E053
  E051 & E053 --> E054 --> E055
  E053 --> E056
  E055 & E056 --> E057
  E053 --> E058
  E002 --> E059
  E039 & E059 --> E060
  E039 & E059 --> E061
  E040 & E045 & E052 & E055 & E057 & E058 & E060 & E061 --> E062
```

**Onda 3**

```mermaid
graph LR
  E003 & E051 --> E063 --> E064 --> E065
  E003 & E051 --> E066
  E065 & E066 --> E067 --> E068 --> E069 --> E070 --> E071
  E003 & E051 --> E072
  E071 & E072 --> E073 --> E074
  E003 & E051 --> E075 --> E076
  E003 & E051 --> E077
  E076 & E077 --> E078
  E059 --> E079
  E060 & E079 --> E080
  E060 --> E081
  E002 --> E082
  E081 & E082 --> E083
  E001 --> E084 & E085
  E005 & E083 --> E086 --> E087
  E065 & E068 & E071 & E074 & E076 & E078 & E080 & E083 & E084 & E085 & E087 --> E088
```

**Onda 4**

```mermaid
graph LR
  E085 --> E089 & E098
  E001 --> E090 & E091 & E092 & E093 & E100 & E102 & E104
  E059 --> E094 --> E095 --> E096
  E003 & E051 --> E097
  E012 --> E099
  E100 --> E101
  E101 & E102 --> E103
  E091 & E104 --> E105
  E037 --> E106
  E092 & E106 --> E107
  E089 & E090 & E091 & E093 & E096 & E098 & E099 & E101 & E103 & E105 & E107 --> E108
```

**Onda 5**

```mermaid
graph LR
  E003 & E051 --> E109 --> E110 --> E111
  E111 --> E112 --> E117
  E111 --> E113 --> E114
  E081 & E111 --> E115 --> E116
  E003 & E051 --> E118
  E111 & E118 --> E119 --> E120
  E001 --> E121
  E120 & E121 --> E122 --> E123 --> E124 --> E125
  E097 & E125 --> E126 --> E127 --> E128
  E003 & E051 --> E129
  E055 & E127 & E129 --> E130 --> E131
  E078 & E131 --> E132 --> E133 --> E134
  E125 --> E135
  E112 & E114 & E116 & E117 & E125 & E128 & E131 & E134 & E135 --> E136
```

**Onda 6**

```mermaid
graph LR
  E090 --> E137 --> E138
  E060 & E081 --> E139
  E005 & E139 --> E140
  E003 --> E141 --> E142
  E002 --> E143
  E115 & E143 --> E144 --> E145
  E001 --> E146
  E134 & E146 --> E147 --> E148
  E057 & E081 --> E149
  E055 & E149 --> E150
  E003 & E023 --> E151
  E133 & E151 --> E152
  E019 & E081 --> E153
  E152 & E153 --> E154 --> E155 --> E156 --> E157
  E144 & E157 --> E158 --> E159
  E117 --> E160
  E005 --> E161
  E138 & E140 & E142 & E145 & E148 & E150 & E152 & E155 & E157 & E159 & E160 & E161 --> E162
```

**Onda 7**

```mermaid
graph LR
  E125 & E159 --> E163 --> E164 --> E165
  E055 & E164 --> E166 --> E167
  E157 & E167 --> E168
  E167 --> E169 --> E170 --> E171
  E159 & E171 --> E172 --> E173
  E172 --> E174 --> E175 --> E176
  E175 --> E177 --> E178
  E152 & E178 --> E179 --> E180
  E145 & E180 --> E181 --> E182
  E165 & E167 & E168 & E170 & E173 & E176 & E178 & E180 & E182 --> E183
```

**Onda 8 e Fechamento**

```mermaid
graph LR
  E005 & E062 --> E184
  E140 & E184 --> E185 --> E186
  E003 & E040 --> E187 --> E188
  E042 --> E189
  E184 & E186 & E188 & E189 --> E190
  E190 --> E191 & E192 & E193 & E194
  E191 & E192 & E193 --> E195
  E195 --> E196 & E197
  E196 & E197 --> E198 --> E199 --> E200
```

## 6. As 200 etapas

Cada etapa está no formato completo (rastreio, ordem, objetivo de negócio, tipo, risco, esforço, aprovação, decisão, contexto, escopo fazer e não fazer, arquivos, checklist, evidência, rollback, se travar).

| Arquivo | Etapas | Conteúdo |
|---|---|---|
| [`etapas/00-preparacao.md`](etapas/00-preparacao.md) | E001–E005 | Preparação |
| [`etapas/01-onda-1-a.md`](etapas/01-onda-1-a.md) | E006–E016 | Onda 1: segredos, limite de requisições, tela de segurança, integrações que fingem conexão |
| [`etapas/01-onda-1-b.md`](etapas/01-onda-1-b.md) | E017–E036 | Onda 1: SSO, LGPD e SLA de fachada, gestor, analytics, documentação falsa, resíduos |
| [`etapas/02-onda-2.md`](etapas/02-onda-2.md) | E037–E062 | Onda 2 |
| [`etapas/03-onda-3.md`](etapas/03-onda-3.md) | E063–E088 | Onda 3 |
| [`etapas/04-onda-4.md`](etapas/04-onda-4.md) | E089–E108 | Onda 4 |
| [`etapas/05-onda-5.md`](etapas/05-onda-5.md) | E109–E136 | Onda 5 |
| [`etapas/06-onda-6.md`](etapas/06-onda-6.md) | E137–E162 | Onda 6 |
| [`etapas/07-onda-7.md`](etapas/07-onda-7.md) | E163–E183 | Onda 7 |
| [`etapas/08-onda-8.md`](etapas/08-onda-8.md) | E184–E190 | Onda 8 |
| [`etapas/09-fechamento.md`](etapas/09-fechamento.md) | E191–E200 | Fechamento |

Rastreador: [`plano_200_etapas.csv`](plano_200_etapas.csv), com as colunas `etapa, titulo, onda, ids_auditoria, tipo, risco, esforco, depende_de, paralelizavel_com, decisao, aprovacao_humana, status, agente, pr, deploy, data_conclusao`. Onda 0 = preparação; onda 9 = fechamento.

## 7. Matriz de rastreabilidade

Em [`matriz_rastreabilidade.md`](matriz_rastreabilidade.md): os 214 itens, cada um com as etapas que o tratam, a decisão que o destrava ou o motivo de exclusão.

## 8. Apêndice — Excluídos

32 itens foram excluídos porque a reconferência de 31/12/2026 mostrou que já estão resolvidos no código. O motivo de uma linha de cada um está na matriz.

- Plano de melhorias: PM-01, PM-02, PM-03, PM-09, PM-10.
- Melhorias pendentes: MP-C1, MP-C6, MP-A1, MP-A3, MP-A4, MP-A5, MP-A11, MP-M3, MP-M4, MP-L1, MP-L2, MP-L3, MP-L4, MP-L5, MP-L8, MP-L9.
- Roadmap: RD-W1.2, RD-W1.3, RD-W1.4, RD-W1.5, RD-W2.3, RD-W2.5, RD-W2.6.
- Outros: QA-R12, AR-03, AR-ENC, OBS-AG-14.

Além deles, 153 das 177 linhas marcadas como entregues na auditoria de funcionalidades de 15/03/2026 não foram reabertas (os arquivos citados existem no HEAD).

Nenhum item abandonado de propósito foi ressuscitado. Os itens rotulados como futuro nas fontes estão como decisão com recomendação "não fazer agora" (D12, D13, D14, D19, D23, D24, D26, D28, D29, D32).

## 9. Achados fora de escopo

_(vazio — os executores registram aqui, com data, etapa em que foi visto e arquivo:linha, o que encontrarem fora da etapa. Não corrigir.)_

## 10. Autoverificação de 31/12/2026

| Verificação | Resultado |
|---|---|
| Li 100% dos arquivos da auditoria | Sim para as 11 fontes da seção 1; os 6 documentos não lidos estão listados lá, com o motivo |
| Contagem de etapas = 200 | Sim (script: 200 no CSV, 200 nos arquivos, sem falta nem sobra) |
| Todo ID aparece na matriz | Sim (script: 214 linhas; 143 com etapa, 39 só decisão, 32 excluídos; etapas da matriz = etapas do CSV) |
| Toda etapa tem ao menos um ID | Sim (script) |
| Nenhuma etapa genérica | Sim; as etapas de verificação de onda citam os itens que reconferem |
| Nenhum abandonado ressuscitado | Sim |
| Toda etapa R3 tem aprovação no checklist e rollback | Sim (script: 79 etapas) |
| Checklists binários | Sim por leitura; não há item "testar manualmente" |
| Dependências sem ciclo e sem etapa posterior | Sim (script) |
| Paralelas não tocam os mesmos arquivos | Conferido por leitura dos "Arquivos/objetos esperados", não por script; em caso de choque vale a regra 2 |
| Referência a arquivo e linha confirmada | As de código foram confirmadas no HEAD `465c9d5`; o que não foi está escrito como "confirmar na execução" ou vira item de verificação. Nada de banco foi confirmado |
| Cada decisão tem recomendação e etapas bloqueadas | Sim (33 decisões; 15 não bloqueiam etapa porque o item é só de decisão) |
