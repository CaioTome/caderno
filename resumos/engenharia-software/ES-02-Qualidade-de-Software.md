# 🚀 Ramp-Up & Guia de Decorebas — Dia 25 Real (14/12/2026 • Adiantado do Dia 26)

**Disciplina:** Engenharia de Software (TI — Específica) — **Aula 02: Qualidade de Software**  
**Referência no Cronograma:** Dia 26 (`15/12/2026` — Adiantado no Dia 25 • Sprint 2 — TIER A)

> **🔗 Navegação Rápida:** [[Dia-25-14.12-Qualidade-de-Software|📝 Caderno de Questões]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PLANO_REVISAO|🔁 Plano de Revisão]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> **🎯 Foco Estratégico:** **`⚡ TIER A (Alta Incidência)`** | **PDF Principal:** `118 págs.` (`2.1` Apresentação pág. 3; `2.2` Teoria págs. 4–36; `2.3` Resumo págs. 37–51; `2.4` CEBRASPE págs. 52–62; `2.5` FGV págs. 63–65; `2.6` FUNDATEC pág. 66; `2.7` Questões Comentadas Gerais págs. 67–93; `2.8` VUNESP págs. 94–98; `2.9` Multibancas págs. 99–118) | **Modo:** `🎯 Foco em Normas ISO + Decoreba de Banca` — priorize **Garantia × Controle da Qualidade (SQA × SQC)**, **ISO/IEC 9126 (6 características + subcaracterísticas)**, **ISO/IEC 25010 (SQuaRE)** e **Fatores de McCall (3 categorias)**.

---

## ⚠️ Alerta Edital × PDF (Auditoria da Aula 02)

- **Escopo real do PDF:** O PDF `2 Qualidade de Software.pdf` (`118 págs.`) foca em: (1) Conceito geral de Qualidade de Software; (2) **Dimensões de Garvin**; (3) **Fatores de Qualidade de McCall**; (4) **ISO/IEC 9126**; (5) Atributos de Qualidade Desejados & **Modelo FURPS+**; (6) **Garantia de Qualidade (`SQA`) × Controle de Qualidade (`SQC`)** *(maior incidência no PDF)*; (7) **Verificação × Validação (`V&V`)**; e (8) **Defeito (Falta), Erro (Engano) e Falha** (`IEEE 610` × `Roger Pressman`).
- **ISO/IEC 25010 (`SQuaRE`) e `CMMI` não são detalhados no PDF:** O PDF cita na pág. 18 que a `ISO/IEC 9126` foi substituída pela família **`ISO/IEC 25000` (`ISO/IEC 25010`)**, mas **não** traz a lista das 8 características da `25010` nem aborda `CMMI`. Como a **FACOM/UFMS** costuma cobrar a atualização `9126 → 25010`, incluímos a tabela comparativa abaixo explicitamente sinalizada como *complemento de edital*.
- **Questão Real da FAPEC/UFMS no PDF:** Há **1 questão oficial `(FAPEC / UFMS — 2022)`** *(págs. 86 e 112)* — incluída como **Modelo Resolvido #1** abaixo! Repare no estilo da banca: cobra o conceito de **qualidade além da manufatura** (manutenibilidade, contexto do projeto) e a diferença da **ISO 9001** (norma geral de gestão da qualidade, não exclusiva de software).

---

## 1. 🛡️ Garantia da Qualidade (`SQA`) × Controle da Qualidade (`SQC`) *(págs. 25–29, 49)* — 🔥 Incidência ALTA

> **Regra de ouro:** **SQA = Processo / Prevenção / Início** | **SQC = Produto / Detecção / Fim**.

| Critério | **Garantia da Qualidade (`SQA` — *Software Quality Assurance*)** | **Controle da Qualidade (`SQC` — *Software Quality Control*)** |
| :--- | :--- | :--- |
| **Foco / Orientação** | Orientada a **PROCESSO** | Orientada a **PRODUTO** |
| **Natureza da Ação** | **PREVENÇÃO** de defeitos (*proativa*) | **DETECÇÃO** e correção de defeitos (*reativa*) |
| **Objetivo Central** | Garantir que o processo é definido, apropriado e seguido; **auditar e relatar** à gerência dando confiança de que as metas serão cumpridas | Descobrir defeitos específicos em artefatos/entregas e verificar se o produto atende aos requisitos especificados |
| **Momento no Ciclo** | Foco no **início** e ao longo de todo o ciclo de vida | Foco no **final** das fases do ciclo de desenvolvimento |
| **Exemplos Clássicos** | Metodologias, padrões de desenvolvimento, auditorias de processo, avaliação de conformidade com padrões, melhoria de processo | Inspeções, revisões técnicas formais, testes de software, *walkthroughs*, registro de não conformidades |
| **Frase-Resumo** | *"Garante que você está fazendo as coisas **da maneira correta**."* | *"Garante que os **resultados** são os esperados conforme os requisitos."* |

- **Pegadinha clássica (`FAPEC / UFMS — 2022`):** Equipes de SQA **não** existem para compartilhar recursos financeiros com a equipe de desenvolvimento para controlar orçamento, nem devem impor processos rígidos idênticos a todos os tipos de software sem considerar o contexto. Além disso, a **ISO 9001** é um padrão **geral** de gestão da qualidade (não específico/exclusivo para desenvolvimento de software).

---

## 2. 🏆 Norma ISO/IEC 9126 (`NBR ISO/IEC 9126`) *(págs. 16–18, 43 + PDF de Apoio `97845`)* — 🔥 Incidência ALTA

### Estrutura da Norma *(PDF de Apoio `97845`)*
- **ISO/IEC 9126-1:** Modelo de Qualidade *(6 características de Qualidade Interna/Externa + 4 de Qualidade em Uso)*.
- **ISO/IEC 9126-2:** Métricas **Externas** *(software em execução, ambiente simulado/testes)*.
- **ISO/IEC 9126-3:** Métricas **Internas** *(medidas estáticas de artefatos intermediários: modelos, docs, código-fonte)*.
- **ISO/IEC 9126-4:** Métricas de **Qualidade em Uso** *(perspectiva do usuário no ambiente-alvo real)*.

### As 6 Características de Qualidade Interna e Externa *(Mnemônico: **`FCU-EMP`** — **"Faça Como Um Engenheiro Muito Preparado"**)*

| # | Característica | Definição Direta | Subcaracterísticas *(Decoreba Pura!)* |
| :---: | :--- | :--- | :--- |
| **1** | **Funcionalidade** | Grau com que o software provê funções que satisfazem necessidades declaradas (explícitas e implícitas). | **Adequação** (*adequabilidade*), **Acurácia** (*exatidão*), **Interoperabilidade**, **Segurança de acesso**, **Conformidade** *(à funcionalidade)*. |
| **2** | **Confiabilidade** | Capacidade de manter o nível de desempenho especificado sob condições estabelecidas (disponibilidade/estabilidade). | **Maturidade**, **Tolerância a falhas**, **Recuperabilidade** (*facilidade de recuperação*), **Conformidade**. |
| **3** | **Usabilidade** | Esforço/facilidade de compreender, aprender, operar e ser atraente ao usuário. | **Inteligibilidade** (*facilidade de compreensão*), **Apreensibilidade** (*facilidade de aprendizagem*), **Operacionalidade** (*operabilidade*), **Atratividade**, **Conformidade**. |
| **4** | **Eficiência** | Desempenho apropriado relativo à quantidade de recursos do sistema usados. | **Comportamento em relação ao tempo**, **Comportamento em relação aos recursos**, **Conformidade**. |
| **5** | **Manutenibilidade** | Facilidade com que o software pode ser modificado (correções, melhorias, adaptações). | **Analisabilidade** (*facilidade de análise*), **Modificabilidade** (*facilidade de mudança*), **Estabilidade**, **Testabilidade** (*facilidade de teste*), **Conformidade**. |
| **6** | **Portabilidade** | Facilidade com que o software pode ser transferido/transposto de um ambiente a outro. | **Adaptabilidade**, **Capacidade para ser instalado** (*instalabilidade*), **Coexistência**, **Capacidade para substituir** (*substituibilidade*), **Conformidade**. |

> **Qualidade em Uso (`ISO 9126-4` — 4 características, mnemônico `EPS-S`):** **E**ficácia *(atingir metas com acurácia e completude)*, **P**rodutividade *(recursos gastos em relação à eficácia)*, **S**egurança *(níveis aceitáveis de risco de dano)* e **S**atisfação *(satisfazer usuários no contexto de uso)*.

### 🔄 Evolução: `ISO/IEC 9126` ➔ `ISO/IEC 25010` (`SQuaRE`) *(⚠️ Complemento de edital — não detalhado no PDF)*

| `ISO/IEC 9126` (`6` características) | `ISO/IEC 25010` (`8` características) | O Que Mudou? |
| :--- | :--- | :--- |
| Funcionalidade | **Adequação Funcional** | Renomeada *(Completude, Correção, Adequação funcional)*. |
| Eficiência | **Eficiência de Desempenho** | Renomeada *(Tempo, Recursos, **Capacidade**)*. |
| *(estava dentro de Funcionalidade)* | **🆕 Compatibilidade** | Promovida a característica própria (**Coexistência** + **Interoperabilidade**). |
| Usabilidade | **Usabilidade** | Mantida *(+ Proteção contra erro do usuário, Acessibilidade)*. |
| Confiabilidade | **Confiabilidade** | Mantida *(+ **Disponibilidade** explícita)*. |
| *(estava dentro de Funcionalidade)* | **🆕 Segurança** | Promovida a característica própria *(Confidencialidade, Integridade, Não repúdio, Responsabilização, Autenticidade)*. |
| Manutenibilidade | **Manutenibilidade** | Mantida *(+ **Modularidade**, **Reusabilidade**)*. |
| Portabilidade | **Portabilidade** | Mantida *(Adaptabilidade, Instalabilidade, Substituibilidade)*. |

> **Macete `9126 → 25010`:** Saiu de **6 para 8** porque **Compatibilidade** e **Segurança** *"saíram de baixo da asa"* de Funcionalidade/Portabilidade e viraram características principais! *(Na `25010:2023`, Usabilidade foi renomeada para Capacidade de Interação e adicionou-se Flexibilidade/Safety, mas bancas brasileiras ainda cobram majoritariamente a `25010:2011` com 8 características.)*

---

## 3. 🧩 Fatores de Qualidade de McCall (`11` Fatores em `3` Categorias) *(págs. 12–16, 41–42)*

> **Mnemônico das 3 Categorias (`RTO`):** **R**evisão, **T**ransição e **O**peração do Produto!

| Categoria (`RTO`) | Pergunta-Chave | Fatores de McCall (`11` no total) | Mnemônico |
| :--- | :--- | :--- | :--- |
| **Operação do Produto** (`5`) | *Como se comporta em uso?* | **C**orreção, **C**onfiabilidade, **E**ficiência, **I**ntegridade *(segurança)*, **U**sabilidade | **`CC-EIU`** *(5 fatores)* |
| **Revisão do Produto** (`3`) | *Quão fácil é mudar/testar?* | **M**anutenibilidade, **F**lexibilidade, **T**estabilidade | **`MFT`** *(3 fatores)* |
| **Transição do Produto** (`3`) | *Quão fácil é mover/integrar?* | **P**ortabilidade, **R**eusabilidade, **I**nteroperabilidade | **`PRI`** *(3 fatores)* |

- **Atenção:** Em McCall, **Segurança** aparece com o nome **Integridade** (em *Operação*). **Portabilidade** e **Reusabilidade** são de **Transição** (não de Revisão!). **Flexibilidade** e **Testabilidade** são de **Revisão** (não de Operação!).

---

## 4. 📦 Outros Modelos do PDF (Leitura Rápida — Baixa Incidência) *(págs. 7–10, 19–24, 39–40, 45–48)*

- **8 Dimensões de Garvin (`págs. 7–10, 39–40`):** *Qualidade do Desempenho*, *Qualidade dos Recursos* (extras), *Confiabilidade*, *Conformidade*, *Durabilidade*, *Facilidade de Manutenção*, *Estética* (visual/subjetiva) e *Percepção* (imagem/reputação prévia).
- **Modelo `FURPS+` (Hewlett-Packard, `págs. 21–24, 46–48`):**
  - **`F`**unctionality (Funcionalidade) • **`U`**sability (Usabilidade) • **`R`**eliability (Confiabilidade) • **`P`**erformance (Desempenho) • **`S`**upportability (Suportabilidade/Manutenibilidade) • **`+`** (Restrições de projeto, implementação, interface, físicas/ambiente).
- **Verificação × Validação (`V&V` — Barry Boehm, `págs. 30–31`):**
  - **Verificação:** *"Estamos construindo o produto **corretamente**?"* (aderência às especificações; pode ser **estática** — inspeções/revisões sem executar — ou **dinâmica** — testes executando o código).
  - **Validação:** *"Estamos construindo o **produto certo**?"* (atende às reais necessidades do usuário).

---

## 5. 🐛 Defeito (Falta), Erro (Engano) e Falha (`IEEE 610` × `Pressman`) *(págs. 32–36, 51)*

| Visão | **Erro** | **Defeito (Falta)** | **Falha** |
| :--- | :--- | :--- | :--- |
| **Cadeia Causal Clássica / ISTQB** *(pág. 35–36)* | **Ação humana** incorreta (engano do programador — ex.: pôs sal em vez de açúcar). | Imperfeição introduzida no artefato/código (a massa salgada / bug no código). | Comportamento operacional incorreto percebido pelo **usuário** (bolo salgado servido). |
| **IEEE 610 (Tabela do PDF pág. 51)** | Ação humana que produz resultado incorreto / estado intermediário incorreto na execução. | Passo, processo ou definição de dados incorretos (instrução incorreta que pode gerar erro). | Produção de saída incorreta em relação à especificação (afeta o usuário final). |
| **Roger Pressman** *(pág. 35 — ⚠️ Pegadinha!)* | Problema de qualidade identificado **ANTES** da entrega/disponibilização ao usuário final. | O mesmo problema descoberto **APÓS** a entrega/disponibilização ao usuário final. | *(Custo de correção após a entrega é muito mais elevado!)* |

> **Atenção:** Nem todo defeito gera falha! Um defeito pode permanecer latente/oculto por toda a vida útil do software se a linha/condição nunca for ativada.

---

## 6. 🎯 Raio-X FAPEC (Pegadinhas Clássicas do Tema)

1. **Inversão `SQA × SQC`:** Dizer que Garantia da Qualidade (SQA) é focada no produto/detecção de defeitos ao final do ciclo (isso é Controle da Qualidade — SQC!).
2. **Troca de Categorias em McCall:** Colocar *Portabilidade/Reusabilidade* em Revisão (são de **Transição**) ou *Testabilidade* em Operação (é de **Revisão**).
3. **Mistura de Característica × Subcaracterística na ISO 9126:** Cobrar *Testabilidade*, *Acurácia*, *Maturidade* ou *Operacionalidade* como se fossem uma das **6 características principais** (`FCU-EMP`), quando na verdade são **subcaracterísticas**.
4. **Qualidade = Manufatura / ISO 9001 exclusiva de software:** A própria **FAPEC/UFMS (2022)** tentou induzir que basta seguir as especificações do cliente (falso — precisa de manutenibilidade, confiabilidade etc.) e que a ISO 9001 é específica de software (falso — é norma geral de gestão da qualidade).
5. **Pressman × IEEE/ISTQB em Erro e Defeito:** Para **Pressman**, a diferença é **temporal** (*antes* da entrega = erro; *após* a entrega = defeito).

---

## 7. 🧠 Questões-Modelo Resolvidas do PDF

### Modelo 01 — Gerenciamento de Qualidade de Software *(FAPEC / UFMS — 2022 • pág. 86 e 112)* 🏆
> **Enunciado:** Com relação ao gerenciamento de qualidade de software, assinale a alternativa correta:
> - **A)** O conceito de qualidade de software é análogo ao adotado pela manufatura, bastando que o software atenda às especificações do produto que o cliente deseja.
> - **B)** A equipe envolvida no processo de qualidade de software deve insistir nos processos padronizados e padrões definidos para a garantia de qualidade em todos os tipos de software desenvolvido.
> - **C)** Equipes de garantia da qualidade de software devem estar próximas das equipes de desenvolvimento, compartilhando recursos, essencialmente os recursos financeiros, de modo a garantir que o orçamento não seja ultrapassado.
> - **D)** Atender às especificações informadas pelo cliente não é suficiente para garantir a qualidade do software. Outros requisitos, como facilidade na manutenção, devem ser levados em conta para o gerenciamento de qualidade.
> - **E)** O padrão ISO 9001 é especificamente voltado para o desenvolvimento de software, estabelecendo princípios gerais que devem ser aplicados para a garantia da qualidade de software.

- **Gabarito:** **`D`**
- **Por que está certa:** Em Engenharia de Software (Sommerville), especificações do cliente raramente capturam todos os atributos de qualidade (como manutenibilidade, usabilidade e confiabilidade); por isso, qualidade de software **não** é mera conformidade manufatureira.
- **Pegadinhas derrubadas:** `A` (reduz à manufatura), `B` (ignora contexto/adaptação do processo), `C` (SQA não gerencia orçamento compartilhado), `E` (ISO 9001 é geral de gestão da qualidade, não específica de software).

### Modelo 02 — Garantia de Qualidade de Software (`SQA`) *(FGV / TJ-RJ — 2024 • pág. 63)*
> **Enunciado:** Com relação às condições que devem ser cumpridas pela garantia de qualidade de software, analise:
> I. É um processo que visa assegurar que o software atenda aos requisitos especificados e aos padrões de qualidade esperados.
> II. É uma atividade que deve ser realizada apenas no final do processo de desenvolvimento, após a conclusão da codificação e do teste.
> III. Envolve atividades de prevenção, detecção e correção de defeitos.
> - **A)** I e III, apenas. | **B)** I e II, apenas. | **C)** II e III, apenas. | **D)** I, II e III. | **E)** II, apenas.

- **Gabarito:** **`A`** — Item `II` cai na pegadinha clássica: SQA acompanha **todo** o ciclo de vida (com foco preventivo desde o início), jamais *"apenas no final"*.

### Modelo 03 — ISO/IEC 9126: Os 6 Atributos Principais *(VUNESP / EsFCEx — 2023 • pág. 18 e 78)*
> **Enunciado:** A norma ISO 9126 estabelece seis atributos importantes para se avaliar a qualidade de um software. Dois desses atributos são:
> - **A)** testabilidade e consistência. | **B)** funcionalidade e portabilidade. | **C)** simplicidade e transformabilidade. | **D)** componentização e operacionabilidade. | **E)** relacionamentos e configurabilidade.

- **Gabarito:** **`B`** — Mnemônico `FCU-EMP` (**F**uncionalidade, **C**onfiabilidade, **U**sabilidade, **E**ficiência, **M**anutenibilidade, **P**ortabilidade). *Testabilidade* (`A`) e *operacionalidade* (`D`) são **subcaracterísticas**, não características principais!

### Modelo 04 — McCall: As 3 Categorias (`RTO`) *(VUNESP / CIJUN — 2023 • pág. 79)*
> **Enunciado:** Segundo os fatores de qualidade de McCall, tais fatores são classificados nas seguintes três categorias:
> - **A)** revisão, transição e operação do produto. | **B)** modificação, seleção e navegação. | **C)** aplicação, finalização e inserção. | **D)** geração, gestão e organização. | **E)** integração, remoção e terceirização.

- **Gabarito:** **`A`** — Direto na veia: **`RTO`** (**R**evisão, **T**ransição e **O**peração do Produto).

---

## 8. 🗺️ Roteiro Prático no PDF (Fast-Track Dirigido)

- **PDF Principal:** [2 Qualidade de Software.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/2%20Qualidade%20de%20Software.pdf) (`118 págs.`)
- **PDF de Apoio (ISO/IEC 9126):** [2.2 ISO/IEC 9126 - Conceitos Básicos](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/Qualidade%20de%20Software/2.2%20Qualidade%20de%20Software%20-%20ISO_IEC%209126%20-%20Conceitos%20B%C3%A1sicos%20-%2097845.pdf)
- **O que pular sem culpa:** Teoria longa de Garvin (`págs. 7–10`) e FURPS+ (`págs. 21–24`) — o quadro deste Ramp-Up já cobre 100%.
- **Ordem de Execução:**
  1. Ler este Ramp-Up + fixar os mnemônicos **`FCU-EMP`**, **`RTO` (`CC-EIU` / `MFT` / `PRI`)** e **`SQA × SQC`** (`10–15 min`).
  2. Resolver o caderno [[Dia-25-14.12-Qualidade-de-Software|📝 Caderno ES-02 — Qualidade de Software (10q A–E)]].
  3. Se quiser bateria extra no PDF: `2.8 VUNESP` (`págs. 94–98`) e `2.4 CEBRASPE` (`págs. 52–62`, modo *Flashcard de Velocidade*).

---

## 📊 Resultado da Prática de Questões (`14–15/12/2026`)

- **Estreia (`14–15/12` — Dia 25, adiantada de `15/12`):** **`10/10` (`100,0%`)** no caderno [[Dia-25-14.12-Qualidade-de-Software|📝 Dia-25-14.12-Qualidade-de-Software]] *(corrigido em `16/12/2026`)*.
- **Cobertura consolidada:** `SQA × SQC`, `ISO/IEC 9126-1` (características, subcaracterísticas como acurácia/maturidade/manutenibilidade e Qualidade em Uso), Fatores de `McCall` (`RTO`) e `FURPS`.
- **Status:** Base fechada com `100%`! Próxima revisão: **`R1 (+7d)` em `22/12/2026`**.
