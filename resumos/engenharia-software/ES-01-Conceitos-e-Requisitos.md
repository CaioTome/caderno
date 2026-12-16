# 🚀 Ramp-Up & Guia de Decorebas — Dia 11 (`30/11/2026`)
## 💻 Engenharia de Software (ES): Aula 01 — Conceitos, Técnicas de Coleta de Dados / Reunião e Engenharia de Requisitos

> **🔗 Navegação Rápida:** [[Dia-11-30.11-Eng-Software-Requisitos|📝 Caderno de Questões (Dia 11)]] • [[Dia-18-07.12-Rev-R1-ES01|🔁 Revisão R1 (Dia 18)]] • [[Dia-25-14.12-Rev-R2-ES01|🔁 Revisão R2 (Dia 25)]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> **🎯 Foco Estratégico (`TIER S` — Base de Engenharia de Software):** O PDF principal tem **308 páginas**, mas **apenas 39 páginas são teoria** (`págs. 4–42`) e **21 páginas são o Resumo Oficial do PDF** (`págs. 43–63`). Todo o restante (`págs. 64–308`, ou **79,5% do arquivo**) são **questões comentadas**: *Questões Comentadas Gerais (`págs. 64–172`), CEBRASPE (`págs. 173–216`), CESGRANRIO (`págs. 217–220`), FCC (`págs. 221–226`), FGV (`págs. 227–251`), FUNDATEC (`págs. 252–266`), Multibancas (`págs. 267–290`), QUADRIX (`págs. 291–293`) e VUNESP (`págs. 294–308`)*.  
> **Auditoria de Bancas:** **0 questões da Fundação de Apoio à Pesquisa, ao Ensino e à Cultura (FAPEC)** no material, mas forte presença de **FCC, VUNESP, FGV, FUNDATEC e CESGRANRIO (`A–E`)**, com cobrança idêntica à **Comissão Docente FACOM/UFMS** (taxonomias literais de **Ian Sommerville** e **Roger Pressman**).  
> **Modo de Estudo:** **`⚡ Estudo Reverso (Fast-Track Engenheiro de Software)`** — **proibido ler da página 1!** Leia este Ramp-Up (`15 min`) e ataque direto o caderno [[Dia-11-30.11-Eng-Software-Requisitos|📝 Caderno ES-01 (10q FAPEC)]] + baterias `FCC / VUNESP / FGV` do PDF.

---

## ⚠️ Alerta Crítico: Edital × PDF do Curso

- **Título da Aula / Edital:** *"Conceitos de Engenharia de Software: técnicas de coleta de dados; técnicas de reunião; engenharia de requisitos..."*.
- **O que está de fato no PDF:** As **308 páginas tratam exclusivamente de Engenharia de Requisitos** (com base em **Ian Sommerville** e **Roger Pressman**), cobrindo as **técnicas de coleta de dados e de reunião** dentro da fase de **Elicitação** (*Entrevistas, Questionários, Workshop de Requisitos, Joint Application Design — JAD, Brainstorming, Grupo Focal, Etnografia*). Modelos gerais de ciclo de vida (*Cascata, Espiral, Incremental, Ágil*) aparecem em **Scrum (Aula 07)** e **Qualidade (Aula 02)**, não aqui.
- **Armadilha do Engenheiro de Software (Experiência × Prova):** Na indústria, requisitos são tratados de forma informal em cards do Jira/Backlog; na **FAPEC/FACOM**, a prova cobra a **taxonomia acadêmica literal** (ex.: *Interoperabilidade* é Requisito **Externo**, não de Produto; *Estudo de Viabilidade* gera recomendação **go/no-go**; *Verificação* ≠ *Validação*).

---

## 1. 🧱 Conceitos Básicos & Hierarquia Ágil *(PDF págs. 4–5, 43 e 57; Mapa Mental)*

- **Requisito:** Condição, capacidade, restrição, comportamento ou atributo de qualidade indispensável que um sistema deve possuir para satisfazer um contrato, norma, necessidade dos usuários ou objetivo do negócio.
- **Engenharia de Requisitos:** Abordagem sistemática, disciplinada e organizada para **formular, levantar, analisar, documentar, validar e gerenciar** requisitos ao longo do ciclo de vida do software *(50% dos defeitos de software têm origem na especificação — Miranda)*.

| Conceito Ágil | Definição Literal para Prova | Regra / Estrutura Clássica |
| :--- | :--- | :--- |
| **Épico (*Epic*)** | Grande conjunto de funcionalidades que **não** pode ser entregue em uma única iteração. | É decomposto em *Features* e Histórias de Usuário menores. |
| **Funcionalidade (*Feature*)** | Capacidade específica do sistema que entrega valor mensurável ao negócio. | Nível intermediário entre **Épicos** e **Histórias de Usuário**. |
| **História de Usuário (*User Story*)** | Descrição curta e simples de uma necessidade do ponto de vista do usuário final. | **Formato:** *"Como `[tipo de usuário]`, eu quero `[objetivo/funcionalidade]` para `[benefício/razão]`."* |
| **Os Três C's (*3 C's* — XP)** | Estrutura essencial de uma História de Usuário *(PDF pág. 57)*. | **1. Cartão (*Card*):** lembrete escrito conciso.<br>**2. Conversação (*Conversation*):** diálogo contínuo equipe × *stakeholders* para esclarecer detalhes.<br>**3. Confirmação (*Confirmation*):** **critérios de aceitação** testáveis que definem quando a história está pronta. |

---

## 2. 🏷️ As 5 Classificações Clássicas de Requisitos *(PDF págs. 6–22 e 44–50)*

### A) Classificação Mais Cobrada: Quanto à Funcionalidade *(Campeã Absoluta em Provas!)*

| Tipo | O que define | Exemplos Clássicos de Prova | Pegadinha Clássica |
| :--- | :--- | :--- | :--- |
| **Requisito Funcional (RF)** | **O QUE** o sistema deve fazer: serviços, funções, cálculos, regras de negócio, reações a entradas e comportamentos que **não** deve executar. | Cadastrar usuário; autenticar via login e senha; calcular alíquota de 15%; emitir relatório em PDF/CSV; calcular velocidade `v(t) = v₀ + at`. | **"O que o sistema NÃO pode fazer"** em termos de regra funcional (ex.: impedir exclusão de pedido pago) ainda é **RF**! *(VUNESP 2023)*. |
| **Requisito Não Funcional (RNF)** | **COMO** o sistema deve operar: restrições globais, atributos de qualidade, limites de tempo/espaço, padrões, normas e tecnologias de desenvolvimento. | Tempo de resposta `< 2s`; disponibilidade `99,5%` (Acordo de Nível de Serviço — **SLA** `24×7`); rodar em Windows/Linux; cumprir a **Lei Geral de Proteção de Dados (LGPD)**; usar linguagem Java/C#. | RNF afeta a **arquitetura inteira**; se não for atendido, pode inviabilizar o sistema. **Tempo de resposta, escalabilidade, portabilidade, segurança e backup são RNF!** |
| **Requisito de Domínio** | Derivado diretamente da **área de aplicação/negócio** (leis setoriais, fórmulas físicas/contábeis, normas do setor). | Seguir normas do Banco Central; calcular tributo fiscal específico; regra de controle ferroviário. | Pode ser **RF ou RNF**! Usa terminologia própria da área de negócio *(não confundir com RNF organizacional)*. |

---

### B) Subclassificação dos Requisitos Não Funcionais Quanto à Origem *(Sommerville — PDF págs. 14–16 e 48–50)*

| Categoria | Origem | Subtipos Literais *(Decoreba de Banca!)* | Pegadinha Famosa |
| :--- | :--- | :--- | :--- |
| **1. Requisitos de Produto** | Especificam/restringem o **comportamento em execução** do software. | **Usabilidade**, **Eficiência** (*Desempenho* + *Espaço*), **Confiabilidade / Dependabilidade** *(ex.: Tempo Médio Entre Falhas — MTTF)*, **Portabilidade** e **Proteção**. | **Interoperabilidade NÃO é de Produto!** *(É Externo!)*. Segurança também costuma cair como Externo/Organizacional dependendo da fonte. |
| **2. Requisitos Organizacionais** | Derivados de **políticas e procedimentos internos** da organização cliente ou desenvolvedora. | **Ambientais** *(hardware/software/ambiente físico)*, **Operacionais** *(rotina de backup, operação diária)* e de **Desenvolvimento / Implementação** *(linguagem Java/C#, Git, método ágil)*. | Não confunda **Ambientais/Operacionais** com Externos: para Sommerville, eles são **Organizacionais**! |
| **3. Requisitos Externos** | Impostos por **fatores externos** ao sistema e ao processo de desenvolvimento. | **Reguladores** *(ex.: Banco Central, Anvisa)*, **Éticos** *(privacidade)*, **Legais** *(LGPD, Marco Civil)*, **Contábeis** e **Interoperabilidade** *(padrões de integração com sistemas externos)*. | **Interoperabilidade** depende de padronizações fora do controle da organização → **Requisito Externo**! |

---

### C) Demais Classificações *(Abstração, Qualidade/QFD e Evolução — PDF págs. 6–9 e 44–46)*

| Eixo | Categorias | Regra Rápida |
| :--- | :--- | :--- |
| **Abstração** | **Requisitos de Usuário** *(alta abstração, linguagem natural + diagramas, para leigos/clientes)* × **Requisitos de Sistema** *(baixa abstração, precisão técnica, contrato p/ equipe técnica)* | *Abstração = subtração de detalhes.* Ambos podem ser RF ou RNF. |
| **Qualidade** *(Desdobramento da Função Qualidade — **QFD**)* | **Normais** *(explicitamente pedidos em reunião)* • **Esperados** *(implícitos/óbvios; ausência gera enorme insatisfação)* • **Fascinantes** *(inesperados; superam expectativas e encantam)* | Clientes raramente mencionam requisitos **Esperados** (ex.: sistema não travar) — mas reclamam se faltarem! |
| **Evolução** | **Permanentes / Estáveis** *(ligados à atividade central e ao modelo de domínio)* × **Voláteis / Instáveis** *(mutáveis, emergentes, consequentes ou de compatibilidade)* | Voláteis mudam por alteração legal, tecnológica ou aprendizado do usuário durante o uso. |

---

## 3. 🔄 Processo de Engenharia de Requisitos: Sommerville × Pressman *(PDF págs. 23–36 e 50–53)*

```
SOMMERVILLE (Mais cobrado — 4 ou 5 fases):
[1. Estudo de Viabilidade] ──(go/no-go)──► [2. Elicitação e Análise] ──► [3. Especificação] ──► [4. Validação]
                                ▲                                                                      │
                                └────────────── [5. Gerenciamento de Requisitos (contínuo)] ───────────┘

PRESSMAN (7 atividades):
Concepção ──► Levantamento ──► Elaboração ──► Negociação ──► Especificação ──► Validação ──► Gestão
```

- **Estudo de Viabilidade (*Feasibility Study* — PDF pág. 53):** Avaliação rápida e barata na fase inicial para decidir **prosseguir ou não (*go/no-go*)**. Responde a 3 perguntas: contribui para os objetivos? é implementável no orçamento/prazo com a tecnologia atual? pode ser integrado a outros sistemas? Produz o **Relatório de Viabilidade**.
- **Atividades da Elicitação e Análise (4 passos — PDF pág. 54):** `1. Obtenção/Descoberta` *(campeã em provas!)* → `2. Classificação e Organização` → `3. Priorização e Negociação` *(resolver conflitos entre stakeholders)* → `4. Documentação`.
- **Especificação de Requisitos (*Software Requirements Specification — SRS*):** Traduz o que foi elicitado em **documento formal / contrato** entre cliente e equipe, contendo requisitos de usuário e de sistema. *Atenção:* especificar **não** valida se os requisitos estão certos — apenas os escreve!

---

## 4. 🎙️ Técnicas de Elicitação, Coleta de Dados e Reunião *(PDF págs. 38–43 e 58–60)*

| Técnica | Como Funciona | Quando Usar / Pegadinha de Banca |
| :--- | :--- | :--- |
| **Entrevistas** | Perguntas diretas aos *stakeholders* *(Abertas = sem roteiro rígido; Fechadas = roteiro predefinido; Mistas = combinação mais eficaz na prática)*. | **Estruturas formais** *(Mapa Mental)*: **Pirâmide** *(específico → geral)*, **Funil** *(geral → específico)* e **Diamante** *(específico → geral → específico)*. |
| **Etnografia** | **Imersão e observação direta** do analista no ambiente real de trabalho dos usuários *(observa e anota tarefas do dia a dia)*. | Descobre **requisitos sociais, organizacionais e implícitos** que usuários não verbalizam em entrevistas *(ex.: consulta a planilha paralela)*. Limitação: não captura sozinha todos os requisitos e exige cuidado para não alterar o comportamento observado. |
| **Questionários** | Formulários padronizados distribuídos a um **grande número de participantes**. | **Baixo custo e coleta rápida**, mas **pouca interação e aprofundamento**. |
| **Workshop de Requisitos** | Reunião **estruturada e intensiva** reunindo usuários, analistas e *stakeholders* para discutir, negociar e refinar requisitos. | Forte caráter colaborativo; costuma usar *brainstorming*, cenários e dinâmicas de grupo para resolver conflitos. |
| **JAD (*Joint Application Design*)** | Sessões intensivas e estruturadas com usuários, gestores e desenvolvedores conduzidas por um **facilitador**. | Semelhante a workshops; busca **acelerar decisões**, reduzir ambiguidades e alinhar negócio × TI. |
| **Brainstorming** | Reunião dinâmica de geração livre de ideias em grupo sem julgamento inicial. | Excelente para explorar possibilidades e requisitos inovadores no início. |
| **Grupo Focal (*Focus Group*)** | Discussão conduzida por um **moderador** com um **pequeno grupo** de *stakeholders*. | Explora **opiniões, percepções e expectativas subjetivas** sobre o sistema. |
| **Prototipação** | Criação rápida de modelo inicial/executável para feedback dos usuários. | **Quanto ao ciclo de vida:** **Descartável** *(joga fora após validar requisitos)* ou **Evolutivo** *(refinado até virar o sistema final)*. *(Horizontal/Vertical = abrangência; Alta/Baixa fidelidade = detalhamento.)* |
| **Cenários & Casos de Uso** | Exemplos reais de interação passo a passo (*ator, pré-condição, fluxo normal, fluxos alternativos e pós-condição*). | Ausência de cenários alternativos e exceções compromete a **rastreabilidade** *(FGV 2025)*. |
| **Outras Técnicas do PDF *(págs. 58–60)*** | • **Leitura de Documentos:** normas, contratos e manuais *(bom p/ legados, risco de desatualização)*.<br>• **Arqueologia de Sistemas:** análise de código-fonte, BD e telas de sistema legado sem documentação.<br>• **Análise de Protocolos:** usuário executa tarefa **verbalizando** pensamentos (*think-aloud*).<br>• **Aprendizado (*Apprenticing*):** analista acompanha usuário **como aprendiz** na rotina real.<br>• **Encenação (*Role Playing*):** simulação dramática de papéis/situações de uso.<br>• **VORD (*Viewpoint-Oriented Requirements Definition*):** organiza requisitos pelas diferentes **perspectivas/pontos de vista**.<br>• **Card Sorting:** usuários agrupam cartões para estruturar **menus, navegação e arquitetura de informação**.<br>• **Reúso / Storytelling / Analogia-Metáfora / Análise de Domínio.** | Fique atento à diferença: **Etnografia** = observação imersiva silenciosa do trabalho real; **Apprenticing** = analista atua como aprendiz; **Análise de Protocolos** = usuário executa e **verbaliza** em voz alta! |

---

## 5. ✅ Validação, Verificação e Rastreabilidade *(PDF págs. 61–63 e Mapa Mental)*

### A) Validação × Verificação *(Clássico de Prova!)*
- **Validação de Requisitos:** Responde *"Estamos construindo o produto **certo**?"* — focada no **cliente/stakeholder**, garante que os requisitos atendem às reais necessidades do usuário *(técnicas: Revisão de Requisitos, Prototipação, Geração de Casos de Teste / Critérios de Aceitação)*.
- **Verificação:** Responde *"Estamos construindo o produto **corretamente**?"* — checa clareza, padrões e consistência interna da especificação.

### B) Os 5 Tipos de Verificação / Atributos de Qualidade *(Sommerville — PDF págs. 61 e 63)*

| Verificação / Atributo | O que checa exatamente |
| :--- | :--- |
| **Validade** | Se as funções especificadas refletem o que os **usuários/stakeholders realmente precisam** (e se exigem funções adicionais). |
| **Consistência** | Se **não existem conflitos ou contradições** entre requisitos (ex.: duas restrições incompatíveis para a mesma função). |
| **Completeza (Completude)** | Se **todas** as funções desejadas e restrições estão contempladas na especificação. |
| **Realismo** | Se os requisitos são **implementáveis** considerando **tecnologia existente, orçamento e prazo** *(caiu em prova recentemente!)*. |
| **Facilidade de Verificação (Verificabilidade)** | Se o requisito foi escrito de forma **mensurável/testável** (capaz de gerar casos de teste objetivos). |
| *Outros atributos (pág. 61):* | **Compreensibilidade** (sem ambiguidade), **Rastreabilidade** (origem identificada), **Adaptabilidade** (mudar sem efeitos colaterais) e **Conformidade com Normas**. |

- **Técnicas de Revisão Técnica *(Mapa Mental)*:** **Comentários** (informal), **Walkthrough** (**2 etapas**, leitura guiada em grupo) e **Inspeção** (**5 etapas**, formal com papéis definidos e checklist).

### C) Gerenciamento & Rastreabilidade *(PDF pág. 53 e Mapa Mental)*
- **Gerenciamento de Requisitos:** Processo contínuo que envolve todas as fases para identificar, controlar versões, avaliar impacto/custo de mudanças e rastrear requisitos *(Pressman: formalização essencial em **grandes projetos**; em pequenos projetos pode ser simplificada/dispensável)*.
- **Matriz de Rastreabilidade:** Liga cada requisito à sua **origem**, a outros requisitos, ao projeto e aos **casos de teste** *(garante que nada pedido fique sem teste — FCC 2025)*.
- **Direções e Tipos *(Mapa Mental)*:**
  - **Horizontal:** entre versões/variações **na mesma fase**.
  - **Vertical:** entre requisitos e artefatos **ao longo do ciclo de vida** *(código, casos de teste)*.
  - **`Forward-to` / `Forward-from`** *(frente: requisito → artefatos/testes)* e **`Backward-to` / `Backward-from`** *(trás: requisito/artefato → origem/fonte)*.

---

## 6. 🎯 Raio-X FAPEC (5 Pegadinhas Clássicas do Tema)

1. **Troca entre RF e RNF:** Classificar *tempo de resposta*, *disponibilidade (SLA)*, *criptografia*, *backup diário* ou *conformidade com LGPD* como **Requisito Funcional**. **Regra seca:** se mede **qualidade, restrição global, plataforma, norma ou desempenho**, é **RNF**!
2. **Interoperabilidade e Ambientais na Origem (Sommerville):** Marcar *Interoperabilidade* como Requisito de **Produto** (é **Externo**!) ou *Operacionais/Ambientais* como **Externos** (são **Organizacionais**!).
3. **Troca de Técnicas de Elicitação:** Confundir **Etnografia** *(imersão/observação no ambiente real)* com **Entrevista** *(perguntas)*, **Estudo de Caso/Cenário** *(fluxos de uso)* ou **Card Sorting** *(agrupamento para menus/arquitetura da informação)*.
4. **Inversão nas Verificações de Validação:** Trocar **Consistência** *(sem contradições)* por **Completeza** *(todas as funções/restrições)* ou **Realismo** *(tecnologia + orçamento + prazo)*.
5. **Restrições Absolutistas ("exclusivamente / nunca"):** Afirmar que RF *"não se aplica a sistemas orientados a objetos ou equipes pequenas"* ou que RNF *"não abrange restrições ao processo de desenvolvimento"*.

---

## 7. ✅ Questões-Modelo Resolvidas do PDF

### Modelo 1 — Classificação RF × RNF *(FCC / SEFAZ-AP — 2022 — Págs. 224–225)*
> Considere as seguintes especificações de requisitos de software:  
> `I.` O sistema deve calcular a dívida do contribuinte aplicando a alíquota de 15% quando o lucro ultrapassar o teto de contribuição.  
> `II.` O tempo de resposta da consulta à dívida ativa da empresa não deve ultrapassar os 13 ms em situações normais de processamento.  
> `III.` O SLA (Acordo de Nível de Serviço) com o contribuinte consulente deve prever jornada de 24 horas/dia × 7 dias por semana.  
> `IV.` A tela de consulta à dívida ativa só pode ser acessada mediante login e senha corretos correspondentes àqueles designados ao CNPJ do contribuinte consulente.  
> Esses requisitos são, correta e respectivamente, dos tipos:  
> **A)** funcional, não funcional, não funcional e funcional.  
> **B)** funcional, técnico, de sistema e não funcional.  
> **C)** não funcional, não funcional, técnico e de sistema.  
> **D)** não funcional, de usuário, técnico e funcional.  
> **E)** funcional, técnico, de usuário e não funcional.

- **Gabarito: `A`** — `I` é cálculo/regra de negócio (**RF**); `II` é tempo de resposta = desempenho (**RNF**); `III` é SLA `24×7` = disponibilidade (**RNF**); `IV` é funcionalidade de autenticação por login/senha (**RF**).
- **Pegadinha:** *"técnico"* e *"de sistema"* são misturados nas alternativas B–E para confundir eixos diferentes de classificação.

---

### Modelo 2 — Subclassificação dos RNF por Origem *(VUNESP / UFABC — 2023 — Pág. 299)*
> Considerando os requisitos não funcionais, há uma classificação que os divide nas categorias de produto, organizacionais e externos, sendo certo que requisitos:  
> **A)** operacionais inserem-se na categoria de requisitos de produto.  
> **B)** legais inserem-se na categoria de requisitos organizacionais.  
> **C)** ambientais inserem-se na categoria de requisitos externos.  
> **D)** de eficiência inserem-se na categoria de requisitos de produto.  
> **E)** éticos inserem-se na categoria de requisitos de produto.

- **Gabarito: `D`** — **Eficiência** (desempenho + espaço) compõe os Requisitos de **Produto**.
- **Por que as outras erram:** Operacionais e Ambientais = **Organizacionais**; Legais e Éticos = **Externos**.

---

### Modelo 3 — Validação, Elicitação Ativa e Priorização *(FGV / ALETO — 2024 — Pág. 232)*
> Sobre Engenharia de Requisitos, analise as afirmativas a seguir.  
> `I.` A validação de requisitos é um processo que visa assegurar que os requisitos atendem às necessidades e expectativas dos stakeholders.  
> `II.` As técnicas de elicitação de requisitos, como brainstorming, entrevistas e prototipagem, são utilizadas para coletar requisitos de forma passiva, sem interação com os stakeholders.  
> `III.` A priorização de requisitos ajuda a definir a ordem de importância para o projeto.  
> Está correto o que se afirma em: **A)** II, apenas. | **B)** I e III, apenas. | **C)** II e III, apenas. | **D)** I e II, apenas. | **E)** I, II e III.

- **Gabarito: `B`** — `I` e `III` corretas. `II` erra porque *brainstorming*, entrevistas e prototipagem exigem **interação ativa** com os *stakeholders*.

---

### Modelo 4 — Boas Práticas de Validação vs. Análise/Especificação *(CESGRANRIO / IPEA — 2024 — Pág. 218)*
> A engenharia de requisitos pode ser dividida em gerenciamento de requisitos e desenvolvimento de requisitos, e este, por sua vez, pode ser subdividido em elicitação, análise, especificação e validação. Uma das boas práticas associadas à **validação de requisitos** é:  
> **A)** priorizar os requisitos.  
> **B)** registrar as regras de negócio.  
> **C)** alocar requisitos aos subsistemas.  
> **D)** definir critérios de aceitação do produto.  
> **E)** especificar os atributos de qualidade do produto.

- **Gabarito: `D`** — **Definir critérios de aceitação** permite verificar/validar se os requisitos atendem ao que foi pedido. *(Priorizar e alocar aos subsistemas = Análise; registrar regras e especificar atributos = Elicitação/Especificação.)*

---

## 8. 🧭 Roteiro Prático no PDF (`⚡ Estudo Reverso`)

1. **PDF Principal (308 págs.):** [1 Conceitos de Engenharia de Software...pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/1%20Conceitos%20de%20Engenharia%20de%20Software_%20t%C3%A9cnicas%20de%20coleta%20de%20dados_%20t%C3%A9cnicas%20de%20reuni%C3%A3o_%20engenharia%20de%20requisitos.%20Engenharia%20de%20R....pdf)
2. **Mapa Mental (8 slides, 5 min):** [1.1 Mapa Mental — Engenharia de Requisitos.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/Conceitos%20de%20Engenharia%20de%20Software_%20t%C3%A9cnicas%20de%20coleta%20de%20dados_%20t%C3%A9cnicas%20de%20reuni%C3%A3o_%20engenharia%20de%20requisitos.%20Engenharia%20de%20Requisi.../1.1%20Engenharia%20de%20Requisitos%20-%20Apresenta%C3%A7%C3%A3o%20-%20Mapa%20Mental%20-%20Tecnologia%20da%20Informa%C3%A7%C3%A3o%20-%20Diego%20Carvalho%20-%20Engenharia%20de%20Requisitos.pdf)
3. **O que ler / pular no PDF:**
   - **Pule** as págs. `4–42` (teoria longa) nesta primeira passada; consulte apenas se errar alguma questão nas tabelas de técnicas ou verificações.
   - **Leia rápido (se quiser reforçar):** Resumo Oficial do PDF nas **págs. `43–63`** (especialmente quadros de técnicas nas **págs. `58–60`** e verificações na **pág. `63`**).
4. **Ordem de Ataque às Questões (Meta: `25 a 35 questões`):**
   1. **Caderno FAPEC `A–E` (10q):** [[Dia-11-30.11-Eng-Software-Requisitos|📝 Dia-11-30.11-Eng-Software-Requisitos]] *(prioridade máxima)*
   2. **Baterias `A–E` extras no PDF:** `1.9 FCC` (`págs. 222–226`), `1.10 FGV` (`págs. 227–251`), `1.11 FUNDATEC` (`págs. 252–266`) e `1.14 VUNESP` (`págs. 294–307`) — pulando questões já vistas no caderno.
   3. **Bateria `1.7 CEBRASPE` (`págs. 173–216`):** resolver 10–15 itens em modo *Flashcard de Velocidade* (caçando troca de *RF×RNF*, *Produto×Externo* e *Validação×Verificação*).

---

## 📊 Resultado da Prática de Questões (`30/11`, `07/12` e `15/12/2026`)

- **Estreia (`30/11` — Dia 11):** **`10/10` (`100,0%`)** no caderno [[Dia-11-30.11-Eng-Software-Requisitos|📝 Dia-11-30.11-Eng-Software-Requisitos]].
- **Revisão `R1 (+7d)` (`07/12` — Dia 18):** **`7/10` (`70,0%`)** no caderno [[Dia-18-07.12-Rev-R1-ES01|🔁 Dia-18-07.12-Rev-R1-ES01]] *(acertos: Q01, Q03, Q04, Q07–Q10; erros: **Q02**, **Q05** [contestada], **Q06**)*.
- **Revisão `R2 (+15d)` (`15/12` — Dia 25/26):** **`10/10` (`100,0%`)** no caderno [[Dia-25-14.12-Rev-R2-ES01|🔁 Dia-25-14.12-Rev-R2-ES01]] *(corrigido em `16/12/2026`)*.
- **Consolidado `ES-01`:** **`27/30` (`90,0%`)** 🟢.
- **Cobertura consolidada:** RF × RNF, Origem dos RNF (Produto/Organizacionais/Externos), Métricas de Confiabilidade, Estudo de Viabilidade, Tarefas da Eng. de Requisitos, Entrevistas, Etnografia, Prototipação, Verificação de Completeza, Critérios de Aceitação, *Walkthrough*/Inspeção, Gerenciamento de Requisitos, MVP, *Brainstorm*, Negociação/*Trade-offs* e Dificuldades na Elicitação.

### 📌 Pontos para Próximas Revisões (`R2 +15d` em `15/12`)
1. **Rastreabilidade em Casos de Uso (`Q02`):** A ausência de **cenários alternativos e exceções** compromete principalmente a rastreabilidade completa entre requisitos, fluxos tratados e testes.
2. **Validação × Stakeholders (`Q05`):** Na teoria formal (Sommerville, págs. 30, 61 e 63) e nas bancas FGV/FAPEC, a **validação** assegura que os requisitos atendam às necessidades e expectativas dos ***stakeholders*** como um todo — conceito mais amplo que inclui os usuários finais, clientes, patrocinadores e órgãos reguladores.
3. ***Card Sorting* (`Q06`):** Técnica rápida e de baixo custo (presencial ou remota, qualitativa + quantitativa) na qual usuários agrupam cartões para **estruturar informações/categorias** (menus e arquitetura da informação).
4. **Subtópicos restantes:** Reforçar **Hierarquia Ágil (`3 C's`)**, **QFD (*Normais × Esperados × Fascinantes*)**, ***JAD / VORD / Análise de Protocolos / Apprenticing*** e **Rastreabilidade Horizontal × Vertical**.
