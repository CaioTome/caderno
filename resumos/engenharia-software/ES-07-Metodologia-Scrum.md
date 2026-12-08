# 🚀 Ramp-Up & Guia de Decorebas — Dia 15 Real (04/12/2026) | Cronograma: Dia 18 (`07/12/2026`)
## 💻 Engenharia de Software: Aula 07 — Metodologia Scrum (Scrum Guide 2020 × 2017)

> **🔗 Navegação Rápida:** [[Dia-15-04.12-Metodologia-Scrum|📝 Caderno de Questões (Dia 15)]] • [[Dia-22-11.12-Rev-R1-ES07|🔁 Revisão R1 (Dia 22)]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PLANO_REVISAO|🔁 Plano de Revisão]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> **🎯 Foco Estratégico (`TIER S` — Altíssima Incidência):** O PDF principal tem **283 páginas** divididas em: **Teoria (`págs. 4–76`)** — *7.2 Teoria (`págs. 4–10`); 7.3 Pilares Fundamentais (`págs. 11–15`); 7.4 Valores (`págs. 16–17`); 7.5 Papéis (`págs. 18–36`); 7.6 Artefatos (`págs. 37–55`); 7.7 Eventos (`págs. 56–76`)* —, **Resumo Oficial do PDF (`págs. 77–88`)** e **Questões Comentadas (`págs. 89–283`)** de **CEBRASPE, CESGRANRIO, FCC, FGV, FUNDATEC, Multibancas (com 2 questões REAIS da FAPEC/UFMS!), QUADRIX e VUNESP**.  
> **Auditoria de Bancas no PDF:** **2 questões REAIS da FAPEC/UFMS (`2018`, págs. 260–261)** + **3 questões FGV/TJ-MS (`2024`, págs. 181–182)** + baterias completas de FCC (`2023–2026`) e FGV (`2024–2026`).  
> **Modo de Estudo:** `⚡ Estudo Reverso (Fast-Track Eng. Software)` — como Engenheiro de Software você já domina Scrum na prática! **Não leia as 76 páginas de teoria**: fixe a **literalidade exata do Scrum Guide 2020** (especialmente a matriz **3 Artefatos × 3 Compromissos**, **Timeboxes**, **mudanças 2017 → 2020** e **quem faz o quê**) e ataque o caderno [[Dia-15-04.12-Metodologia-Scrum|Dia-15-04.12-Metodologia-Scrum.md]].

---

## ⚠️ Alerta Crítico: Scrum Guide 2017 × Scrum Guide 2020 *(FAPEC/FACOM cobra ambos!)*

| Ponto de Mudança | **Scrum Guide 2017** *(provas antigas, ex.: FAPEC 2018)* | **Scrum Guide 2020** *(teoria do PDF + provas 2022–2026)* |
| :--- | :--- | :--- |
| **Base Teórica** | Empirismo apenas | **Empirismo + *Lean Thinking*** *(Pensamento Enxuto)* |
| **Nomenclatura dos Papéis** | *Product Owner* (PO), *Scrum Master* (SM) e **Time de Desenvolvimento** (*Development Team*) | **1 *Scrum Team*** (sem subtimes/hierarquia) com 3 **responsabilidades** (*accountabilities*): *Product Owner*, *Scrum Master* e ***Developers*** |
| **Autonomia do Time** | **Auto-organizável** (*Self-organizing*) | **Autogerenciável** (*Self-managing* — decide internamente **quem faz o quê, quando e como**) |
| **Tamanho do Time** | `3 a 9` no Time de Desenvolvimento *(fora PO e SM)* | **Tipicamente `10` ou menos pessoas** no *Scrum Team* inteiro *(incluindo PO e SM)* |
| **Compromissos dos Artefatos** | Não havia a estrutura formal de "3 compromissos" | **Todo artefato tem 1 compromisso oficial:**<br>• *Product Backlog* → **Meta do Produto (*Product Goal*)**<br>• *Sprint Backlog* → **Meta da Sprint (*Sprint Goal*)**<br>• *Incremento* → **Definição de Pronto (*Definition of Done — DoD*)** |
| **3 Perguntas da *Daily Scrum*** | Obrigatórias (*o que fiz ontem, o que farei hoje, impedimentos*) | **Removidas como obrigatórias!** Os *Developers* escolhem qualquer estrutura focada no progresso rumo à *Sprint Goal*. |
| **3 Tópicos da *Sprint Planning*** | Apenas *O quê* e *Como* | Adicionado o **Tópico 1: *Por quê* esta Sprint é valiosa?** (*Sprint Goal*) + *O quê* + *Como*. |
| **Liderança do *Scrum Master*** | Líder servidor (*Servant-leader*) | **Verdadeiro líder que serve** (*True leader who serves*) |

---

## 1. 🏛️ Fundamentos, 3 Pilares e 5 Valores do Scrum *(Págs. 4–17)*

- **O que é Scrum:** *framework* leve (não é metodologia prescritiva rígida!) que ajuda pessoas, times e organizações a gerar valor por meio de soluções adaptativas para **problemas complexos**, com abordagem **iterativa e incremental**.
- **2 Bases Teóricas (Guia 2020):** **Empirismo** *(conhecimento vem da experiência e tomada de decisão com base no que é observado)* + ***Lean Thinking*** *(reduz desperdício e foca no essencial — ⚠️ nunca "Six Sigma"!)*.
- **Os 3 Pilares do Empirismo (`T-I-A`):**
  1. **Transparência:** processo e trabalho emergente visíveis a quem executa e a quem recebe *(habilita a inspeção)*.
  2. **Inspeção:** artefatos e progresso rumo às metas inspecionados com frequência para detectar variações indesejáveis *(habilita a adaptação)*.
  3. **Adaptação:** ajustar o processo ou material assim que algum aspecto desviar dos limites aceitáveis.
- **Os 5 Valores do Scrum (`C-F-A-R-C` — *"Co-Fo-Ab-Res-Cor"*):**
  - **C**omprometimento (*Commitment*), **F**oco (*Focus*), **A**bertura (*Openness*), **R**espeito (*Respect*) e **C**oragem (*Courage*).
  - *(⚠️ Pegadinha clássica: **Transparência** é **PILAR**, não valor! **Comprometimento** é **VALOR**, não pilar!)*

---

## 2. 👥 O *Scrum Team* e as 3 Responsabilidades (*Accountabilities*) *(Págs. 18–36)*

- **Unidade fundamental:** 1 *Scrum Team* pequeno (**`≤ 10` pessoas**), **multifuncional** (*cross-functional*), **autogerenciável** (*self-managing*), **sem subtimes nem hierarquias** *(PO não é chefe de ninguém!)*.

| Papel / Responsabilidade | O que FAZ (Literalidade do Guia) | Pegadinhas Clássicas de Prova |
| :--- | :--- | :--- |
| ***Product Owner* (PO)** | • Maximiza o **valor do produto**.<br>• Gerencia efetivamente o ***Product Backlog*** (criar/comunicar *Product Goal* e itens, ordenar, garantir transparência/visibilidade).<br>• É **UMA única pessoa** *(nunca um comitê!)*.<br>• **Pode delegar** tarefas a outros, mas **permanece responsável** (*accountable*).<br>• É o **ÚNICO** com autoridade para **cancelar uma Sprint** *(caso a Meta da Sprint se torne obsoleta)*. | • Dizer que PO é um comitê ❌<br>• Dizer que SM ou *Developers* cancelam a Sprint ❌<br>• Dizer que PO gerencia tarefas técnicas/aloca devs ❌ |
| ***Scrum Master* (SM)** | • Responsável por **estabelecer o Scrum** conforme definido no Guia e pela **efetividade do *Scrum Team***.<br>• Serve aos **Developers** (coaching em autogerenciamento, foco em incrementos de alto valor / DoD, **remover impedimentos**, garantir eventos positivos e dentro do *timebox*).<br>• Serve ao **PO** (técnicas de definição de *Product Goal* e gestão de *Product Backlog*, **planejamento empírico de produto**, colaboração com *stakeholders*).<br>• Serve à **Organização** (liderar adoção do Scrum, remover barreiras entre *stakeholders* e *Scrum Teams*). | • Dizer que SM é gerente de projetos, atribui tarefas ou aprova código ❌<br>• Trocar serviços do SM ao PO por "codificar recursos" ou "gerenciar orçamento" ❌ |
| ***Developers*** | • Pessoas comprometidas em criar qualquer aspecto de um **Incremento utilizável** a cada Sprint.<br>• Criam o plano da Sprint (***Sprint Backlog***), incutem qualidade aderindo à **DoD**, adaptam o plano diariamente na *Daily Scrum* e responsabilizam-se mutuamente como profissionais. | • Restringir *Developers* apenas a programadores (inclui QA, UX, arquitetos, etc. que constroem o incremento). |

---

## 3. 📦 Os 3 Artefatos & Seus 3 Compromissos Oficiais *(Págs. 37–55)*

```
[Product Backlog] ──(Compromisso)──► Meta do Produto (Product Goal)
        │
        ▼ (itens selecionados + plano)
[Sprint Backlog]  ──(Compromisso)──► Meta da Sprint (Sprint Goal)
        │
        ▼ (soma dos itens concluídos)
[Incremento]      ──(Compromisso)──► Definição de Pronto (Definition of Done - DoD)
```

| Artefato | Definição Literal | Compromisso | Dono / Regra de Ouro |
| :--- | :--- | :--- | :--- |
| ***Product Backlog*** | Lista **emergente e ordenada** do que é necessário para melhorar o produto; fonte única de trabalho do *Scrum Team*. | **Meta do Produto** (*Product Goal*) | **Product Owner.** Dinâmico (nunca congelado antes do projeto!). |
| ***Sprint Backlog*** | Composto por **3 partes**: (1) **Meta da Sprint (*por quê*)** + (2) **Itens do *Product Backlog* selecionados (*o quê*)** + (3) **Plano de ação para entregar o Incremento (*como*)**. | **Meta da Sprint** (*Sprint Goal*) | **Developers** (feito *por* e *para* os *Developers*). |
| ***Incremento*** | Soma de todos os itens do *Product Backlog* concluídos na Sprint + valor dos incrementos das Sprints anteriores. Deve ser **utilizável** e atender à **DoD** *(mesmo que o PO decida não liberar em produção)*. | **Definição de Pronto** (*Definition of Done — DoD*) | Se vários times trabalham no mesmo produto, devem **definir e cumprir mutuamente a mesma DoD**! |

- **Gráfico de *Burndown* (não é artefato obrigatório do Guia, mas cai muito!):** representação visual do **trabalho restante (a ser realizado)** no eixo Y em relação ao **tempo** no eixo X.

---

## 4. ⏱️ Os 5 Eventos do Scrum & Tabela de *Timeboxes* *(Págs. 56–76)*

> **Regra de Ouro:** A **Sprint** é o **evento contêiner** que engloba os outros **4 eventos formais** (`1 + 4 = 5` eventos no total!). **NÃO existe** "Sprint 0", "fase de testes separada" ou "reunião de refinamento como evento formal" *(Refinamento do Backlog é atividade contínua, não evento!)*.

| Evento | *Timebox* Máximo (Sprint de 1 Mês) | Quem Participa | Propósito Literal |
| :--- | :---: | :--- | :--- |
| **1. *Sprint*** *(contêiner)* | **1 mês ou menos** *(duração fixa e consistente; nova Sprint começa imediatamente após a anterior)* | Todo o *Scrum Team* | Transformar ideias em valor. **Durante a Sprint:** nenhuma mudança que ameace a *Sprint Goal*; qualidade **não diminui**; *Product Backlog* é refinado conforme necessário; escopo pode ser esclarecido/renegociado com o PO. |
| **2. *Sprint Planning*** | **Até `8 horas`** *(proporcionalmente menor em Sprints mais curtas)* | Todo o *Scrum Team* *(pode convidar outros)* | Define **3 tópicos**: **Por quê** (Meta da Sprint), **O quê** (itens selecionados pelos *Developers*) e **Como** (plano do *Sprint Backlog*). |
| **3. *Daily Scrum*** | **`15 minutos`** *(SEMPRE `15 min`, independente da duração da Sprint!)* | ***Developers*** *(PO/SM participam como Developers apenas se trabalharem ativamente em itens do Sprint Backlog)* | Inspecionar progresso rumo à *Sprint Goal* e adaptar o *Sprint Backlog*, ajustando o próximo trabalho planejado. Reduz necessidade de outras reuniões. |
| **4. *Sprint Review*** | **Até `4 horas`** | *Scrum Team* + ***Stakeholders*** | Inspecionar o **resultado da Sprint** (Incremento) e determinar adaptações futuras *(não é mera apresentação de slides — é sessão de trabalho!)*. |
| **5. *Sprint Retrospective*** *(último evento!)* | **Até `3 horas`** | **Apenas o *Scrum Team*** *(sem stakeholders externos)* | Planejar maneiras de aumentar **qualidade e eficácia** (inspecionando pessoas, interações, processos, ferramentas e DoD). |

> **Mnemônico dos Timeboxes (Sprint de 1 mês):** **`8 – 15 – 4 – 3`** → **Planning (`8h`) • Daily (`15min`) • Review (`4h`) • Retro (`3h`)**.

---

## 🎯 Raio-X FAPEC — As 5 Pegadinhas Clássicas de Scrum

1. **Inversão de *Sprint Review* × *Sprint Retrospective*:** *Review* inspeciona o **produto/incremento** (com *stakeholders*, `4h`); *Retrospective* inspeciona o **processo/time/forma de trabalho** (só o time, `3h`, **último evento** da Sprint).
2. **Troca de Papéis e Autoridade:** Dizer que o *Scrum Master* cancela a Sprint (só o **PO**!), que o PO é um comitê (é **1 pessoa**!), que o PO é chefe dos *Developers* (sem hierarquia!), ou inventar papéis inexistentes (*Scrum Cost*, *Scrum Users*).
3. **Confusão entre Pilares × Valores × Eventos × Artefatos:** Chamar *Retrospective* de artefato, *Burndown* de evento, *Comprometimento* de pilar, ou *Six Sigma* de base teórica do Scrum.
4. **Duração / *Timeboxes* Trocados:** Colocar `8h` na Retrospectiva, `3h` na Review ou `4h` na Planning; ou dizer que a *Daily* muda de tamanho conforme a Sprint (é sempre **`15 min`**!).
5. **Congelamento de *Product Backlog* / Proibição de Renegociar Escopo:** O *Product Backlog* é dinâmico e, durante a Sprint, o escopo **pode** ser esclarecido e renegociado com o PO — o que é proibido é mudança que **ameace a *Sprint Goal*** ou **diminua a qualidade**.

---

## 📝 Questões-Modelo Resolvidas do PDF (Incluindo 2 REAIS da FAPEC/UFMS!)

### 1. Papéis e Responsabilidades no Scrum *(🔥 FAPEC / UFMS — 2018 | PDF págs. 260–261)*
**Enunciado:** *Assinale a alternativa correta considerando as responsabilidades e os papéis na metodologia SCRUM.*
- **Gabarito: Letra A** — *"O responsável por gerenciar o Product Backlog (garantindo que esteja visível para todos), gerar e disseminar os requisitos do projeto, assim como o plano para as entregas sucessivas, priorizando os resultados que trarão maior valor agregado ao projeto, é o Product Owner."*
- **Pegadinhas da FAPEC:** *(B)* troca *Scrum Master* por *Time Scrum*; *(C)* troca *Developers/Time de Desenvolvimento* por *Scrum Masters*; *(D)* e *(E)* inventam papéis inexistentes (*Scrum Cost* e *Scrum Users*).

### 2. Fases e Eventos do Scrum *(🔥 FAPEC / UFMS — 2018 | PDF pág. 261)*
**Afirmativas:**
- `I.` *Product Backlog* é uma lista ordenada por prioridade, produzida antes do início do desenvolvimento, de itens que representam o que será produzido ao longo do projeto. *(✅ Aceita pela FAPEC 2018)*
- `II.` Cada ciclo de Sprint inicia com uma reunião de *Sprint Planning*. *(✅ Correta)*
- `III.` Em cada ciclo de Sprint a reunião de *Sprint Retrospective* é realizada antes da reunião de *Daily Scrum*. *(❌ Errada — a Retrospectiva é o **último** evento da Sprint!)*
- **Gabarito: Letra C** *(Apenas I e II)*.

### 3. Artefato Incremento *(FGV / TCE-PE — 2025 | PDF pág. 174)*
**Enunciado:** *Um artefato contém a soma de todos os itens do Backlog do produto completados durante a sprint e os de sprints anteriores. Deve estar "Pronto" (Done) e ser potencialmente utilizável, mesmo que o Product Owner decida não liberar. O artefato em questão é:*
- **Gabarito: Letra A** — **Incremento**.

---

## 🗺️ Roteiro Prático no PDF

1. **Abra o PDF da Aula 07:** [7 Metodologia Scrum.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/7%20Metodologia%20Scrum_%20fases%20da%20metodologia%20Scrum_%20fun%C3%A7%C3%B5es%20e%20pap%C3%A9is%20no%20desenvolvimento%20de%20projetos%20segundo%20m%C3%A9todos%20%C3%A1geis_%20requisit....pdf) • [🧠 Mapa Mental Oficial](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/Metodologia%20Scrum_%20fases%20da%20metodologia%20Scrum_%20fun%C3%A7%C3%B5es%20e%20pap%C3%A9is%20no%20desenvolvimento%20de%20projetos%20segundo%20m%C3%A9todos%20%C3%A1geis_%20requisitos%20e%20e.../7.1%20Orienta%C3%A7%C3%B5es%20de%20Estudo%20-%20Mapa%20Mental%20-%20Tecnologia%20da%20Informa%C3%A7%C3%A3o%20-%20Diego%20Carvalho%20-%20Scrum.pdf)
2. **Fast-Track (10–15 min):** Passe os olhos na tabela **2017 × 2020**, nos **3 Artefatos × 3 Compromissos** e no mnemônico **`8 – 15 – 4 – 3`**. Se quiser reforço visual, folheie o **Resumo Oficial (`págs. 77–88`)**.
3. **Ataque o Caderno de Questões (Bloco 3):** Resolva as **10 questões `A–E` inéditas** em [[Dia-15-04.12-Metodologia-Scrum|📝 Dia-15-04.12-Metodologia-Scrum.md]].

---

## 📊 Resultado da Prática de Questões (`04/12/2026` — Dia 15 Real)

- **Caderno:** [[Dia-15-04.12-Metodologia-Scrum|📝 Dia-15-04.12-Metodologia-Scrum]]
- **Placar:** **`8/10` (`80,0%` 🟢)** — acertos: `Q01`, `Q02`, `Q04–Q09`; erros: **`Q03`** (`D` × Gabarito `A`) e **`Q10`** (`E` × Gabarito `B`).

### 📌 Pontos de Revisão (`R1 +7d`)
1. **`Q03` — Literalidade do *Product Owner* (`D` × Gabarito `A`):**
   - O PO é **UMA única pessoa**, **nunca um comitê** (`F`, não `V`!).
   - O PO **PODE delegar** tarefas/responsabilidades de gerenciamento do *Product Backlog* a outros, mas **permanece responsável** (*accountable*) (`V`, não `F`!).
   - Apenas o PO tem autoridade para cancelar uma Sprint (`V`).
2. **`Q10` — Fronteira PO × *Developers* (`E` × Gabarito `B`):**
   - O **PO** gerencia o *Product Backlog* (lista dinâmica por prioridades — item `II` certo) e define **o quê** gera valor.
   - Quem planeja quanto trabalho cabe na Sprint e o plano de entrega (*Sprint Backlog*) são os ***Developers*** (item `III` falso: PO não planeja "recursos necessários para cada Sprint").
