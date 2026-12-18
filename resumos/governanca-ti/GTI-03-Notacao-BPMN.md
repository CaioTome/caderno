# 🚀 Ramp-Up & Guia de Decorebas — Dia 29 (`18/12/2026`)

## 💻 Governança de TI (`GTI-03`) — Notação BPMN: Conceitos e Modelagem de Processos

> **🔗 Navegação Rápida:** [[Dia-29-18.12-Notacao-BPMN|📝 Caderno de Questões]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]
>
> **🎯 Foco Estratégico:** **`🔥 TIER S`** (após `GTI-02` Processos BPM) • PDF de **`180 páginas`** (`3.1` Teoria págs. 3–58 • `3.2` Resumo págs. 59–65 • `3.3` Mapa Mental pág. 66 • `3.4–3.10` Questões Comentadas págs. 67–180) • **Modo `⚡ Estudo Reverso + Questões`** *(sem questões da FAPEC no PDF)*.

---

## 1. 🏛️ Visão Geral & Distinções Críticas (`págs. 59–60`)

- **BPMN (*Business Process Model and Notation*):** padrão gráfico de modelagem de processos de negócio criado pela **BPMI** (*Business Process Management Initiative*, `1.0` em `2004`) e atualmente mantido pela **OMG** (*Object Management Group* — a mesma que mantém a **UML**). Versão principal vigente: **BPMN 2.0 (`2011`)** *(com revisões `2.0.1` e `2.0.2`)*.

| Tipo de Diagrama / Processo | Escopo | Como é Representado |
| :--- | :--- | :--- |
| **Processo Privado (Interno)** | Dentro de uma única organização | **1 único *Pool*** com *Lanes* (raias) internas; usa **Orquestração** |
| **Processo Público (Colaboração)** | Entre 2 ou mais organizações/processos | **Múltiplos *Pools*** comunicando-se por **Fluxo de Mensagem** |
| **Coreografia** | Foco exclusivo na **troca de mensagens** entre entidades | Diagrama próprio (atividades de coreografia + participantes nas bordas) |

> [!IMPORTANT]
> **Orquestração × Coreografia × Colaboração:**
> - **Orquestração:** coordenação de atividades **dentro de uma mesma entidade/Pool**.
> - **Coreografia:** foco na **troca de mensagens entre entidades**, sem detalhar sequência interna.
> - **Colaboração:** diagrama com **múltiplos *Pools*** interagindo via Fluxo de Mensagem.

---

## 2. 🧩 Os 5 Grupos de Elementos BPMN 2.0 (`págs. 60–65`)

### A) Objetos de Fluxo: Eventos, Atividades e Gateways

1. **Eventos (Círculos):** algo que *"acontece"* no processo (`mensagem`, `temporizador/timer`, `erro`, `sinal`, `escalonamento`, `condicional`).
   - **Início:** círculo de **linha simples (fina)**.
   - **Intermediário:** círculo de **borda dupla** *(pode ser acoplado na borda de uma atividade — **Boundary Event** — de forma **interruptiva** [linha contínua] ou **não interruptiva** [linha tracejada])*.
   - **Fim:** círculo de **linha grossa**.

2. **Atividades (Retângulos com cantos arredondados):**
   - **Tarefas** *(atômicas)*: Abstrata, **Serviço** (automática, sem humano), **Usuário** (humano + sistema), **Manual** (humano sem sistema), **Script**, **Envio**, **Recebimento**, **Regra de Negócio** (consulta motor de regras).
   - **Subprocessos** *(decomponíveis — colapsado `[+]` ou expandido)*: **Incorporado** (*Embedded* — herda do pai, sem *Pools*/*Lanes*), **Reutilizável** (*Call Activity*), **Eventual** (*Event Sub-process* — iniciado por evento, não por sequência) e **Transacional** (tudo ou nada).

3. **Gateways (Losangos) — Tabela de Ouro:**

| Gateway | Símbolo | Comportamento | Palavra-Chave de Prova |
| :--- | :---: | :--- | :--- |
| **Exclusivo (`XOR`)** | `◇` com **`X`** *(ou vazio)* | Apenas **1 caminho** é ativado | *"mutuamente exclusivos"*, *"somente um"* |
| **Inclusivo (`OR`)** | `◇` com **`O`** | **1 ou mais caminhos** podem ser ativados | *"uma ou mais condições"* |
| **Paralelo (`AND`)** | `◇` com **`+`** | **TODOS** os caminhos executam **simultaneamente** (sem avaliar condição) | *"simultaneamente"*, *"em paralelo"* |
| **Baseado em Evento** | `◇` com **círculo de evento** | O próximo caminho depende de **qual evento ocorrer primeiro** | *"aguarda evento/resposta"* |
| **Complexo** | `◇` com **`*`** | Regras de ramificação complexas não cobertas pelos anteriores | *"comportamento complexo"* |

---

### B) Objetos de Conexão & Partições (`págs. 63–65`)

| Elemento | Visual | Regra Obrigatória |
| :--- | :--- | :--- |
| **Fluxo de Sequência** | **Linha sólida + seta sólida** | Conecta objetos **dentro do mesmo *Pool*** (inclusive entre *Lanes*). **NUNCA cruza *Pools*!** *(Variações: Condicional e Padrão/Default com barra `/`)* |
| **Fluxo de Mensagem** | **Linha pontilhada + seta aberta** | Conecta **participantes / *Pools* distintos** (nunca dentro do mesmo *Pool*). |
| **Associação** | **Linha pontilhada + seta aberta** | Liga **Artefatos** (Anotações, Grupos) ou informações a Objetos de Fluxo. |
| **Associação de Dados** | **Linha sólida + seta aberta** | Liga **Objetos de Dados / *Data Store*** a Atividades/Eventos. |
| ***Pool* (Piscina)** | Retângulo container principal | Representa um **participante** (organização/processo independente). |
| ***Lane* (Raia)** | Subdivisão interna do *Pool* | Organiza **papéis, áreas funcionais ou responsáveis** dentro do *Pool*. |

### C) Dados e Artefatos
- **Dados:** *Data Object* (ícone de página com ponta dobrada — pode ter `[estado]`), *Data Input*, *Data Output* e *Data Store* (armazenamento persistente / BD).
- **Artefatos:** **Grupo** (retângulo tracejado para destaque visual/documentação — **não** afeta o fluxo) e **Anotação de Texto**.

---

## 3. ⚡ Raio-X FAPEC (Pegadinhas Clássicas de BPMN)

1. **Quem mantém o BPMN:** foi criado pela **BPMI**, mas hoje é mantido pela **OMG** (*Object Management Group*).
2. **Inclusivo (`OR` — `O`) × Paralelo (`AND` — `+`):** Inclusivo ativa **1 ou mais** caminhos (com condição); Paralelo ativa **TODOS** os caminhos simultaneamente (sem condição).
3. ***Pool* × *Lane* e Fluxos:** **Fluxo de Sequência** circula **dentro do *Pool*** (atravessa *Lanes* livremente), mas **NUNCA** atravessa entre *Pools*; entre *Pools*, usa-se **Fluxo de Mensagem**.
4. **Borda dos Eventos:** Início = linha **fina**; Intermediário = linha **dupla**; Fim = linha **grossa**.
5. **Fluxo Padrão (*Default*):** marcado por um pequeno traço diagonal `/` na saída do gateway — só é seguido se **nenhuma** das outras condições for atendida.

---

## 4. ✅ Questões-Modelo Resolvidas do PDF

### Modelo 1 — *Lanes* (Raias) *(CEBRASPE / SEBRAE — 2024 • pág. 67)*
> Em BPMN, as linhas dispostas na vertical ou horizontal, representando áreas funcionais ou também uma organização externa, incorporadas para definir o executor responsável pela realização de uma ou mais atividades, são denominadas:
- **✅ Gabarito:** **Raias** (*Lanes*).

### Modelo 2 — Gateway Baseado em Evento & Escalonamento *(FCC / TRF 4ª Região — 2025 • pág. 90)*
> Em diagrama BPMN, um losango contendo um pentágono/círculo duplo de evento indica **Gateway Baseado em Evento**; um círculo de borda dupla com seta para cima indica **Evento Intermediário de Escalonamento** (*Escalation*). *(Memorizar os ícones internos dos eventos: envelope = mensagem; relógio = timer; raio = erro; triângulo/seta = escalonamento.)*

### Modelo 3 — Fluxo Padrão (*Default*) em Gateway *(FCC / SEFAZ-PI — 2025 • pág. 92)*
> Em um gateway com `Saída 1`, `Saída 2` (marcada com traço `/` de fluxo padrão) e `Saída 3`, se **nenhuma** das condições especificadas em `Saída 1` e `Saída 3` for atendida, o processo seguirá automaticamente por **`Saída 2`**.

---

## 5. 🗺️ Roteiro Prático no PDF (`Modo ⚡ Estudo Reverso + Questões`)

- **PDF Principal (`180 págs`):** [3 Notação BPMN_ conceitos_ modelagem de processos.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Governan%C3%A7a%20de%20TI%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/3%20Nota%C3%A7%C3%A3o%20BPMN_%20conceitos_%20modelagem%20de%20processos.pdf)
- **Mapa Mental:** [3.1 Mapa Mental — BPMN.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Governan%C3%A7a%20de%20TI%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/Nota%C3%A7%C3%A3o%20BPMN_%20conceitos_%20modelagem%20de%20processos/3.1%20BPMN%20-%20Teoria%20-%20Mapa%20mental%20-%20Nota%C3%A7%C3%A3o%20de%20processos%20de%20neg%C3%B3cio%20%E2%80%94%20BPMN%20-%20vers%C3%A3o%2005-08-2026.pdf)
- **O que ler / pular:**
  1. Leia este **Ramp-Up** (~10 min) e confira o Mapa Mental (`pág. 66`) para fixar os ícones visuais. Pule a leitura linear das `págs. 3–58`.
  2. Resolva o **[[Dia-29-18.12-Notacao-BPMN|📝 Caderno de Questões GTI-03 (10q A–E)]]**!

---

## 📊 Resultado da Prática de Questões (`18/12/2026` — Dia 29 Real)

- **Pontuação:** **`10/10` (`100,0%` 🟢)** no caderno [[Dia-29-18.12-Notacao-BPMN|📝 Dia-29-18.12-Notacao-BPMN]] *(gabarito completo: Q01–Q10)*.
- **Diagnóstico:** Domínio sólido de *Gateways* (`XOR`, `AND`), eventos (*Timer*, Mensagem, *Boundary* não-interruptivo), *Lanes* e boas práticas BPMN 2.0. Manter revisão espaçada leve na `R1` (`25/12`).
