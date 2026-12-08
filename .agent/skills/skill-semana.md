# 📅 Skill: Preparação Semanal em Lote ("Crie o material da Semana")

> **Propósito:** Padronizar a preparação completa de uma semana inteira de estudos (Resumos de Ramp-Up + Cadernos de Questões novos + Cadernos de Revisão Espaçada `R1`/`R2`/`R3` + atualização de gestão e `site/index.md` semanal), executando **um dia por etapa** para preservar o máximo rigor e qualidade sem perda de profundidade.
> **Gatilho:** Sempre que o candidato solicitar algo como *"Crie o material da Semana"*, *"Prepare a Semana X"* ou *"Prepare o conteúdo até dia DD/MM"*.

---

## 1. 🔍 Etapa 0 — Mapeamento da Semana (Antes de Gerar Qualquer Arquivo)

1. Ler `gestao/CRONOGRAMA_ESTUDOS.md`, `gestao/PLANO_REVISAO.md`, `gestao/DIARIO_ESTUDOS.md` e `gestao/PAINEL_QUESTOES.md`.
2. Identificar:
   - Qual é o próximo **`Dia-XX` real** e o intervalo de datas da semana (em regra, de **Segunda a Domingo**, ou do dia atual até o **Domingo** de Revisão Espaçada da semana).
   - Quais **aulas novas** entram em cada dia (respeitando eventuais **adiantamentos/atrasos** já ocorridos no `DIARIO_ESTUDOS.md` — nunca gerar resumo para aula que já foi concluída `[x]`).
   - Quais **revisões programadas (`R1 +7d`, `R2 +15d`, `R3 +30d` ou `+24h`)** caem em cada dia conforme `gestao/PLANO_REVISAO.md` (observando alertas prioritários 🔴 `< 70%` e avisos `⚠️ SEM CONSULTA`).
   - Regra ativa de Português: enquanto `LP-17` estiver pausada (até a Sprint 4), todos os cadernos de Língua Portuguesa são **100% gramática/tema da aula**.
3. Montar mentalmente (ou via checklist de etapas) o plano **dia a dia** antes de começar a extrair PDFs.

---

## 2. 🏗️ Execução por Etapas (UM Dia por Vez — Regra Anti-Perda de Qualidade)

Para **cada dia da semana**, executar o ciclo completo abaixo antes de passar para o dia seguinte:

1. **Verificação Anti-Repetição:** listar os enunciados/títulos (`## Questão`) de todos os cadernos já existentes da(s) matéria(s) em revisão para garantir **zero repetição** de questões.
2. **Extração Real dos PDFs:** usar `pdftotext` (salvando textos temporários fora do repositório, na pasta de scratch) nos PDFs oficiais em `materias/` — tanto para aulas novas quanto para revisões.
   - Checar explicitamente se há questões da banca **FAPEC / UFMS** no PDF.
   - Descartar questões que dependam de imagens não transcritas ou que possuam gabarito/comentário contraditório no PDF.
3. **Bloco 1 (Conteúdo Novo do Dia):**
   - Criar o **Resumo de Ramp-Up** seguindo integralmente `.agent/skills/skill-resumo.md`, salvo em `resumos/<disciplina>/<SIGLA>-<NN>-<Tema>.md`.
   - Incluir `> **🔗 Navegação Rápida:**` com wikilinks bidirecionais (`[[...]]`) para o caderno do dia, Cronograma, Plano de Revisão e Painel.
4. **Bloco 2 (Caderno Novo + Revisões Programadas do Dia):**
   - Criar o **Caderno de Questões do assunto novo** (`10q`, preferencialmente `A–E`, gabarito seco no final sem comentários, zero sobreposição com Modelos Resolvidos do resumo) seguindo `.agent/skills/skill-questoes.md`, salvo em `questoes/<disciplina>/Dia-XX-DD.MM-<Tema>.md`.
   - Criar um **Caderno de Revisão Espaçada** (`10q` inéditas por assunto; `RLM-01/02/03` agrupadas em um único bloco de Lógica Proposicional) salvo em `questoes/revisoes/Dia-XX-DD.MM-Rev-R<N>-<SIGLA>.md`.
   - Priorizar questões que ataquem diretamente os **pontos fracos / erros anteriores** registrados no `gestao/PAINEL_QUESTOES.md` e nos cadernos prévios.
   - Destacar no cabeçalho quando a bateria exigir **🔴 Prioridade Máxima (`< 70%`)** ou **⚠️ FAZER SEM CONSULTA**.
5. **Commit Limpo da Etapa do Dia:**
   - Ao concluir todos os arquivos daquele dia, fazer um commit atômico:
     `feat(dia-XX): resumo e caderno <SIGLA> + Rev <R1/R2> <...>`

---

## 3. 🧩 Etapa Final — Integração Semanal, `site/index.md` e Push

Somente após todos os dias da semana estarem prontos e commitados individualmente:

1. **`gestao/CRONOGRAMA_ESTUDOS.md`:**
   - Adicionar `[🚀 Resumo de Ramp-Up (Dia XX Real ...)](../resumos/<disciplina>/<Arquivo>.md)` no `Checklist da Aula` de cada aula nova preparada.
   - **NUNCA marcar `[x]`** antes de o candidato concluir as questões.
2. **`gestao/PLANO_REVISAO.md`:**
   - Atualizar as linhas da semana vinculando todos os cadernos de revisão prontos (`../questoes/revisoes/Dia-XX-...md`) e refletindo eventuais aulas adiantadas.
3. **Linkagem Bidirecional nos Resumos Revisados:**
   - Atualizar a linha `> **🔗 Navegação Rápida:**` de **todos os resumos antigos que tiveram caderno de revisão criado na semana**, adicionando o wikilink `[[Dia-XX-DD.MM-Rev-...|🔁 Revisão R<N> (Dia XX)]]`.
4. **Reescrever `site/index.md` no Formato Semanal Padrão:**
   - Organizar a semana inteira separada por dia, sempre com `## Bloco 1` (leitura/Ramp-Up ou Active Recall) e `## Bloco 2` (cadernos de questões + revisões), usando `[[wikilinks]]` com alias:
   ```markdown
   ---
   title: 📚 Caderno de Estudos — UFMS (Analista de TI)
   ---

   # 🎯 Roteiro Completo da Semana N (`DD/MM` a `DD/MM/AAAA`)

   # Segunda — X de Mês
   ## Bloco 1
   - [ ] ...
   ## Bloco 2
   - [ ] ...

   # Terça — Y de Mês
   ## Bloco 1
   ## Bloco 2
   ...

   # Domingo — Z de Mês
   ## Bloco 1
   ## Bloco 2

   ---
   # 🗂️ Navegação Geral — UFMS (Analista de TI / Gestão de Projetos)
   ...
   ```
5. **Commit Final & Push:**
   - Commitar as atualizações de gestão, links bidirecionais e `site/index.md`:
     `docs(semana-N): atualizar site/index.md semanal, cronograma, plano de revisão e links bidirecionais`
   - Executar `git push origin main` e confirmar `git status` limpo.

---

## 4. ✅ Checklist de Qualidade da Entrega Semanal

- [ ] Cada dia foi produzido em sua própria etapa e commitado separadamente?
- [ ] Todos os resumos e questões vieram de extração real dos PDFs em `materias/`?
- [ ] Há zero repetição de questões em relação aos cadernos anteriores e aos Modelos Resolvidos?
- [ ] Todos os cadernos têm checkboxes `- [ ]` e gabarito seco ao final (sem comentários)?
- [ ] Nenhuma aula nova foi marcada `[x]` em `CRONOGRAMA_ESTUDOS.md`?
- [ ] `site/index.md` está separado por `# Dia — Data` → `## Bloco 1` / `## Bloco 2` até Domingo?
- [ ] Tudo foi commitado e enviado com `git push origin main`?
