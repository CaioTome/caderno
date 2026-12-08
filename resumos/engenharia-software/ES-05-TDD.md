# 💻 Resumo de Ramp-Up — ES-05: Test-Driven Development (TDD)

> **Disciplina:** Engenharia de Software (`TIER S` — Conhecimentos Específicos, Peso 2,5 no Edital UFMS)  
> **Aula / Fonte:** `5 Test-Driven Development (TDD).pdf` (`59 págs` — Estratégia Concursos) • *0 questões FAPEC no PDF; abordagem multibancas (FGV, FCC, CEBRASPE, VUNESP, FAURGS, IADES).*  
> **Sessão:** Dia 23 Real (`12/12/2026` — Sábado)  
> **🔗 Navegação Rápida:** [[Dia-23-12.12-TDD|📝 Caderno ES-05 (10q)]] • [[ES-03-Testes-de-Software|🚀 Resumo ES-03 (Testes)]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PLANO_REVISAO|🔄 Plano de Revisão]]

---

## 🎯 1. Radar da Banca & Conceito Essencial

> 🚨 **PEGADINHA Nº 1 DE PROVA:**  
> O **TDD (Test-Driven Development / Desenvolvimento Guiado por Testes)** **NÃO é uma técnica/metodologia de testes** — trata-se de uma **abordagem de DESENVOLVIMENTO de software** (ou **técnica de programação**) que intercala testes e codificação em ciclos curtos e incrementais!

- **Origem e escopo:** popularizado por **Kent Beck** como parte dos métodos ágeis (especialmente **XP — *Extreme Programming***, prática *Test-First*), **MAS PODE SER USADO TAMBÉM em processos tradicionais / dirigidos a planos** (*Sommerville*)!
- **Regra central:** desenvolve-se o código de forma **incremental** em pequenos blocos, sempre escrevendo o **teste automatizado (geralmente teste unitário)** **ANTES** do código de produção. Não se avança para o próximo incremento enquanto o código atual não passar no teste.
- **Nível de teste predominante:** rotina diária focada em **testes unitários** (e eventualmente integração/aceitação) — **NÃO** em testes de homologação!

---

## 🔄 2. O Ciclo Red – Green – Refactor (Coração do TDD)

```mermaid
flowchart LR
    R["🔴 RED<br/>Escrever teste que FALHA<br/>(funcionalidade ainda não existe)"] --> G["🟢 GREEN<br/>Escrever o MÍNIMO de código<br/>para o teste PASSAR"]
    G --> F["🔵 REFACTOR<br/>Melhorar o código e eliminar<br/>redundâncias SEM alterar comportamento"]
    F --> R
```

| Etapa | Cor | O que acontece na prática | Detalhe de Prova (Pegadinha!) |
| :--- | :---: | :--- | :--- |
| **1. Vermelho** | 🔴 **RED** | Identifica-se um pequeno incremento e escreve-se um **teste automatizado** que **DEVE FALHAR** (pois o recurso ainda não foi implementado). | Pode-se escrever inclusive testes que **nem compilam** inicialmente (erro de compilação = falha válida na etapa vermelha — *FGV*). A falha é **proposital** para provar que o teste agrega algo ao conjunto. |
| **2. Verde** | 🟢 **GREEN** | Implementa-se apenas o **código mínimo necessário** para fazer o teste (e todos os anteriores) **passarem**. | Foco em **fazer passar rápido**, não em perfeição arquitetural ainda. |
| **3. Refatoração** | 🔵 **REFACTOR** | Limpa-se o código, elimina-se **duplicação/redundância**, reduz-se acoplamento e aumenta-se coesão, **sem adicionar novas funcionalidades**, rodando todos os testes novamente para garantir que continuam verdes. | É sempre a **última atividade** da iteração (nunca a primeira!). **NÃO tolera duplicação** — pelo contrário, visa eliminá-la! |

### Sequência Expandida (Sommerville — 5 Etapas)
1. **Identificar** um pequeno incremento de funcionalidade.
2. **Escrever** o teste automatizado para esse incremento.
3. **Executar** o teste junto com todos os demais (o novo teste **falha**).
4. **Implementar** a funcionalidade, **refatorar** e executar novamente até todos os testes passarem.
5. **Avançar** para a próxima parte da funcionalidade.

---

## ✅ 3. Benefícios, Limitações, Ferramentas e Modelo FIRST

### 3.1 Os 4 Benefícios Clássicos (Sommerville)
1. **Cobertura de código:** em princípio, todo segmento de código escrito tem pelo menos um teste associado; defeitos são encontrados cedo.
2. **Testes de regressão baratos e rápidos:** a suíte automatizada cresce junto com o sistema e pode ser reexecutada a cada mudança por custo quase zero (manualmente seria inviável/caro).
3. **Depuração simplificada:** quando um teste falha, o defeito está quase certamente no código recém-escrito — quase dispensa depuradores complexos.
4. **Documentação viva do sistema:** os próprios testes descrevem o que o código deve fazer, facilitando a leitura e manutenção.

*Outros ganhos:* **feedback rápido**, código mais **limpo, modular, coeso e menos acoplado**, e apoio direto às práticas de XP (**Test-First** e **Refactoring**).

### 3.2 Limitações do TDD (Cai Muito em Questão de Exceção!)
- **Sistemas legados grandes / reuso de componentes:** difícil aplicar TDD puro sem antes criar testes para o sistema como um todo.
- **Sistemas *multi-threaded* (concorrentes):** intercalação não determinística de *threads* pode gerar resultados diferentes entre execuções.
- **NÃO substitui o Teste de Sistema:** ainda é necessário validar requisitos dos *stakeholders*, desempenho, confiabilidade e ausência de comportamentos indesejados.
- **Compreensão incompleta do problema:** se o programador não entende o que o código deve fazer (ex.: esquecer de testar divisão por zero), o TDD não cria magicamente esse requisito.

### 3.3 Ferramentas & Modelo FIRST
- **Frameworks xUnit (testes unitários automatizados):** `JUnit` (Java), `TestNG` (Java), `NUnit` (.NET), `PHPUnit` (PHP), `PyUnit` / `unittest` (Python), `CUnit` (C), `Jasmine` (JS).
- **Modelo FIRST** para bons testes unitários no TDD:
  - **F**ast (Rápidos)
  - **I**solated / Independent (Isolados)
  - **R**epeatable (Repetíveis)
  - **S**elf-verifying (Autoverificáveis — passam ou falham sem inspeção manual)
  - **T**imely (Oportunos — escritos no momento certo, *antes* do código de produção)

---

## 🤝 4. Variação Cobrada em Prova: ATDD (*Acceptance Test-Driven Development*)

| Aspecto | TDD | ATDD |
| :--- | :--- | :--- |
| **Foco principal** | Design de código e qualidade interna | **Comunicação e colaboração** entre cliente/negócio, devs e testadores |
| **Tipo de teste** | **Testes unitários** (perspectiva do desenvolvedor) | **Testes de aceitação** (perspectiva do **usuário / cliente**) |
| **Objetivo** | Guiar a implementação incremental de unidades de código | Capturar **requisitos em exemplos concretos** e garantir acordo sobre o comportamento esperado antes da iteração/sprint |

---

## 🧪 5. Modelos Resolvidos (Direto do PDF)

### Modelo 1 — Definição e Papel dos Testes de Unidade *(UFRRJ — Técnico em TI)*
> **Enunciado:** Os testes de unidade têm papel central na metodologia de implementação dirigida por testes, popularizada pelo processo XP e adotada em outros métodos. Esses testes são criados primeiro, exercitando o contrato de cada operação implementada pelos métodos. Em seguida, o código dos métodos é escrito para cumprir os contratos e, portanto, passar nos testes de unidade. Esse cenário corresponde à abordagem:  
> **A)** TDD. | **B)** MDD. | **C)** DDC. | **D)** MDE. | **E)** FDD.
>
> **Resolução:** **Gabarito A.** Testes de unidade criados *primeiro* + popularizada pelo XP + código escrito para passar nos testes = **TDD** (*Test-Driven Development*).

### Modelo 2 — TDD em Processos Dirigidos a Planos *(FAURGS / UFRGS — Técnico TI)*
> **Enunciado:** `______________` é uma abordagem para o desenvolvimento de programas em que se intercalam testes e desenvolvimento de código. [...] Essa abordagem foi introduzida como parte de métodos ágeis, mas pode ser também usada em processos de desenvolvimento dirigido a planos.  
> **A)** Desenvolvimento Guiado por Testes (TDD) | **B)** Desenvolvimento em Espiral | **C)** MDD | **D)** RUP | **E)** Teste de Sistema
>
> **Resolução:** **Gabarito A.** Definição literal de *Ian Sommerville*: TDD nasceu no contexto ágil (XP), mas **pode** ser empregado em processos dirigidos a planos!

### Modelo 3 — Momento de Elaboração dos Testes *(VUNESP / TCE-SP)*
> **Enunciado:** No Desenvolvimento Orientado a Testes (TDD), os casos de teste que definem o recurso a ser implementado devem ser elaborados:  
> **A)** assim que o código do teste estiver pronto. | **B)** antes de o código do recurso ser desenvolvido. | **C)** após o código do recurso ter sido completamente documentado. | **D)** simultaneamente com o desenvolvimento do código do recurso. | **E)** somente se o código do recurso apresentar erros.
>
> **Resolução:** **Gabarito B.** Princípio *Test-First*: os casos de teste são sempre elaborados **antes** do código de produção.

---

## ✅ Checklist Rápido Pós-Leitura
- [ ] Sei que TDD é uma **abordagem de desenvolvimento** (não de testes) e **pode** ser usada fora de métodos ágeis.
- [ ] Domino o ciclo **Red → Green → Refactor** e a ordem completa das etapas.
- [ ] Memorizei o acrônimo **FIRST**, os **4 benefícios de Sommerville** e as limitações (*multi-threaded*, legado, não substitui teste de sistema).
- [ ] Sei diferenciar **TDD** (unitário / dev) de **ATDD** (aceitação / negócio + usuário).
- [ ] Pronto para resolver o [[Dia-23-12.12-TDD|📝 Caderno ES-05 (10q)]]!
