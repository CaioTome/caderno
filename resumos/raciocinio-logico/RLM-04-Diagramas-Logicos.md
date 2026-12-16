# 🚀 Ramp-Up & Guia de Decorebas — Dia 12 (`01/12/2026`) *(Dia 13 do Cronograma — Adiantado)*
## 📐 Raciocínio Lógico-Matemático (RLM) — Aula 04: Diagramas Lógicos e Proposições Quantificadas

> **🔗 Navegação Rápida:** [[Dia-12-01.12-Diagramas-Logicos|📝 Caderno de Questões (Dia 12)]] • [[Dia-19-08.12-Rev-R1-RLM04|🔁 Revisão R1 (Dia 19)]] • [[RLM-03-Equivalencias-Logicas|🚀 Anterior: RLM-03 (Equivalências)]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> 🎯 **Foco Estratégico (`TIER S` — Lógica 4/5):** Modo **`🎯 Fast-Track (68 págs) + Questões`** • PDF principal enxuto com **68 páginas** (`págs. 3–22` Teoria de Proposições Quantificadas, `págs. 23–38` Questões Comentadas 4.2, `págs. 39–46` Teoria de Diagramas Lógicos e Validade de Argumentos, `págs. 46–67` Questões Comentadas 4.4) + **Mapa Mental** de apoio (`4 págs`).
>
> ℹ️ **Auditoria Edital × PDF / Banca FAPEC:** não há divergência normativa entre Edital e PDF (Lógica Formal é atemporal). **Nenhuma questão da Fundação de Apoio à Pesquisa, ao Ensino e à Cultura (FAPEC) / Universidade Federal de Mato Grosso do Sul (UFMS) foi encontrada no PDF**; as baterias trazem **VUNESP**, **FGV**, **FCC**, **FUNDATEC**, **Instituto AOCP**, **FEPESE**, **QUADRIX**, **CESGRANRIO**, **IDECAN**, **IBADE** e **CEBRASPE**.

---

## 1. 🔓 Sentenças Abertas × Quantificadores (PDF págs. 3–10)

- **Sentença Aberta:** expressão com **variável** ou **termo indeterminado** (*"$13x = 7$"*, *"$x - 3 = 4$"*, *"Ela é bonita"*). Não pode ser julgada como Verdadeira (V) ou Falsa (F), logo **não é proposição**.
  - *Pegadinha algébrica (VUNESP 2019, pág. 3):* em `$3x + 4 - x - 3 - 2x = 0$` ou `$0x = 5$`, a variável se anula (`1 = 0` e `0 = 5`), virando **proposição falsa** (sentença fechada), e **não** sentença aberta!
- **Como transformar Sentença Aberta em Proposição (Fechada):**
  1. **Atribuir valor** à variável (`20 + 10 = 50` → proposição falsa).
  2. **Aplicar um Quantificador:**

| Tipo | Símbolo | Palavras-Chave na Prova | Exemplo |
| :--- | :---: | :--- | :--- |
| **Quantificador Universal** | $\forall$ | **Todo(s)**, **toda(s)**, **qualquer (que seja)**, **para todo**, **nenhum(a)** *(universal negativo)* | *"Qualquer hotel tem plano."* / *"Nenhuma cobra voa."* |
| **Quantificador Existencial** | $\exists$ | **Existe (um/algum)**, **algum(a/s)**, **pelo menos um**, **ao menos um**, **há** | *"Algum restaurante está aberto."* |

---

## 2. 🚫 Negação de Proposições Quantificadas (PDF págs. 10–19 e Mapa Mental)

> **Regra Única (2 passos obrigatórios):**
> **1º)** **Troque o tipo de quantificador** (`Universal ↔ Existencial`) **+** **2º)** **Negue o predicado** *(transformando afirmação em negação ou negação em afirmação)*.

| Proposição Original | Classificação (Forma) | Negação Correta (`2 passos`) | Armadilha Mortal (ERRADA!) |
| :--- | :---: | :--- | :--- |
| **Todo $A$ é $B$** | Universal Afirmativa (`A`) | **Algum / Existe / Pelo menos um $A$ NÃO é $B$** *(Particular Negativa — `O`)* | ❌ *"Nenhum $A$ é $B$"* / *"Todo $A$ não é $B$"* |
| **Nenhum $A$ é $B$** *(≡ Todo $A$ não é $B$)* | Universal Negativa (`E`) | **Algum / Existe / Pelo menos um $A$ É $B$** *(Particular Afirmativa — `I`)* | ❌ *"Todo $A$ é $B$"* |
| **Algum $A$ é $B$** | Particular Afirmativa (`I`) | **Nenhum $A$ é $B$** *(ou *"Todo $A$ não é $B$"*)* (`E`) | ❌ *"Algum $A$ não é $B$"* |
| **Algum $A$ não é $B$** | Particular Negativa (`O`) | **Todo $A$ é $B$** (`A`) | ❌ *"Nenhum $A$ é $B$"* |

### 3 Regras Blindadas de Prova (págs. 14–18 e 32–38):
1. **Mnemônico `TODO` ↔ `PEA + NÃO`:** Para negar **Todo** / **Nenhum**, nunca pule para o outro extremo universal! Troque por **P**elo menos um / **E**xiste / **A**lgum (e ajuste o *"não"*).
2. **Termos adicionais / circunstâncias NÃO mudam:** Se a frase diz *"Com óculos, todas as fotos são nítidas"*, a negação mantém *"Com óculos"* intacto: *"Com óculos, há pelo menos uma foto que não é nítida"* (nunca troque *"com"* por *"sem"*, *"dia"* por *"noite"*, *"quente"* por *"frio"*).
3. **Quantificadores ligados por `E` / `OU` (De Morgan):** Negar `(Quant₁) OU (Quant₂)` = `(Negação₁) E (Negação₂)`! Ex.: *"Todos os tênis estão sujos **ou** algumas meias estão rasgadas"* → *"Algum tênis não está sujo **e** nenhuma meia está rasgada"*.

---

## 3. 🏛️ Proposições Categóricas & Equivalências (PDF págs. 19–22 e Mapa Mental)

- **Vogais clássicas (`A, E, I, O`):** do latim ***A**ff**I**rmo* (`A` Universal Afirmativa, `I` Particular Afirmativa) e *n**E**g**O*** (`E` Universal Negativa, `O` Particular Negativa).
- **Quantidade** = Universal (`A, E`) vs. Particular (`I, O`) • **Qualidade** = Afirmativa (`A, I`) vs. Negativa (`E, O`).

### Quadrado das Oposições (Mapa Mental pág. 4 + PDF págs. 20–21):
```text
   [A] Todo S é P  ──────── Contrárias (ambas universais, qualidades ≠) ────────  [E] Nenhum S é P
         │  ╲                                                                         ╱  │
         │    ╲                                                                     ╱    │
   Subalternas  ╲───────────── Contraditórias (NEGAÇÃO EXATA!) ─────────────────╱   Subalternas
         │      ╱               (diferem em quantidade E qualidade)             ╲        │
         │    ╱                                                                   ╲      │
   [I] Algum S é P ─────── Subcontrárias (ambas particulares, qualidades ≠) ────  [O] Algum S não é P
```

### Equivalência Ouro `Todo A é B` $\leftrightarrow$ Condicional (PDF pág. 22):
- **"Todo $A$ é $B$"** $\equiv$ **"Se é $A$, então é $B$"** ($A \to B$) $\equiv$ **"Se não é $B$, então não é $A$"** ($\sim B \to \sim A$, contrapositiva!).
  - *Exemplo (FGV 2017):* *"Todo baiano é um homem feliz"* $\equiv$ *"Um homem que não é feliz não é baiano"*.
- ⚠️ **Proibido inverter:** **"Todo $A$ é $B$" NÃO equivale a "Todo $B$ é $A$"!**
- ⚠️ **"Nem todo $A$ é $B$"** significa **"Algum $A$ não é $B$"** (e não *"Nenhum $A$ é $B$"*).

---

## 4. ⭕ Diagramas Lógicos & Validade de Argumentos (PDF págs. 39–46)

```text
1. "Todo A é B"           2. "Nenhum A é B"        3. "Algum A é B"         4. "Algum A não é B"
   (Subconjunto)             (Conjuntos Disjuntos)    (Intersecção ≠ ∅)       (Parte de A fora de B)
  ┌───────────┐             ┌─────┐     ┌─────┐      ┌─────┬───┬─────┐       ┌─────┬───┬─────┐
  │  B        │             │  A  │     │  B  │      │  A  │ ● │  B  │       │ A ● │   │  B  │
  │  ┌─────┐  │             └─────┘     └─────┘      └─────┴───┴─────┘       └─────┴───┴─────┘
  │  │  A  │  │                                          (tem elemento!)      (tem elemento fora!)
  │  └─────┘  │
  └───────────┘
```

### Protocolo para Resolver Qualquer Questão de Diagramas Sem Errar:
1. **Desenhe o caso mais amplo/neutro primeiro**, marcando com um ponto (`●`) onde existe certeza de haver elemento (ex.: *"Algum A é B"* garante um `●` na intersecção; *"Ana estuda em Vacaria"* põe `● Ana` dentro de `Estudam em Vacaria`).
2. **Teste a alternativa em MÚLTIPLOS diagramas válidos** *(PDF págs. 53–58)*:
   - Uma conclusão só é **necessariamente verdadeira** se ela se sustentar em **TODOS** os desenhos que respeitam as premissas!
   - Se você conseguir desenhar **um único diagrama** que obedece ao enunciado e **derruba** a alternativa (ex.: no desenho alternativo todo $C$ está dentro de $B$, ou $A$ e $M$ estão disjuntos), essa alternativa é apenas *possível*, e **não** conclusão válida!
3. **"Todo $A$ é $B$" admite $A = B$?** Na lógica de conjuntos, sim ($A \subseteq B$), embora na prova quase sempre haja elementos de $B$ fora de $A$. Nunca conclua *"algum B não é A"* apenas porque *"Todo A é B"*!

---

## 5. 🚨 Raio-X FAPEC (Pegadinhas Clássicas do Tema)

1. **Trocar `Todo` por `Nenhum` (e vice-versa) na negação:** A armadilha nº 1 do país em Diagramas (`Todo` nega com `Algum... não`; `Nenhum` nega com `Algum... é`).
2. **Inverter sujeito e predicado em `Todo A é B`:** Afirmar que *"Todo $B$ é $A$"* ou *"Se não é $A$, então não é $B$"* (inversa inválida!).
3. **Confundir possibilidade com necessidade:** Em *"Alguns médicos são professores e todo professor é funcionário público"*, os médicos *podem* estar todos dentro de funcionários públicos ou não — só é **necessário** o que vale nos dois desenhos (ex.: *"algum médico é funcionário público"*).
4. **Alterar termos circunstanciais ou usar antônimo na negação:** Trocar *"com óculos"* por *"sem óculos"* ou negar *"bom"* como *"mau"* sem necessidade (só aceite antônimo se não houver *"não é bom"* nas alternativas, como na questão AOCP pág. 34).

---

## 6. ✅ Questões-Modelo Resolvidas do PDF

### Modelo 01 — Negação com Circunstância Adicional *(FGV / CM Taubaté-SP — 2022 — pág. 17)*
> O avô de Luciano disse: *“Com óculos, todas as fotos são nítidas.”* Se essa frase é FALSA é correto concluir que:
- **Gabarito: D** → *"com óculos há, pelo menos, uma foto que não é nítida."*
- **Análise:** Circunstância (*"com óculos"*) é preservada (`A` e `C` eliminadas). Troca *"todas"* por *"há, pelo menos, uma"* e nega *"são nítidas"* para *"não é nítida"*. (`B` e `E` mantêm universal).

### Modelo 02 — Equivalência de Universal via Contrapositiva *(FGV / MP-BA — 2017 — pág. 22)*
> Considere a afirmação: *“Todo baiano é um homem feliz”*. Uma afirmação logicamente equivalente é:
- **Gabarito: B** → *"Um homem que não é feliz não é baiano"*
- **Análise:** *"Todo baiano é feliz"* $\equiv$ `Baiano → Feliz` $\equiv$ `~Feliz → ~Baiano` (contrapositiva). A letra `A` comete a recíproca falsa (*"Todo homem feliz é baiano"*).

### Modelo 03 — Diagramas Lógicos: Necessário vs. Possível *(VUNESP / Pref. Ferraz de Vasconcelos — 2020 — pág. 42)*
> Em determinado município, alguns médicos são professores e todo professor é funcionário público. Sendo assim, é correto afirmar que:
- **Gabarito: E** → *"existe funcionário público que não é médico"* *(segundo o comentário da pág. 43: o diagrama mostra professores/funcionários fora de médicos — na questão da banca, era a única não refutada por exclusões diretas, embora no rigor de conjuntos $M \supseteq FP$ pudesse ocorrer se $FP = M \cap P$; atenção: `A`, `B`, `C`, `D` são claramente refutadas por *"todo FP é M"*, *"todo M é FP"* e *"não existe M que é FP"*).*

### Modelo 04 — Validade de Argumento por Conjuntos Disjuntos *(Instituto AOCP / PC-ES — 2018 — pág. 44)*
> Assinale a alternativa que apresenta um argumento lógico válido:
- **Gabarito: A** → *"Todos os mamutes estão extintos e não há elefantes extintos, logo nenhum elefante é um mamute."*
- **Análise:** `Mamutes ⊂ Extintos` e `Elefantes ∩ Extintos = ∅` $\implies$ `Elefantes ∩ Mamutes = ∅`. As letras `B` (*"Jonas não é menina, logo não joga vôlei"* — negação do antecedente) e `D` (*"Paulo não é corrupto, logo é policial"*) são falácias clássicas.

---

## 7. 🎯 Roteiro Prático no PDF (`Modo 🎯 Fast-Track + Questões`)

1. **PDF Principal (`68 págs`):** [4 Diagramas Lógicos.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/4%20Diagramas%20L%C3%B3gicos.pdf)
2. **Mapa Mental (`4 págs`):** [4.1 Proposições Quantificadas — Mapa Mental.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/Diagramas%20L%C3%B3gicos/4.1%20Proposi%C3%A7%C3%B5es%20Quantificadas%20-%20Mapa%20Mental%20-%20Racioc%C3%ADnio%20L%C3%B3gico%20-%20Estrategia%20academy%20-%20Diagramas%20L%C3%B3gicos.pdf)
3. **O que ler / pular:**
   - **Pule** a leitura linear das `págs. 3–22` e `39–45` (este Ramp-Up já condensa 100% da teoria e do Mapa Mental; consulte apenas o **Quadrado das Oposições** no Mapa Mental se quiser o visual).
   - **Ataque direto:** resolva primeiro as **10 questões `A–E`** selecionadas em [[Dia-12-01.12-Diagramas-Logicos|📝 Caderno de Questões RLM-04 (Dia 12)]].
   - **Reforço no PDF (se necessário):** baterias **4.2** (`págs. 23–38`) e **4.4** (`págs. 46–67`), além dos PDFs extras de Quadrix da pasta de apoio.
4. **Meta de hoje:** fechar **10 questões de `RLM-04`** + as **15 questões misturadas de `RLM-01/02/03`** ([[Dia-12-01.12-Rev-RLM01-02-03|🔁 Revisão Lógica I–III]]).

---

## 📊 Resultado da Prática de Questões (`01/12/2026` — Dia 12 Real)

- **Caderno:** [[Dia-12-01.12-Diagramas-Logicos|📝 Dia-12-01.12-Diagramas-Logicos]]
- **Placar (`Dia 0` — `01/12`):** **`10/10` (`100,0%`)** — gabarito completo na estreia (`Q01–Q10` certas).
- **Revisão `R1 (+7d)` (`08/12`):** **`10/10` (`100,0%`)** no caderno [[Dia-19-08.12-Rev-R1-RLM04|🔁 Dia-19-08.12-Rev-R1-RLM04]].
- **Revisão `R2 (+15d)` (`16/12` — Dia 27 Real):** **`10/10` (`100,0%`)** no caderno [[Dia-27-16.12-Rev-R2-RLM04|🔁 Dia-27-16.12-Rev-R2-RLM04]] *(gabarito completo em sentenças abertas × fechadas, quantificadores `∀`/`∃`, negação de universais e continência/inclusão)*.
- **Consolidado `RLM-04`:** **`30/30` (`100,0%`)** 🟢 — disciplina fechada com excelência até a `R3`.
- **Próximo passo (`R1 +7d — 08/12`):** manter atenção em contrapositivas com quantificadores (`Q06`) e silogismos com *"nem todo"* (`Q09`) em baterias inéditas.
