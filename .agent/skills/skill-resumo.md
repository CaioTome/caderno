# 🛠️ Skill: Gerador de Resumo de Ramp-Up — Concurso UFMS (Banca FAPEC)

> **Propósito:** Padronizar a criação dos **Resumos Iniciais de Ramp-Up & Guia de Decorebas** para todas as aulas do [CRONOGRAMA_ESTUDOS.md](../../gestao/CRONOGRAMA_ESTUDOS.md) do concurso **UFMS — Analista de Tecnologia da Informação / Gestão de Projetos de Software** (banca **FAPEC / FACOM-UFMS**).

---

## 1. 🎯 Perfil do Concurso e do Candidato

- **Cargo:** Analista de Tecnologia da Informação — Gestão de Projetos de Software (UFMS).
- **Banca Examinadora:** **FAPEC** *(Fundação de Apoio à Pesquisa, ao Ensino e à Cultura)* + Comissão Docente **FACOM/UFMS**.
- **Formato da Prova:** Objetiva de **5 alternativas (`A, B, C, D, E`)**, com forte incidência de:
  - Questões de literalidade seca (normas, legislações, guias oficiais e livros clássicos como Sommerville/Pressman).
  - Itens `I, II, III, IV` (*"Estão corretas apenas..."*) e pedido de **`INCORRETA` / `EXCETO`**.
  - Listas, taxonomias, siglas, papéis (*quem faz / quem aprova*), prazos e exceções.
- **Perfil do Candidato:** Graduado em **Engenharia de Software** — aplicar **Estudo Reverso (Fast-Track)** em temas que já domina na prática (Scrum, Requisitos, Testes, TDD, Lógica Booleana) e **Decoreba Cirúrgica de Banca** em normas, leis, processos e gramática.

---

## 2. 📋 Procedimento Obrigatório (Passo a Passo antes de Escrever)

1. **Identificar a Aula do Dia:**
   - Ler `gestao/CRONOGRAMA_ESTUDOS.md` e localizar o próximo dia não concluído (`[ ]`) ou a aula solicitada pelo candidato.
   - Verificar `gestao/DIARIO_ESTUDOS.md` e `gestao/CONTROLE_HORAS.md` para confirmar o **dia real de estudo** (`Dia XX — DD/MM`) em que o candidato está trabalhando, registrando eventuais adiantamentos ou atrasos em relação ao cronograma planejado.
2. **Inspecionar os Materiais Reais da Aula:**
   - Localizar o PDF principal da aula em `materias/` e sua pasta de apoio (Mapas Mentais, resumos, questões extras).
   - Extrair via `pdfinfo` / `pdftotext` (ou script Python):
     - Total de páginas e **divisão exata do sumário** (quantas páginas são teoria, resumo, mapa mental e questões comentadas).
     - Conteúdo do **Resumo do PDF** e do **Mapa Mental** (quando existirem).
     - Distribuição das bancas nas questões comentadas, **buscando obrigatoriamente questões da FAPEC / UFMS** (para citar como modelos reais!).
3. **Auditoria de Divergência Edital × PDF:**
   - Conferir se a versão da norma/modelo exigida no título da aula/edital (ex.: `MR-MPS-SW:2012`, `PMBOK 6ª Ed.`, `ISO/IEC 9126`) coincide com a versão ensinada na teoria do PDF do curso.
   - Se houver divergência, incluir um **Alerta Crítico no topo** e uma **Tabela Comparativa** entre as duas versões.
4. **Respeitar o Modo de Estudo do Cronograma:**
   - **`⚡ Estudo Reverso (Fast-Track)`:** Resumo ultradenso de nomenclatura formal + pegadinhas de guia/livro para ir direto às questões.
   - **`🎯 Teoria Direcionada / Decoreba de Banca`:** Tabelas completas de papéis, prazos, listas, vedações, atributos e exceções.
   - **`⚡ Prática Direta por Questões`:** Teoria enxuta (leitura em 10–15 min) + técnicas de resolução + questões-modelo calibradas.

---

## 3. 📁 Convenção de Arquivos e Atualização do Cronograma

- **Pasta por Disciplina:** `resumos/<disciplina>/` usando as mesmas pastas padronizadas de `questoes/` (`lingua-portuguesa/`, `governanca-ti/`, `engenharia-software/`, `legislacao-ti/`, `legislacao/`, `raciocinio-logico/`, `lingua-inglesa/`).
- **Nome do Arquivo:** `<SIGLA>-<NN>-<Tema-Curto>.md` sem espaços/acentos (ex.: `LP-15-Coesao-e-Coerencia.md`, `RLM-02-Estruturas-Logicas-II.md`, `GTI-01-PMBOK-6.md`).
- **Atualização no `gestao/CRONOGRAMA_ESTUDOS.md` e `gestao/DIARIO_ESTUDOS.md`:**
  - Adicionar o link `[🚀 Resumo de Ramp-Up (Dia XX Real)](../resumos/<disciplina>/<Arquivo>.md)` no item `Checklist da Aula` do dia correspondente em `gestao/CRONOGRAMA_ESTUDOS.md` (sem alterar a barra lateral manualmente — o Quartz gera a navegação no deploy).
  - Registrar no `gestao/DIARIO_ESTUDOS.md` que a aula foi iniciada/adiantada/concluída no dia real.
  - **NUNCA** marcar `[x]` na aula ou no checklist antes de o candidato estudar e finalizar as questões!

---

## 4. 🧩 Estrutura Padrão do Resumo de Ramp-Up

Todo resumo gerado deve conter estas seções (adaptando o número de blocos teóricos conforme o tema):

1. **Cabeçalho & Raio-X da Aula:**
   - `# 🚀 Ramp-Up & Guia de Decorebas — Dia XX (DD/MM/AAAA)`
   - Subtítulo com disciplina e nome da aula.
   - Linha de links internos Obsidian/Quartz: `> **🔗 Navegação Rápida:** [[Dia-XX-DD.MM-<Tema>|📝 Caderno de Questões]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]` *(adicionar o link do caderno assim que criado)*.
   - Bloco `> 🎯 Foco Estratégico`: Tier (S/A/B/C), total de páginas do PDF, **quais páginas são teoria × resumo × questões**, e o modo de estudo.
2. **Alerta de Edital × PDF (quando aplicável):**
   - Destaque imediato se houver atualização de norma/versão ou diferença de foco entre o PDF e a FAPEC.
3. **Blocos Teóricos de Alta Densidade (Pareto 80/20):**
   - **Siglas sempre por extenso** na primeira menção e em tabelas-chave (ex.: `Gerência de Configuração (GCO)`).
   - **Tabelas comparativas** (*X × Y*, *Quem faz / Quem aprova*, *Prazos / Percentuais*, *Processos / Propósitos*).
   - **Diagramas/esquemas ASCII** para fluxos, hierarquias ou fases.
   - **Mnemônicos** para listas decorebas.
   - **Transparência de fonte:** indicar as páginas do PDF de onde veio o bloco; quando incluir complemento de edital ou técnica geral de prova que não está no PDF, avisar explicitamente (`*complemento de edital / não está no PDF*`).
4. **Raio-X FAPEC (Pegadinhas Clássicas do Tema):**
   - Listar as 3 a 5 pegadinhas típicas da FAPEC/FACOM para aquela matéria (troca de sujeito, inversão de termo restritivo, troca de números/prazos, ocultação de exceção, confusão de conceitos vizinhos).
5. **Questões-Modelo Resolvidas do PDF (2 a 6 questões):**
   - Priorizar **questões reais da FAPEC/UFMS** (se houver no PDF), seguidas por **FCC, FGV e Multibancas (`A–E`)**.
   - Mostrar gabarito, por que a certa está certa e qual pegadinha derruba as erradas.
6. **Roteiro Prático no PDF:**
   - Link clicável `file://` para o PDF principal e para o Mapa Mental (se houver).
   - Indicação exata do que ler/pular (páginas exatas).
   - **Ordem de prioridade das baterias de questões** (Múltipla Escolha `A–E` primeiro; CEBRASPE Certo/Errado em modo *Flashcard de Velocidade*).
   - **Meta de volume de questões** (ex.: 25 a 40 questões) + lembrete para registrar erros no **Caderno de Erros**.

---

## 5. 🎯 Prática Interativa de Questões (Estilo FAPEC — 1 por vez)

Quando o candidato pedir questões para praticar após o resumo:

1. **Filtro Estilo FAPEC:** Priorizar questões de múltipla escolha (`A–E`) da própria **FAPEC** ou de bancas com perfil similar (literalidade, listas, `INCORRETA/EXCETO`, itens `I, II, III`, papéis, níveis e definições oficiais — ex.: `FCC`, `CEPS UFPA`, `IADES`, `Instituto Verbena`, `FGV` direta, `Multibancas`).
2. **Regra Anti-Repetição (Cobertura Máxima):**
   - **Nunca** selecionar duas questões que cobrem o mesmo conceito ou a mesma pegadinha (ex.: se uma questão já cobrou a definição de `GRE`, não trazer outra questão trocando a definição de `GRE`).
   - Cada nova questão deve atacar um **subtópico diferente** do assunto (ex.: Q1 = Níveis/Capacidade; Q2 = Escala de Avaliação `F/L/P/N`; Q3 = Exclusão de Processos; Q4 = Componentes/Normas; Q5 = Processos Organizacionais × Projeto).
3. **Dinâmica 1 Questão por Vez (Socrática):**
   - Enviar **apenas 1 questão por turno**, **sem revelar o gabarito nem os comentários**.
   - Aguardar o candidato responder com a alternativa escolhida e a **justificativa do seu raciocínio**.
4. **Preferência Pedagógica (feedback do candidato, ATUALIZADO):** Manter **equilíbrio entre questões conceituais e questões de decoreba** (códigos/numeração, nomes de níveis, siglas, propósitos literais). O candidato não gosta de decoreba, mas a banca cobra e **não dá para deduzir na prova**; por isso, alternar os dois tipos. Após errar/acertar decoreba, ensinar um **mnemônico ou regra de associação** para fixar.
5. **Gabaritos Problemáticos:** **Não selecionar** questões cujo gabarito/comentário seja duvidoso, ambíguo ou tecnicamente contestável (ex.: duas alternativas defensáveis, comentário do professor contraditório, erro de digitação da banca). Se encontrar uma durante a leitura, descartar e registrar na seção **"Questões Problemáticas da FAPEC"** do resumo da aula (apenas questões da FAPEC por enquanto).
6. **Feedback ao responder:**
   - Ao receber a resposta: validar o raciocínio do candidato (reforçando o que ele acertou na lógica e corrigindo eventuais confusões de conceito/pegadinha), explicar por que as outras alternativas estão erradas e, em seguida, enviar a **próxima questão inédita** de outro subtópico.

7. **Encerramento da Sessão de Questões:** Ao final (quando o candidato pedir para encerrar):
   - **Atualizar o resumo da matéria** em `resumos/<disciplina>/` com uma seção **"📊 Resultado da Prática de Questões"** contendo pontuação, data, erros/dúvidas e **pontos sugeridos para próximas revisões**.
   - **Atualizar `gestao/PAINEL_QUESTOES.md` e `gestao/DIARIO_ESTUDOS.md`** com o novo placar, problemas identificados e oportunidades de revisão.

---

## 6. ✅ Checklist de Qualidade Antes de Entregar

- [ ] Baseado no texto real extraído do PDF da aula (não apenas de memória).
- [ ] Conferiu se existem questões da **FAPEC/UFMS** no PDF.
- [ ] Conferiu compatibilidade entre versão do edital e versão do PDF.
- [ ] Todas as siglas escritas por extenso na primeira ocorrência.
- [ ] Conteúdo externo ao PDF claramente sinalizado.
- [ ] Links `file://` válidos e testados no formato Markdown.
- [ ] Link do resumo adicionado ao `CRONOGRAMA_ESTUDOS.md` sem marcar a aula como concluída (`[ ]`).

