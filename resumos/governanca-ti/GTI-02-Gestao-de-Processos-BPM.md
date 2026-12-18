# 🚀 Ramp-Up & Guia de Decorebas — Dia 13 Real (`02/12/2026`) | Cronograma: Dia 14 (`03/12/2026`)
## 💻 Governança de TI (GTI): Aula 02 — Análise, Desenho, Desempenho, Transformação e Tecnologias de BPM

> **🔗 Navegação Rápida:** [[Dia-13-02.12-Gestao-de-Processos-BPM|📝 Caderno de Questões (Dia 13)]] • [[Dia-21-10.12-Rev-R1-GTI02|🔁 Revisão R1 (Dia 21)]] • [[Dia-13-02.12-Rev-R1-LP15-e-RLM01|🔁 Revisão R1 LP-15 + RLM-01]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> **🎯 Foco Estratégico (`⚡ TIER A — Base Obrigatória antes de BPMN`):** O PDF tem **165 páginas**, sendo apenas **54 páginas de teoria** (`págs. 3–56`), **7 páginas de resumo** (`págs. 57–63`), **1 página de mapa mental** (`pág. 64`) e **101 páginas de questões comentadas** (`págs. 65–165`: Multibancas, CEBRASPE, FGV, FUNDATEC e Instituto AOCP).  
> **Auditoria de Bancas:** **0 questões da Fundação de Apoio à Pesquisa, ao Ensino e à Cultura (FAPEC)** neste PDF, mas ótimo acervo recente (`2024–2026`) de **FGV, FCC, FUNDATEC e Instituto AOCP** em formato `A–E`.  
> **Referência do PDF:** **ABPMP BPM CBOK v4.0** *(Business Process Management Common Body of Knowledge — 9 áreas de conhecimento)*, com menções pontuais a questões que citam o CBOK 3.0.  
> **Modo de Estudo (`⚡ Estudo Reverso + Questões`):** Leia este Ramp-Up (`15–20 min`) para fixar as taxonomias literais do CBOK e ataque diretamente [[Dia-13-02.12-Gestao-de-Processos-BPM|📝 Caderno GTI-02 (10q)]].

---

## 1. 🧭 Visão Geral, Ciclo & Classificação de Processos *(PDF págs. 3–18 e 57–59)*

### A) O que é BPM (*Business Process Management*)?
- **Definição:** **Gerenciamento de Processos de Negócio (BPM)** é uma **disciplina gerencial** *(não é metodologia rígida nem conjunto fixo de ferramentas!)* que combina gestão, Tecnologia da Informação (TI) e ciências de processo para analisar, projetar, executar, monitorar e otimizar processos de negócio, entregando **valor ao cliente**.
- **Guia de referência:** **Corpo Comum de Conhecimento em Gerenciamento de Processos de Negócio (`BPM CBOK` v4.0)**, estruturado em **9 áreas de conhecimento**:
  1. Modelagem de Processos
  2. Análise de Processos
  3. Desenho de Processos
  4. Gerenciamento de Desempenho de Processos
  5. Transformação de Processos
  6. Organização da Gestão de Processos
  7. Gerenciamento Corporativo de Processos (*Processos Corporativos*)
  8. Tecnologias de BPM
  9. Práticas de Gestão de Processos *(conforme Resumo do PDF, pág. 57)*
- **Ciclo Contínuo do BPM:** **`Planejamento → Análise → Desenho → Implementação → Monitoramento → Refinamento`**. *(No CBOK 4.0, etapas podem ser executadas individualmente ou suprimidas conforme a demanda).*

### B) Princípios-Chave do BPM *(Alto índice de cobrança!)*
- Trata o trabalho **ponta a ponta** (*end-to-end*), de forma **interfuncional**, rompendo a visão isolada por departamentos ("silos funcionais").
- A **tecnologia desempenha papel de apoio**, **não** de liderança (primeiro melhora/redesenha o processo, depois automatiza!).
- É uma **decisão estratégica** que exige **patrocínio da liderança executiva** e **novos papéis/responsabilidades interfuncionais** (ex.: Dono do Processo, Escritório de Processos / BPMO).

### C) Hierarquia dos Elementos & Os 3 Tipos de Processo

| Hierarquia (do Maior ao Menor) | Definição Literal do PDF (`pág. 58`) |
| :--- | :--- |
| **1. Processo de Negócio** | Conjunto ordenado de atividades que transforma entradas em saídas para alcançar um objetivo. |
| **2. Subprocesso** | Parte **executável independentemente** dentro de um processo maior. |
| **3. Atividade** | Conjunto de tarefas relacionadas dentro de um processo. |
| **4. Tarefa** | Unidade individual de trabalho dentro de uma atividade. |
| **5. Passo** | **Menor unidade indivisível** de um processo. |
| *(Cenário / Instância)* | *Caminho específico através de um processo sob certas condições.* |

| Tipo de Processo | Papel & Relação com o Cliente | Exemplos Clássicos |
| :--- | :--- | :--- |
| **1. Primário** *(Finalístico / Essencial)* | **Agrega valor diretamente ao cliente**; ponta a ponta, ligado à missão. | Fabricação, vendas, marketing, entrega do produto/serviço. |
| **2. De Suporte** *(Apoio)* | **Invisível ao cliente**; **não** agrega valor diretamente a ele, mas dá suporte aos primários. | Recursos Humanos (RH), Tecnologia da Informação (TI), Contabilidade, Aquisições. |
| **3. De Gerenciamento** | **Governa, controla e supervisiona** os processos primários e de suporte (**não executa** a operação). | Planejamento estratégico, controle de qualidade, orçamento. |

---

## 2. 🔍 Modelagem & Análise de Processos (`AS-IS`) *(PDF págs. 19–39 e 59–62)*

### A) Diagrama × Mapa × Modelo *(Ordem Crescente de Detalhe)*

```text
Diagrama (baixo detalhe)  <  Mapa (médio detalhe)  <  Modelo (máximo detalhe)
```

| Artefato | Nível de Detalhe | O que contém | Uso típico |
| :--- | :---: | :--- | :--- |
| **Diagrama** | Baixo | Visão simplificada dos elementos principais (fluxograma simples). | Compreensão rápida / comunicação inicial. |
| **Mapa** | Médio | Papéis, responsabilidades, entradas/saídas, decisões e interfaces. | Treinamento e análise de fluxo. |
| **Modelo** | Alto *(máximo)* | Regras de negócio, métricas, dados e **sistemas de informação**. | Simulações e **automação via `BPMS`**. |

### B) Abordagens de Direcionamento e Técnicas Especializadas
- **Direcionamento:**
  - ***Top-Down* (de cima para baixo):** parte da visão geral (estratégia) e detalha subprocessos — melhor para **alinhamento estratégico**.
  - ***Bottom-Up* (de baixo para cima):** parte das tarefas individuais e agrega — bom para detalhes operacionais, **ruim** para visão geral.
  - ***Middle-Out* (híbrida):** equilibra visão geral e detalhe — indicada para **sistemas complexos**.
- **Modelagens Especializadas:**
  - **Cadeia de Valor (Michael Porter):** divide atividades em **primárias** e **de suporte**; fluxo da esquerda para a direita mostrando criação de valor.
  - **`SIPOC` (*Suppliers, Inputs, Process, Outputs, Customers*):** define escopo e fronteiras/relações do processo *(muito usado no Six Sigma)*.
  - **`VSM` (*Value Stream Mapping* — Mapeamento do Fluxo de Valor):** ferramenta do ***Lean*** para enxergar o fluxo de valor e eliminar desperdícios/etapas que não agregam valor.
  - **Dinâmica de Sistemas:** modela sistemas complexos com **laços de realimentação (*feedbacks*)** ao longo do tempo.

### C) Análise de Processos (`AS-IS` = Estado Atual)
- **Propósito:** Entender o processo **como ele é executado hoje (`AS-IS`)**, identificar **gargalos, falhas, retrabalhos e desvios** antes de propor mudanças.
- **6 Etapas da Análise (`págs. 60–61`):** (1) Documentar o processo → (2) Coletar e analisar dados → (3) Identificar gargalos/ineficiências → (4) Identificar oportunidades → (5) Priorizar melhorias (impacto × viabilidade) → (6) Elaborar plano de melhoria.
- **Conceitos Críticos na Análise (`págs. 61–62`):**
  - ***Handoff*:** **transferência de controle/responsabilidade** de uma etapa/área para outra — **ponto crítico** onde mais surgem atrasos, erros e filas.
  - **Gargalo:** ponto que **limita a capacidade geral** do processo *(todo gargalo gera ineficiência, mas nem toda ineficiência é um gargalo)*.
  - **Variação:** flutuação no desempenho ao longo do tempo.
  - **Análise de Capacidade:** calcula quanta carga de trabalho o processo suporta.
  - **Regras de Negócio:** declarações que definem/restringem condições de decisão dentro do processo.
- **Técnicas de Compreensão & Levantamento:**
  - *Compreensão:* **Benchmarking** (comparação com organizações do mesmo segmento), **Análise SWOT** (Forças, Fraquezas, Oportunidades, Ameaças) e **Melhores Práticas** (busca processos similares em **outros segmentos** para evitar *"pensamento de grupo"*).
  - *Levantamento:* Pesquisa documental, **Entrevista** *(pode omitir atividades informais)*, **Workshop Estruturado**, Conferência via Web, **Observação Direta**, **Fazer em vez de observar**, Análise de Vídeo e Simulação de Atividades.

---

## 3. ✏️ Desenho de Processos (`TO-BE`) *(PDF págs. 40–44 e 62)*

- **Propósito:** Definir o estado **futuro desejado (`TO-BE`)**, sempre **partindo do entendimento do `AS-IS`** *(não ignorar o passado nem a cultura organizacional!)*.
- **5 Níveis de Modelo (do Macro ao Micro):**
  1. **Nível 1:** Visão interfuncional *(alto nível)*
  2. **Nível 2:** Subprocessos
  3. **Nível 3:** Áreas funcionais
  4. **Nível 4:** Atividades
  5. **Nível 5:** Tarefas *(menor nível no desenho)*
- **7 Passos do `TO-BE`:** Escolher ferramenta → Listar/ponderar/priorizar mudanças → Decidir escala (incremental × sistêmica) → Desenhar o `TO-BE` → **Simular e otimizar** antes de implantar → Gerar aplicação `BPMS` → Criar interfaces para dados e sistemas legados.
- **Princípios de Desenho (`CBOK 4.0`):** desenhar **em torno de atividades que agregam valor**, **redesenhar antes de automatizar**, reduzir *handoffs*, capturar a informação uma única vez e compartilhá-la, prover um único ponto de contato.

---

## 4. 📊 Gerenciamento de Desempenho de Processos *(PDF págs. 45–48 e 62–63)*

### A) Hierarquia da Medição *(Não confunda os 3 termos!)*

| Conceito | Definição Literal | Exemplo |
| :--- | :--- | :--- |
| **Medida** | **Dado bruto / quantidade específica** coletada. | Tempo de ciclo de um chamado (`18 min`), nº de erros (`4`). |
| **Métrica** | **Medida padronizada** para comparação ao longo do tempo ou entre processos. | Custo por transação, taxa de erros (`%`). |
| **Indicador (`KPI`)** | **Métrica ou combinação de métricas** vinculada a **metas** para decisão gerencial. | *Key Performance Indicator*: `%` de chamados no SLA vs. meta de `95%`. |

### B) Dimensões & Maturidade
- **4 Dimensões Clássicas de Desempenho (`CBOK`):** **Tempo**, **Custo** *(ex.: **Custo de Recurso** = valor monetário associado aos insumos e mão de obra para concluir o processo)*, **Capacidade** e **Qualidade**.
- **Eficiência × Eficácia × Efetividade** *(complemento padrão cobrado nas questões do PDF, pág. 93)*:
  - **Eficiência:** fazer certo, otimizando **uso de recursos** (custo, tempo).
  - **Eficácia:** **atingir os objetivos/resultados** planejados.
  - **Efetividade:** **impacto real** gerado para a organização, clientes e *stakeholders*.
- **Maturidade de Processo:** capacidade da organização de gerenciar processos de forma previsível e consistente — modelos clássicos citados no PDF: **`CMMI`** (*Capability Maturity Model Integration*) e **`BPMM`** (*Business Process Maturity Model*).

---

## 5. 🔄 Transformação de Processos *(PDF págs. 49–53 e 63–64)*

### A) Redesenho × Reengenharia *(Clássico de Prova!)*

| Critério | **Redesenho de Processos** | **Reengenharia de Processos (BPR)** |
| :--- | :--- | :--- |
| **Natureza da mudança** | **Incremental e evolutiva** | **Radical e disruptiva** (*"folha em branco"*) |
| **Relação com o atual** | **Parte do processo existente**, otimizando etapas | **Descarta o processo atual** e começa do zero |
| **Impacto / Risco** | Menor impacto e menor resistência cultural | Alto impacto, alto risco; busca saltos dramáticos em custo, qualidade e velocidade |

### B) Abordagens de Melhoria Contínua

| Abordagem | Origem / Foco Principal | Ferramentas / Ciclo |
| :--- | :--- | :--- |
| ***Lean*** | Toyota • **Eliminação de desperdícios** e atividades que não agregam valor | **`VSM`**, ***Kaizen***, Produção Puxada (*Pull*) |
| ***Six Sigma*** *(Seis Sigma)* | Motorola • **Redução de variação e defeitos** com base estatística | Ciclo **`DMAIC`** (*Definir, Medir, Analisar, Melhorar, Controlar*) |
| **`TQM`** *(Gestão da Qualidade Total)* | Melhoria contínua e incremental da qualidade em toda a organização | Ciclo **`PDCA`** (*Plan, Do, Check, Act*) |

---

## 6. 💻 Tecnologias de BPM *(PDF págs. 54–57 e 64)*

| Sigla / Tecnologia | Nome por Extenso | Para que serve *(literal do PDF)* |
| :---: | :--- | :--- |
| **`BPMS`** | *Business Process Management Suite* | **Suíte integrada para todo o ciclo de vida** do BPM (desenho → execução → monitoramento → otimização). |
| **`BPA`** | *Business Process Analysis* | Ferramentas focadas em **modelagem, análise, simulação** e identificação de gargalos *(fase pré-execução)*. |
| **`BAM`** | *Business Activity Monitoring* | **Monitoramento em tempo real** de processos e atividades durante a execução (*dashboards*, alertas). |
| **`BRMS`** | *Business Rules Management Systems* | Define e gerencia **regras de negócio separadas do código** da aplicação (agilidade para mudar decisões). |
| **`EA`** | *Enterprise Architecture* | Arquitetura Empresarial — visão holística de negócio, informação, aplicativos e tecnologia. |
| **`SOA`** | *Service-Oriented Architecture* | Arquitetura Orientada a Serviços — expõe funcionalidades como **serviços interoperáveis**. |
| **`EAI`** | *Enterprise Application Integration* | Integração de Aplicações Corporativas — conecta sistemas distintos e legados em toda a organização. |
| ***Repository*** | Repositório de Processos | Local centralizado para armazenar modelos, regras de negócio, metadados e artefatos de processo. |
| **Mineração de Processos** | *Process Mining* | Usa **logs de eventos** reais de sistemas de TI para descobrir o processo real e compará-lo ao modelo idealizado. |

---

## 7. 🚨 Raio-X FAPEC (Pegadinhas Clássicas do Tema)

1. **Inversão de `AS-IS` × `TO-BE`:** Dizer que o `AS-IS` projeta o estado futuro desejado ou que o `TO-BE` vem antes do mapeamento atual. *(Sempre: **`AS-IS` atual primeiro → `TO-BE` futuro depois**).*
2. **Automatizar antes de redesenhar:** Afirmar que *"automatizar um processo elimina automaticamente seus gargalos"* — **FALSO!** Automatizar processo ruim só acelera o erro (*redesenhe, depois automatize*).
3. **Troca de `Primário` × `Suporte` × `Gerenciamento`:** Chamar TI/RH de processo primário (são de **suporte** e invisíveis ao cliente) ou dizer que gerenciamento executa a operação finalística.
4. **Redesenho × Reengenharia:** Chamar mudança **incremental** no processo atual de *reengenharia* (ou chamar *reengenharia* de ajuste contínuo sem ruptura).
5. **Hierarquia invertida (`Diagrama × Mapa × Modelo` e `Medida × Métrica × KPI`):** Inverter o nível de detalhe (`Modelo` > `Mapa` > `Diagrama`) ou dizer que *medida* já é um *KPI* ligado a meta estratégica.

---

## 8. ✅ Questões-Modelo Resolvidas do PDF *(Estilo `A–E`)*

### Modelo 1 — Ciclo do BPM CBOK 4.0 *(FGV / TJ-RJ — 2026 — pág. 120)*
> De acordo com o CBOK 4.0, o ciclo de Gerenciamento de Processos de Negócio é composto por etapas que, a depender da demanda, podem ser suprimidas ou executadas individualmente. A avaliação de como os processos de negócio estão operando para, a partir do entendimento comum de seu estado atual, identificar possíveis melhorias para atender aos objetivos do negócio com efetividade ocorre no(a):
> **A)** análise de processos • **B)** desenho de processo • **C)** modelagem de processos • **D)** transformação de processos • **E)** gerenciamento do desempenho do processo.
- **Gabarito:** **A**. **Por quê:** Entender como o processo opera no **estado atual (`AS-IS`)** para identificar melhorias e gargalos é a definição literal da **Análise de Processos** (`B` projeta o estado futuro; `C` representa graficamente; `D` implementa mudanças; `E` monitora indicadores contínuos).

### Modelo 2 — Princípio do Desenho de Processos *(FGV / TJ-RJ — 2026 — pág. 121)*
> O princípio do desenho de processo que orienta que se estude o fluxograma `AS-IS` do processo, para determinar exatamente onde as atividades de agregação de valor são executadas, é o seguinte:
> **A)** reduza o tamanho do lote • **B)** redesenhe, depois automatize • **C)** providencie um único ponto de contato • **D)** capture a informação uma vez e compartilhe-a • **E)** desenhe em torno de atividades que agregam valor.
- **Gabarito:** **E**. **Por quê:** O enunciado pergunta qual princípio analisa o `AS-IS` para localizar onde ocorre a **agregação de valor** — é literalmente *"desenhe em torno de atividades que agregam valor"*.

### Modelo 3 — Objetivo do Modelo `AS-IS` *(FGV / DPE-RO — 2025 — pág. 126)*
> O principal objetivo de um modelo `AS-IS` na modelagem de processos de negócio é:
> **A)** monitorar continuamente o processo após melhorias • **B)** analisar os indicadores de desempenho • **C)** identificar falhas e ineficiências no processo atual • **D)** descrever o estado futuro desejado • **E)** implementar melhorias no processo.
- **Gabarito:** **C**. **Por quê:** `AS-IS` retrata o processo atual para expor gargalos, falhas e ineficiências antes de propor o `TO-BE` (`D`).

### Modelo 4 — Medição de Performance no CBOK 4.0 *(Instituto AOCP / MGI — 2024 — pág. 152)*
> De acordo com o BPM CBOK v. 4.0, o que significa exatamente a Medição de Performance do Processo?
> **B)** É o monitoramento formal e planejado do processo de execução e o acompanhamento dos resultados para determinar a efetividade e a eficiência do processo.
- **Gabarito:** **B**. **Por quê:** O CBOK v4.0 define medição de performance como o **monitoramento formal e planejado da execução** acompanhando resultados para medir **eficiência e efetividade** (as erradas restringem a "resultados finais" ou ignoram dados não mensurados).

---

## 9. 🎯 Roteiro Prático no PDF (`⚡ Estudo Reverso + Questões`)

1. **PDF Principal (`165 págs`):** [2 Análise de processos, desenho, desempenho, transformação e tecnologias de BPM.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Governan%C3%A7a%20de%20TI%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/2%20An%C3%A1lise%20de%20processos_%20desenho%20de%20processos_%20gerenciamento%20de%20desempenho%20de%20processos_%20transforma%C3%A7%C3%A3o%20de%20processos_%20tecnologias%20de....pdf)
2. **O que ler / pular:**
   - **Pule** a leitura linear das `págs. 3–56` (este Ramp-Up já cobre 100% da teoria). Use o **Resumo (`págs. 57–63`)** e o **Mapa Mental (`pág. 64`)** apenas se precisar de consulta visual rápida.
3. **Ataque Direto no Bloco 2:**
   - **Prioridade 1 (Assunto Novo — `10q`):** Resolva [[Dia-13-02.12-Gestao-de-Processos-BPM|📝 Caderno GTI-02 (10q inéditas A–E)]].
   - **Prioridade 2 (Revisão do Dia — `20q`):** Resolva [[Dia-13-02.12-Rev-R1-LP15-e-RLM01|🔁 Revisão R1 LP-15 (5q) + LP-17 (5q) + Lógica Proposicional RLM-01/02/03 (10q)]].
   - **Reforço extra (opcional):** Bateria `2.6 FGV` (`págs. 120–141`) e `2.8 Instituto AOCP` (`págs. 147–165`).

---

## 📊 Resultado da Prática de Questões (`02/12/2026` — Dia 13 Real)

- **Caderno:** [[Dia-13-02.12-Gestao-de-Processos-BPM|📝 Dia-13-02.12-Gestao-de-Processos-BPM]]
- **Placar (`Dia 0` — `02/12`):** **`9/10` (`90,0%`)** — acertos: `Q01–Q05`, `Q07–Q10`; erro único: **`Q06`** (`E` × Gabarito `B`).
- **Revisão `R1 (+7d)` (`10/12`):** **`9/10` (`90,0%`)** no caderno [[Dia-21-10.12-Rev-R1-GTI02|🔁 Dia-21-10.12-Rev-R1-GTI02]].
- **Revisão `R2 (+15d)` (`18/12` — ref. Dia 28):** **`10/10` (`100,0%` 🟢)** no caderno [[Dia-28-17.12-Rev-R2-GTI02|🔁 Dia-28-17.12-Rev-R2-GTI02]] *(gabarito completo em papel do analista, BPMN, `AS-IS`, reengenharia, gateways e ferramentas BPM)*.
- **Consolidado `GTI-02`:** **`28/30` (`93,3%` 🟢)** *(ou `19/20 = 95,0%` no painel)*.
- **Ponto de Revisão (`Q06` — `V/F` de Indicadores):**
  1. **Eficiência × Eficácia × Efetividade:** *Eficiência* mede **uso de recursos**; *Eficácia* mede **atingimento de objetivos** (independentemente dos recursos); *Efetividade* mede o **impacto real**.
  2. **Construção de indicadores:** Todo `KPI` eficaz precisa de fórmula bem definida, relevância e **metas claras** (sem meta não há parâmetro de desempenho!).
