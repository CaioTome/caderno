# 🚀 Ramp-Up & Guia de Decorebas — Dia 20 (`09/12/2026`) *(Dia 21 do Cronograma — Adiantado)*
## 💻 Engenharia de Software — Aula 03: Testes de Software (Funcional, Unidade, Estratégias, Ambiente, Planejamento e Execução)

> **🔗 Navegação Rápida:** [[Dia-20-09.12-Testes-de-Software|📝 Caderno de Questões (Dia 20)]] • [[ES-07-Metodologia-Scrum|🚀 Anterior: ES-07 (Scrum)]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> 🎯 **Foco Estratégico (`🔥 TIER S` — Maior PDF do Curso & Base para TDD, CI e Refactoring!):** Modo **`⚡ Estudo Reverso (Fast-Track Eng. Software)`** • O PDF principal tem **431 páginas**:
> - **`3.2` Teoria Completa:** `págs. 4–150` *(pular leitura linear!)*
> - **`3.3` Resumo Oficial:** `págs. 151–197`
> - **Questões Comentadas (`págs. 198–431`):** `CEBRASPE` (`198–218`), `CESGRANRIO` (`219–229`), `Extras` (`230–332`), `FCC` (`333–345`), `FGV` (`346–361`), `FUNDATEC` (`362–389`), `MULTIBANCAS` (`390–412`), `QUADRIX/VUNESP` (`413–431`).
> - **Mapa Mental de Apoio:** `8 páginas` condensando conceitos, 7 princípios, testabilidade, processo, níveis, técnicas e tipos.
>
> ℹ️ **Auditoria Edital × PDF / Banca FAPEC:** não há divergência normativa entre Edital e PDF (base clássica de **Pressman**, **Sommerville**, **Myers** e **ISTQB**). **Nenhuma questão da Fundação de Apoio à Pesquisa, ao Ensino e à Cultura (FAPEC) / Universidade Federal de Mato Grosso do Sul (UFMS) foi encontrada no PDF**; priorizar **FCC**, **FGV** (inclui **TJ-MS 2024**!), **CESGRANRIO** e **VUNESP** (`A–E`).

---

## 1. 🧭 Conceitos Fundamentais, Erro × Defeito × Falha e 7 Princípios (PDF págs. 4–15 e 152–160)

- **Teste de Software:** conjunto de atividades planejadas e sistemáticas (estáticas e dinâmicas) para avaliar um sistema/componente, verificar conformidade com requisitos e revelar defeitos.
  - **Teste de Validação:** demonstra que o sistema executa corretamente no **uso esperado**.
  - **Teste de Defeitos:** casos construídos especificamente para **expor falhas ocultas**.
- **Frase Clássica de Edsger Dijkstra:** *"Os testes de software podem demonstrar a **presença** de defeitos, mas **nunca a sua ausência**."*
- **Confiabilidade:** probabilidade de operação **sem falhas**, em um **ambiente especificado**, durante um **período de tempo determinado**.

### A) Cadeia de Problemas (ISTQB — Despenca em Prova!)

| Termo | Sinônimo / Origem | Definição Literal |
| :--- | :--- | :--- |
| **Erro (*Error*)** | Equívoco **humano** | Ação humana que produz um resultado incorreto (ex.: desenvolvedor erra a fórmula de cálculo). |
| **Defeito (*Defect* / *Fault* / *Bug*)** | Imperfeição no **artefato/código** | Manifestação do erro no código-fonte ou documento (estático). |
| **Falha (*Failure*)** | Desvio em **execução** | Comportamento incorreto observável quando o código com defeito é **executado**. |

### B) Os 7 Princípios Fundamentais dos Testes (ISTQB — Decoreba!)
1. **Testes demonstram a presença de defeitos** (e não a ausência).
2. **Testes exaustivos são impossíveis** → usar análise de riscos e prioridades.
3. **Teste antecipado (*Early Testing*):** testar o mais cedo possível no ciclo de vida reduz drasticamente custos (iniciar já na etapa de **requisitos**!).
4. **Agrupamento de defeitos (*Defect Clustering* — Pareto):** ~80% dos defeitos concentram-se em ~20% dos módulos.
5. **Paradoxo do Pesticida:** repetir os mesmos testes indefinidamente deixa de encontrar novos defeitos → revisar e criar novos casos.
6. **Testes dependem do contexto:** um e-commerce é testado de forma diferente de um software de aviação.
7. **Ausência de defeitos é uma ilusão:** encontrar e corrigir bugs não serve de nada se o sistema não atende às necessidades do usuário.

---

## 2. ⚙️ Testabilidade, Processo de Teste e Artefatos (PDF págs. 157–160 e Mapa Mental págs. 3–4)

### A) Os 7 Atributos de Testabilidade (Pressman / Bach — Cai na FGV/TJ-MS!)
1. **Operabilidade:** quanto melhor o sistema funciona, mais eficientemente pode ser testado.
2. **Observabilidade:** os **estados internos e resultados** do software são visíveis e consultáveis durante a execução.
3. **Controlabilidade:** quanto melhor conseguimos controlar entradas e estados do software, mais automatizável é o teste.
4. **Decomponibilidade:** módulos independentes podem ser testados isoladamente.
5. **Simplicidade:** menos complexidade funcional, estrutural e de código facilita o teste.
6. **Estabilidade:** menos mudanças frequentes evitam quebras constantes nos testes.
7. **Compreensibilidade:** boa arquitetura e documentação facilitam entender e projetar testes.

### B) Etapas do Processo de Teste & Artefatos
```text
1. Planejamento ──► 2. Preparação ──► 3. Especificação ──► 4. Execução ──► 5. Entrega
(Plano de Testes)   (Ambiente/Massa)   (Casos e Scripts)    (Roda Scripts)  (Relatório Final)
```
- **Plano de Testes:** documento **gerencial** que define escopo, estratégia, recursos, ambiente, cronograma, riscos e critérios de entrada/saída (objetivo: aprovação dos envolvidos).
- **Caso de Teste:** conjunto de entradas, pré-condições, ações e **resultados esperados** (elaborado na **Especificação**, executado na **Execução**).
- ⚠️ **Pegadinha:** *Scripts* de teste são insumo da **Execução**, e **não** do Planejamento!

---

## 3. 🧱 Os 4 Níveis de Teste, Integração e Dublês de Teste (PDF págs. 151 e Mapa Mental pág. 5)

| Nível | Escopo / Foco | Quem executa / Observação |
| :--- | :--- | :--- |
| **1. Teste de Unidade (Unitário)** | **Menor unidade testável** (função, método, classe) de forma **isolada** | Desenvolvedores (automatizado, ex.: *JUnit*, *unittest*, *Mockito*). |
| **2. Teste de Integração** | **Interfaces e comunicação** entre módulos/componentes ou banco/microsserviços | Preferir **Incremental** (*Top-Down* ou *Bottom-Up*) em vez de *Big Bang* (tudo de uma vez). |
| **3. Teste de Sistema** | **Sistema completo integrado** (hardware, software, dados, requisitos funcionais e não funcionais) | Equipe de QA / Testes em ambiente próximo ao de produção. |
| **4. Teste de Aceitação (Validação)** | Validação de **requisitos de negócio** antes da entrada em produção | **Cliente / Usuário final**: **Alfa** (no ambiente do desenvolvedor / equipe interna) × **Beta** (no ambiente real do usuário externo). |

> **Baixo Nível** = Unidade + Integração • **Alto Nível** = Sistema + Aceitação *(e Teste Ponta a Ponta / E2E valida o fluxo completo simulando o usuário real)*.

### Integração Incremental: *Top-Down* × *Bottom-Up* e os 5 Dublês de Teste (PDF pág. 151)
- ***Top-Down* (Descendente):** começa pelos módulos superiores e usa ***Stubs*** para simular módulos inferiores ainda não prontos.
- ***Bottom-Up* (Ascendente):** começa pelos módulos inferiores e usa ***Drivers*** (controladores) para chamá-los antes dos módulos superiores existirem.
- ***Sandwich* (Híbrida):** combina *Top-Down* e *Bottom-Up*.

| Dublê de Teste | Papel Literal em Prova |
| :--- | :--- |
| **Dummy** | Objeto passado apenas para **preencher parâmetros** obrigatórios (nunca é realmente usado). |
| **Stub** | Substitui dependência real fornecendo **respostas prontas/pré-programadas** (foco em validar o **resultado/estado**). |
| **Mock** | Objeto pré-programado que **verifica interações/comportamento** (se métodos foram chamados, ordem, argumentos e quantas vezes). |
| **Spy** | Encapsula/espiona um objeto real gravando informações sobre as chamadas feitas a ele. |
| **Fake** | Implementação **funcional simplificada** (ex.: banco de dados em memória no lugar do banco real). |

---

## 4. 🔬 Técnicas (Caixa-Branca × Preta × Cinza) & Tipos de Teste (Mapa Mental págs. 6–8)

### A) Técnicas Dinâmicas e Testes Estáticos
| Abordagem | Sinônimos | Conhece Código? | Técnicas Clássicas |
| :--- | :--- | :---: | :--- |
| **Caixa-Branca** | Estrutural, Caixa de Vidro, Orientada à Lógica | **Sim** | **Teste do Caminho Básico** (*Complexidade Ciclomática*: $V(G) = E - N + 2 = P + 1 = R$), Cobertura de Instruções/Decisões/Condições, Teste de Ciclos. |
| **Caixa-Preta** | Funcional, Comportamental, Entrada-Saída | **Não** | **Partição de Equivalência**, **Análise de Valor Limite**, Tabela de Decisão, Grafo Causa-Efeito, Matriz Ortogonal. |
| **Caixa-Cinza** | Híbrida | **Parcial** | Conhece estruturas internas/algoritmos/BD, mas executa pela interface como caixa-preta. |
| **Testes Estáticos** | Sem execução do código | — | **Revisão Informal**, ***Walkthrough*** (conduzida pelo autor), **Revisão Técnica**, **Inspeção** (mais formal, com moderador e checklist). |

### B) Tipos de Teste Que Mais Caem (Tabela Anti-Confusão!)

| Tipo de Teste | Objetivo Central | Pegadinha Clássica |
| :--- | :--- | :--- |
| **Regressão** | Reexecutar testes após mudanças/correções para garantir que **não surgiram novos defeitos em funcionalidades já existentes**. | Não confundir com **Comparação (*Back-to-Back*)**, que compara **duas versões diferentes** com a mesma entrada. |
| **Fumaça (*Smoke*)** | Verificação rápida inicial para checar se o build roda e faz o básico (expõe erros impeditivos / *showstoppers*). | Não é demorado nem exaustivo! |
| **Desempenho (*Performance*)** | Mede tempo de resposta, *throughput*, escalabilidade e estabilidade sob carga. | Gênero que engloba Carga e Estresse. |
| **Carga (*Load*)** | Avalia o sistema sob a **carga especificada/acordada** (dentro dos limites esperados). | **Carga** = limite especificado; **Estresse** = **além** dos limites até o ponto de ruptura! |
| **Estresse (*Stress*)** | Submete o sistema a condições **anormais/extremas** além da capacidade para ver como falha/recupera. | Bancas adoram trocar Carga por Estresse. |
| **Recuperação** | Força o software a falhar e verifica se ele **retoma o processamento normal** adequadamente. | Foco na retomada após pane. |
| **Segurança / *Pentest*** | Identifica vulnerabilidades e falhas de proteção (*white-box*, *black-box*, *gray-box*). | — |
| **Usabilidade** | Facilidade de uso, interface e experiência do usuário. | Não exige laboratório obrigatório. |

---

## 5. 🚨 Raio-X FAPEC (Pegadinhas Clássicas do Tema)

1. **100% de cobertura de código = zero bugs (ERRADO!):** Cobertura mede apenas linhas/ramos executados; nunca prova ausência de defeitos (Dijkstra!).
2. **Trocar *Stub* (Top-Down / respostas prontas) por *Driver* (Bottom-Up / chama módulo) ou *Mock* (verifica chamadas).**
3. **Trocar Teste de Carga (carga esperada/acordada) por Teste de Estresse (além dos limites / ponto de ruptura).**
4. **Trocar Teste Alfa (equipe interna / ambiente do desenvolvedor) por Teste Beta (usuários externos / ambiente real).**
5. **Dizer que os testes só começam após a codificação (ERRADO!):** Pelo princípio do *Teste Antecipado*, o planejamento de testes começa já na fase de **requisitos**.

---

## 6. ✅ Questões-Modelo Resolvidas do PDF *(Inéditas Frente ao Caderno)*

### Modelo 01 — Os 4 Níveis Clássicos de Teste *(CESGRANRIO / IPEA — 2024 — págs. 220–221)*
> Quatro níveis de teste são importantes de serem considerados em projetos de software. Esses quatro níveis são:
- **Gabarito: E** → **unidade, integração, sistema e aceitação**.
- **Análise:** Acessibilidade, usabilidade, desempenho e funcionais são *tipos/atributos de qualidade*, não os 4 níveis clássicos.

### Modelo 02 — Atributo de Testabilidade: Observabilidade *(FGV / TJ-MS — 2024 — págs. 348–349)*
> Uma característica de um software testável é que os estados do software devem ser visíveis e podem ser consultados durante a execução. Essa característica é chamada de:
- **Gabarito: D** → **observabilidade**.
- **Análise:** *Controlabilidade* = controlar entradas/estados; *Operabilidade* = facilidade de operar; *Observabilidade* = ver e consultar os estados em execução.

### Modelo 03 — Teste de Carga × Estresse × Usabilidade *(CESGRANRIO / BANESE — 2025 — pág. 220)*
> Avaliar o limite de capacidade do sistema e como ele se comporta sob pressão, considerando tempo de resposta e escalabilidade:
- **Gabarito: B** → **carga**.
- **Análise:** As demais opções (*acessibilidade, segurança, usabilidade, vulnerabilidade*) não avaliam capacidade/tempo de resposta/escalabilidade.

### Modelo 04 — JUnit, Mockito e Cobertura de Código *(FCC / TRT-2ª Região — 2025 — pág. 338)*
> Considerando cobertura de código, testes unitários, integração, funcionais e JUnit/Mockito:
- **Gabarito: E** → *"o uso conjunto de JUnit e Mockito permite criar testes unitários eficazes, simulando comportamentos de dependências externas para isolar a unidade testada."*
- **Análise:** A letra `D` cai na pegadinha clássica de Dijkstra (*"100% de cobertura garante sistema livre de erros"* ❌).

---

## 7. 🎯 Roteiro Prático no PDF (`Modo ⚡ Estudo Reverso — Fast-Track`)

1. **PDF Principal (`431 págs`):** [3 Teste de software.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/3%20Teste%20de%20software%20%28funcional%20e%20de%20unidade%29_%20estrat%C3%A9gias%20de%20testes_%20ambiente%20de%20testes_%20planejamento%20de%20testes_%20execu%C3%A7%C3%A3o%20de%20testes.pdf)
2. **Mapa Mental (`8 págs`):** [3.2 Testes de Software — Mapa Mental.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/Teste%20de%20software%20%28funcional%20e%20de%20unidade%29_%20estrat%C3%A9gias%20de%20testes_%20ambiente%20de%20testes_%20planejamento%20de%20testes_%20execu%C3%A7%C3%A3o%20de%20testes/3.2%20Testes%20de%20Software%20-%20Mapa%20Mental%20-%20Tecnologia%20da%20Informa%C3%A7%C3%A3o%20-%20Diego%20Carvalho%20-%20Testes%20de%20Software.pdf)
3. **O que ler / pular:** **Proibido ler as `págs. 4–150` linearmente!** Passe os olhos no Mapa Mental (`5 min`) e ataque direto o [[Dia-20-09.12-Testes-de-Software|📝 Caderno de Questões ES-03 (Dia 20)]]. Use o Resumo (`págs. 151–197`) apenas para consultar pontos específicos de dúvida.

---

## 📊 Resultado da Prática de Questões (`09/12` a `18/12/2026`)

- **Dia 0 (`09/12`):** **`10/10` (`100,0%` 🟢)** no caderno [[Dia-20-09.12-Testes-de-Software|📝 Dia-20-09.12-Testes-de-Software]].
- **Revisão `R1 (+7d)` (`18/12` — ref. Dia 28):** **`10/10` (`100,0%` 🟢)** no caderno [[Dia-28-17.12-Rev-R1-ES03|🔁 Dia-28-17.12-Rev-R1-ES03]] *(gabarito completo em 10 questões da FCC)*.
- **Consolidado `ES-03`:** **`20/20` (`100,0%` 🟢)**.
