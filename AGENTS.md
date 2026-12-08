# 🤖 AGENTS.md — Fluxo de Estudos & Convenções do Repositório

> **Leia este arquivo no início de qualquer sessão** para entender o contexto completo da preparação, a estrutura das pastas e o protocolo padrão de estudo sem que o candidato precise reexplicar.

---

## 1. 🎯 Contexto do Concurso & Perfil do Candidato

- **Concurso:** **UFMS** — *Analista de Tecnologia da Informação / Gestão de Projetos de Software* (Prova em `17/01/2027`).
- **Banca Examinadora:** **FAPEC** + Comissão Docente **FACOM/UFMS**.
  - **Formato:** Objetiva de **5 alternativas (`A, B, C, D, E`)**, foco em **literalidade normativa**, listas/taxonomias clássicas, itens `I, II, III, IV` e pedidos de **`INCORRETA` / `EXCETO`**.
- **Perfil do Candidato:** **Graduado em Engenharia de Software**.
  - Aplicar **Estudo Reverso (Fast-Track)** em temas de Computação/Lógica Booleana que já domina na prática.
  - Aplicar **Teoria Direcionada / Decoreba de Banca** em normas, legislações, processos (MPS.BR, PMBOK, IN 94/2022) e gramática.

---

## 2. 📂 Estrutura do Repositório

| Caminho | Função |
| :--- | :--- |
| [gestao/CRONOGRAMA_ESTUDOS.md](gestao/CRONOGRAMA_ESTUDOS.md) | Cronograma mestre planejado de 53 aulas (`20/11/2026` a `10/01/2027`) com status `[ ]`/`[x]` e links de apoio. |
| [gestao/PLANO_REVISAO.md](gestao/PLANO_REVISAO.md) | Agenda de revisão espaçada (`+24h` p/ nota `<65%`, `+7d`, `+15d`, `+30d`) com teto diário de 45–60 min e controle por aula. |
| [gestao/DIARIO_ESTUDOS.md](gestao/DIARIO_ESTUDOS.md) | Diário real dia a dia comparando **Planejado × Realizado** para identificar problemas, lacunas e oportunidades. |
| [gestao/PAINEL_QUESTOES.md](gestao/PAINEL_QUESTOES.md) | Placar consolidado de acertos, aproveitamento e pontos de revisão por matéria. |
| [gestao/CONTROLE_HORAS.md](gestao/CONTROLE_HORAS.md) | Registro diário de horários e tempo líquido de estudo. |
| `materias/` | PDFs principais, mapas mentais e listas extras organizados por disciplina *(ignorado no Git)*. |
| `resumos/` | Resumos de Ramp-Up organizados **por disciplina** (`resumos/<disciplina>/<SIGLA>-<NN>-<Tema>.md`). |
| `questoes/` | Cadernos de questões em Markdown com checkboxes (`- [ ]`) **por disciplina** (`questoes/<disciplina>/Dia-XX-DD.MM-<Tema>.md`). |
| `site/` | Projeto Quartz v5 (`5.2.2`) para publicação automática no GitHub Pages. |
| [.agent/skills/skill-professor.md](.agent/skills/skill-professor.md) | **Skill obrigatória permanente** de postura do agente (professor imparcial, diagnóstico por dados e protocolo anti-reincidência). |
| [.agent/skills/skill-resumo.md](.agent/skills/skill-resumo.md) | **Skill obrigatória** para gerar Resumos de Ramp-Up e conduzir prática interativa. |
| [.agent/skills/skill-questoes.md](.agent/skills/skill-questoes.md) | **Skill obrigatória** para gerar e registrar histórico nos Cadernos de Questões (`A–E`). |
| [.agent/skills/skill-semana.md](.agent/skills/skill-semana.md) | **Skill obrigatória** para preparação semanal em lote (*"Crie o material da Semana"*): executa dia a dia (estudo + revisões) e organiza `site/index.md` por dia da semana. |

### Pastas padronizadas por disciplina (`resumos/` e `questoes/`):
- `lingua-portuguesa/` (`LP-XX`)
- `governanca-ti/` (`GTI-XX`)
- `engenharia-software/` (`ES-XX`)
- `legislacao-ti/` (`LTI-XX`)
- `legislacao/` (`DC-XX`, `L8112-XX`, `L9784-XX`)
- `raciocinio-logico/` (`RLM-XX`)
- `lingua-inglesa/` (`ING-XX`)

---

## 3. 📅 Regra de Ouro: Dia Real × Dia do Cronograma

- O candidato pode estar **adiantado ou atrasado** em relação às datas planejadas no `gestao/CRONOGRAMA_ESTUDOS.md`.
- **Resumos** são salvos **por disciplina** (`resumos/<disciplina>/<SIGLA>-<NN>-<Tema>.md`), registrando no cabeçalho a data real e o dia correspondente do cronograma.
- **Cadernos de Questões** mantêm a referência cronológica no nome (`questoes/<disciplina>/Dia-XX-DD.MM-<Tema>.md`), usando sempre o **dia real de estudo e a data de hoje** (`Dia-01`, `Dia-03`, `Dia-04`, `Dia-05`, `Dia-06`...).
- **Diário de Estudos (`gestao/DIARIO_ESTUDOS.md`):** registrar tudo o que foi feito no dia real e atualizar o comparativo com o cronograma, destacando problemas (baixo aproveitamento, atrasos, aulas sem placar) e oportunidades (adiantamentos, janelas livres para revisão).
- No `gestao/CRONOGRAMA_ESTUDOS.md`, localizar a aula solicitada e vincular o resumo apontando para `../resumos/<disciplina>/...`. **Nunca** marcar `[x]` antes de o candidato concluir as questões.

---

## 3.1 🔗 Convenção de Links Internos (Obsidian + Quartz)

- O repositório funciona simultaneamente como **Vault do Obsidian** e site **Quartz v5** (`markdownLinkResolution: shortest`, `@quartz-community/obsidian-flavored-markdown`, `backlinks` e `graph` ativos em `site/quartz.config.yaml`).
- **Sintaxe padrão entre notas publicadas (`gestao/`, `resumos/`, `questoes/`):** usar **wikilinks com alias** `[[Nome-Do-Arquivo|Rótulo Amigável]]` *(sem `.md` e sem depender de `../../`)*. O Quartz resolve pelo nome único do arquivo e habilita **popovers de pré-visualização, backlinks automáticos e grafo de conexões** no site. *(Links `file://` para PDFs em `materias/` ficam restritos ao Roteiro Prático para uso local, pois `materias/` não é publicado no GitHub Pages.)*
- **Linkagem bidirecional obrigatória no cabeçalho (`> **🔗 Navegação Rápida:** ...`):**
  - **Todo Resumo** (`resumos/<disciplina>/<SIGLA>-<NN>-<Tema>.md`) deve conter no topo o link para o(s) **Caderno(s) de Questões** daquela aula (`[[Dia-XX-DD.MM-<Tema>|📝 Caderno de Questões]]`), além de `[[CRONOGRAMA_ESTUDOS|📅 Cronograma]]` e `[[PAINEL_QUESTOES|📊 Painel de Questões]]`.
  - **Todo Caderno de Questões** (`questoes/<disciplina>/Dia-XX-...md` ou `questoes/revisoes/...`) deve conter no topo o link de volta para o(s) **Resumo(s) correspondente(s)** (`[[<SIGLA>-<NN>-<Tema>|🚀 Resumo de Ramp-Up]]`), além de `[[CRONOGRAMA_ESTUDOS|📅 Cronograma]]` e `[[PAINEL_QUESTOES|📊 Painel de Questões]]` *(e `[[PLANO_REVISAO|🔁 Plano de Revisão]]` nos cadernos de revisão)*.

---

## 4. 🔄 Fluxo Padrão de Cada Sessão de Estudo

> **Ordem de Execução Diária (Prioridade do Candidato):**
> - **Bloco 1 (Prioridade 1 — Conteúdo Novo):** Começar pelo **assunto novo do dia** (Resumo de Ramp-Up + estudo teórico direcionado) para não travar o avanço do edital quando houver revisões pendentes.
> - **Bloco 2 (Prática + Revisões):** Resolver os **exercícios das revisões vencidas/pendentes** (respeitando o teto de `45–60 min` e a regra de corte por notas `< 70%` em [gestao/PLANO_REVISAO.md](gestao/PLANO_REVISAO.md)) **+ o caderno de questões do assunto novo** estudado no Bloco 1.
> - **Regra de Volume (`10q` no Dia 0 × Revisões `10q` por Assunto):**
>   - **Dia 0 (`10q`):** Se nota no Dia 0 `≥ 80%`, `10 questões` são suficientes como linha de base (`Dia 0 10q + R1 10q + R2 10q + R3 10q` = `40` questões inéditas por tópico no ciclo completo). Se nota `< 70%` ou decoreba pura (`L8112`, `L9784`), aplicar reforço antes de considerar a base fechada.
>   - **Revisões (`10q` por assunto):** Cada assunto em revisão recebe **`10 questões inéditas`**. *(Regra 50/50 de `LP-17` pausada a partir de `03/12/2026` após `LP-17` atingir `95,0%` (`19/20`), focando 100% em gramática até a Sprint 4.)*
>   - **Agrupamento de Lógica Proposicional (`RLM-01 + RLM-02 + RLM-03`):** *Estruturas Lógicas I (`RLM-01`)*, *Estruturas Lógicas II (`RLM-02`)* e *Equivalências Lógicas (`RLM-03`)* formam **uma única matéria/bloco de revisão (`Lógica Proposicional`)** nos planos e revisões *(mantendo nos diagnósticos a proporção de erros por subtópico para não mascarar lacunas pontuais)*.

1. **Identificar a Aula & Dia Real:** Conferir em [gestao/CRONOGRAMA_ESTUDOS.md](gestao/CRONOGRAMA_ESTUDOS.md) a aula solicitada/pendente e verificar em [gestao/DIARIO_ESTUDOS.md](gestao/DIARIO_ESTUDOS.md) e [gestao/CONTROLE_HORAS.md](gestao/CONTROLE_HORAS.md) qual é o `Dia-XX` real de hoje.
2. **Bloco 1 — Gerar Resumo de Ramp-Up:** Seguir integralmente [.agent/skills/skill-resumo.md](.agent/skills/skill-resumo.md) (inspecionar o PDF real com `pdftotext`/`pdfinfo`, checar divergência Edital × PDF, tabelas Pareto 80/20, Raio-X FAPEC, questões-modelo e roteiro no PDF), salvar em `resumos/<disciplina>/<SIGLA>-<NN>-<Tema>.md` com `Navegação Rápida` (`[[wikilinks]]`) e adicionar o link no `gestao/CRONOGRAMA_ESTUDOS.md` (sem marcar `[x]`). *(O Quartz gera a árvore de navegação automaticamente no deploy.)*
3. **Bloco 2 — Gerar Caderno de Questões & Exercícios de Revisão:**
   - Seguir [.agent/skills/skill-questoes.md](.agent/skills/skill-questoes.md): **10 questões no formato FAPEC (`A–E`)**, com checkboxes `- [ ]`, link bidirecional no topo para o resumo (`[[...]]`) e **gabarito seco no final (sem comentários)**, salvas em `questoes/<disciplina>/Dia-XX-DD.MM-<Tema>.md` (atualizando o resumo com o wikilink do caderno criado).
   - Se houver revisões vencidas/pendentes em [gestao/PLANO_REVISAO.md](gestao/PLANO_REVISAO.md), incluir os exercícios de revisão no Bloco 2 junto à prática do tema do dia.
   - *(Se o candidato pedir prática interativa no chat em vez de caderno, enviar 1 questão por vez sem gabarito, conforme seção 5 de `skill-resumo.md`.)*
4. **Regra Especial de Língua Portuguesa (`LP-17` Pausada desde `03/12/2026`):**
   - A intercalação 50/50 com **Compreensão e Interpretação de Textos (`LP-17`)** foi **temporariamente suspensa** a pedido do candidato após atingir **`19/20` (`95,0%`)** em 4 sessões, liberando `100%` das questões de Português para o fechamento da cadeia gramatical (`LP-04` a `LP-12`). Retomar `LP-17` apenas nos simulados da **Sprint 4 (`11–15/01`)**.
4.1 **Modo Semanal em Lote (*"Crie o material da Semana"*):**
   - No início de cada semana, quando o candidato solicitar *"Crie o material da Semana"* (ou equivalente), seguir integralmente [.agent/skills/skill-semana.md](.agent/skills/skill-semana.md): preparar **toda a semana dia por dia** (um dia por etapa + commit por dia, para não perder qualidade), gerando Resumos de Ramp-Up + Cadernos de Questões novos + Cadernos de Revisão Espaçada (`R1`/`R2`/`R3`), atualizando `CRONOGRAMA_ESTUDOS.md` (sem `[x]`), `PLANO_REVISAO.md`, links bidirecionais nos resumos revisados, reescrevendo `site/index.md` separado por dia (`# Segunda — X de Mês`, `## Bloco 1`, `## Bloco 2`, ..., `# Domingo — Z de Mês`) e realizando `commit` + `push` ao final.
5. **Fechamento da Sessão (após o candidato responder):**
   - Aplicar integralmente [.agent/skills/skill-professor.md](.agent/skills/skill-professor.md): avaliar respostas e opiniões com imparcialidade, elogiar apenas mérito real, dissecar exatamente onde o raciocínio quebrou e ensinar como corrigir (com mnemônicos para decorebas).
   - Registrar no próprio caderno em `questoes/<disciplina>/Dia-XX-DD.MM-<Tema>.md` as alternativas escolhidas (`[x]`, `✅`/`❌`), o placar no cabeçalho e o histórico na tabela final.
   - Atualizar o resumo da aula em `resumos/<disciplina>/` com a seção `📊 Resultado da Prática de Questões` e os pontos para próximas revisões.
   - Atualizar [gestao/PAINEL_QUESTOES.md](gestao/PAINEL_QUESTOES.md) com o novo placar e pontos de atenção.
   - Atualizar [gestao/DIARIO_ESTUDOS.md](gestao/DIARIO_ESTUDOS.md) anotando o que foi concluído no dia real, placar e eventuais problemas/oportunidades frente ao cronograma.
   - Atualizar [gestao/CONTROLE_HORAS.md](gestao/CONTROLE_HORAS.md) com conteúdo e tempo líquido (quando informado).
   - Marcar `[x]` na aula e no checklist correspondente do [gestao/CRONOGRAMA_ESTUDOS.md](gestao/CRONOGRAMA_ESTUDOS.md).
