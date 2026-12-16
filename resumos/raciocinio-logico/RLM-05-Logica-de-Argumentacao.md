# 🚀 Ramp-Up & Guia de Decorebas — Dia 19 (`08/12/2026`) *(Dia 20 do Cronograma — Adiantado)*
## 📐 Raciocínio Lógico-Matemático (RLM) — Aula 05: Lógica de Argumentação

> **🔗 Navegação Rápida:** [[Dia-19-08.12-Logica-de-Argumentacao|📝 Caderno de Questões (Dia 19)]] • [[RLM-04-Diagramas-Logicos|🚀 Anterior: RLM-04 (Diagramas Lógicos)]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> 🎯 **Foco Estratégico (`🔥 TIER S` — Fecha o Núcleo de Lógica Formal `01→02→03→04→05`!):** Modo **`⚡ Estudo Reverso + Questões`** • O PDF principal tem **226 páginas**:
> - **`5.1` Conectivos Lógicos — Questões Clássicas:** `págs. 3–25` *(Resumo nas `págs. 3–4`)*
> - **`5.2` Questões Comentadas (Clássicas):** `págs. 26–62`
> - **`5.3` Argumentos Dedutivos (Teoria Completa):** `págs. 63–131` *(Resumo completo nas `págs. 64–69`)*
> - **`5.4` Questões Comentadas (Argumentos):** `págs. 132–169`
> - **`5.5` Questões Extras Comentadas (Multibancas):** `págs. 170–226`
> - **Mapa Mental de Apoio:** `5 páginas` resumindo os 4 passos clássicos, os métodos de verificação e as 5 regras de inferência.
>
> ℹ️ **Auditoria Edital × PDF / Banca FAPEC:** não há divergência normativa entre Edital e PDF (Lógica Formal é atemporal). **Nenhuma questão da Fundação de Apoio à Pesquisa, ao Ensino e à Cultura (FAPEC) / Universidade Federal de Mato Grosso do Sul (UFMS) foi encontrada no PDF**; as baterias trazem **VUNESP**, **FGV**, **FCC**, **IBADE**, **FEPESE**, **FUNDATEC**, **Instituto AOCP**, **IBFC**, **QUADRIX**, **CESGRANRIO**, **IDECAN**, **SELECON**, **Legalle** e **CEBRASPE**.

---

## 1. ⚡ Conectivos Lógicos — Questões Clássicas (PDF págs. 3–4 e Mapa Mental pág. 1)

São questões que entregam um **conjunto de afirmações** com seus respectivos valores lógicos (em geral, todas **verdadeiras**, salvo indicação explícita de alguma **falsa**) e pedem qual proposição nas alternativas é uma **consequência necessariamente verdadeira**.

### A) Os 4 Passos Obrigatórios (Nunca Pule a Ordem!)
1. **Etapa 1 — Caçar o "Formato Fácil":** Comece pela afirmação que **trava** imediatamente os valores lógicos das proposições simples (sem ambiguidade!).
2. **Etapa 2 — Descontextualizar:** Traduza cada frase do português para letras proposicionais (`p, q, r`) e conectivos (`∧, ∨, ⊻, →, ↔`).
3. **Etapa 3 — Propagar os Valores Lógicos:** Aplique os valores descobertos nas demais afirmações *(sem assumir valores de proposições que continuam indeterminadas!)*.
4. **Etapa 4 — Testar as Alternativas:** Encontre a alternativa que resulta **obrigatoriamente verdadeira**.

### B) Os 4 "Formatos Fáceis" (Pontos de Partida Que Destravam a Questão)

| Formato Fácil Encontrado | Por que destrava na hora? | Valor Lógico Travado |
| :--- | :--- | :--- |
| **1. Proposição Simples** (`V` ou `F`) | Não há combinação alternativa. | Se `p` é `V` → `p = V`; se `~p` é `V` → `p = F`. |
| **2. Conjunção (`p ∧ q`) VERDADEIRA** | Único caso em que `∧` é `V`. | **`p = V` e `q = V`** obrigatoriamente. |
| **3. Disjunção Inclusiva (`p ∨ q`) FALSA** | Único caso em que `∨` é `F`. | **`p = F` e `q = F`** obrigatoriamente. |
| **4. Condicional (`p → q`) FALSA** | Único caso em que `→` é `F` (`V → F`). | **`p = V` e `q = F`** obrigatoriamente. |

> 💡 **Lembrete relâmpago dos 5 conectivos (PDF pág. 4):**
> - **Conjunção (`p ∧ q`):** `V` só quando **ambas `V`**.
> - **Disjunção Inclusiva (`p ∨ q`):** `F` só quando **ambas `F`**.
> - **Disjunção Exclusiva (`p ⊻ q`):** `F` quando **iguais**; `V` quando **distintas**.
> - **Condicional (`p → q`):** `F` só em **`V → F`** (`Vera Fischer`).
> - **Bicondicional (`p ↔ q`):** `V` quando **iguais**; `F` quando **distintas**.

---

## 2. 🧠 Argumentos Dedutivos: Validade × Veracidade (PDF págs. 64–81)

- **Argumento:** relação entre um conjunto de **premissas** *(também chamadas de **hipóteses**)* que dão suporte a uma **conclusão**.
- **Argumento Dedutivo:** **não produz conhecimento novo** — a conclusão apenas explicita o que já está logicamente contido nas premissas.
  - **Silogismo:** argumento dedutivo com **exatamente duas premissas e uma conclusão**.
  - **Argumento Categórico:** usa **proposições categóricas** (*Todo, Nenhum, Algum, Pelo menos um*).
  - **Argumento Hipotético:** usa **conectivos lógicos** (*Se... então, E, Ou, Se e somente se*).
- **Forma Simbólica (Condicional Associada):** $(P_1 \land P_2 \land \dots \land P_n) \to C$.

### ⚠️ A Distinção Mais Cobrada em Prova: Validade ≠ Veracidade!

- **Validade** é atributo do **argumento** (*válido* ou *inválido / sofisma / falácia formal*).
- **Veracidade** é atributo das **proposições** isoladas (*verdadeira* ou *falsa*).
- **Não há relação direta** entre a validade do argumento e a veracidade isolada das premissas ou da conclusão no mundo real!

| Premissas ($P_1, \dots, P_n$) | Conclusão ($C$) | Pode ser Argumento **VÁLIDO**? | Pode ser Argumento **INVÁLIDO**? |
| :---: | :---: | :---: | :---: |
| **Verdadeiras** | **Verdadeira** | ✅ Sim | ✅ Sim |
| **Verdadeiras** | **Falsa** | 🚫 **NUNCA!** *(proibido pela lógica!)* | ✅ Sim |
| **Falsas** | **Verdadeira** | ✅ Sim | ✅ Sim |
| **Falsas** | **Falsa** | ✅ Sim | ✅ Sim |

> 🚨 **Regra de Ouro da Tabela:**
> 1. Um argumento é **VÁLIDO** quando, **consideradas as premissas como verdadeiras**, a conclusão é **necessariamente verdadeira** (é **impossível** ter premissas `V` e conclusão `F`).
> 2. Se um argumento válido tem **conclusão falsa no mundo real**, então **pelo menos uma premissa (hipótese) é falsa**!

---

## 3. 🏛️ Silogismo Categórico: Termos, Modos, Figuras e 8 Regras (PDF págs. 65–66)

> *(Cai em questões conceituais clássicas de VUNESP, CESGRANRIO e bancas tradicionais — decoreba de vocabulário!)*

- **3 Termos do Silogismo:**
  - **Termo Maior (`T`):** aparece no **predicado da conclusão** (e na Premissa Maior).
  - **Termo Menor (`t`):** aparece no **sujeito da conclusão** (e na Premissa Menor).
  - **Termo Médio (`M`):** aparece **nas duas premissas**, mas **NUNCA entra na conclusão**.
- **Modo:** trinca formada pelas vogais categóricas `[Premissa Maior][Premissa Menor][Conclusão]` dentre `A` (Todo), `E` (Nenhum), `I` (Algum é), `O` (Algum não é).
- **As 4 Figuras (posição do Termo Médio `M`):**
  1. **1ª Figura:** `M` é **sujeito** na Maior e **predicado** na Menor (`M–T`, `t–M`).
  2. **2ª Figura:** `M` é **predicado** nas duas (`T–M`, `t–M`).
  3. **3ª Figura:** `M` é **sujeito** nas duas (`M–T`, `M–t`).
  4. **4ª Figura:** `M` é **predicado** na Maior e **sujeito** na Menor (`T–M`, `M–t`).
- **As 8 Regras de Validade do Silogismo Categórico (PDF pág. 66):**
  1. Conter **somente 3 termos** (maior, médio e menor).
  2. O **termo médio** deve ser **universal pelo menos uma vez**.
  3. O **termo médio não pode entrar na conclusão**.
  4. Nenhum termo pode ter **maior extensão na conclusão** do que nas premissas.
  5. A conclusão sempre **acompanha a premissa mais fraca** *(particular mais fraca que universal; negativa mais fraca que afirmativa)*.
  6. De **duas premissas afirmativas**, a conclusão **deve ser afirmativa**.
  7. De **duas premissas particulares**, **não há conclusão**.
  8. De **duas premissas negativas**, **não há conclusão**.

---

## 4. 🛠️ Os 6 Métodos de Verificação de Validade — Quando Usar Cada Um (PDF págs. 66–69 e 83–132)

| Método | Quando usar na hora da prova | Como aplicar em 20 segundos |
| :--- | :--- | :--- |
| **1. Diagramas Lógicos** | Argumentos **categóricos** (*Todo, Nenhum, Algum*). | Desenhe os conjuntos das premissas e cheque se a conclusão vale em **todos** os desenhos possíveis (ver [[RLM-04-Diagramas-Logicos\|RLM-04]]). |
| **2. Premissas Verdadeiras** | Há pelo menos **1 formato fácil** entre as premissas. | Assuma todas as premissas `V`, destrave pelo formato fácil e propague os valores lógicos. |
| **3. Conclusão Falsa** *(O mais rápido p/ falácias!)* | Não há formato fácil, e a conclusão é **proposição simples**, **disjunção (`∨`)** ou **condicional (`→`)**. | **Suponha `C = F`** (força `p=F`, ou `p=F e q=F`, ou `p=V e q=F`). Tente deixar **todas as premissas `V`**: **se conseguir** → **INVÁLIDO**; **se der contradição** → **VÁLIDO**. |
| **4. Tabela-Verdade** | Poucas proposições (`2` ou `3`) sem formato fácil e conclusão complexa. | Monte as linhas onde **todas as premissas são `V` simultaneamente** e veja qual alternativa é `V` em **todas** essas linhas (tautologia na condicional associada). |
| **5. Transitividade da Condicional** | Premissas são **várias condicionais (`→`)** ou disjunções `p ∨ q` conversíveis em `~p → q`. | Encadeie `A → B → C → D` (usando **contrapositiva** `p → q ≡ ~q → ~p` quando precisar alinhar pontas!). Se obtiver **`p → ~p`** ⇒ **`p` é `F`** (`~p` é `V`); se obtiver **`~p → p`** ⇒ **`p` é `V`**. |
| **6. Regras de Inferência** | Questões diretas com 2 ou 3 premissas no formato clássico. | Aplique diretamente as **5 "regras de bolso"** da tabela abaixo. |

### 📋 As 5 Regras de Inferência Clássicas ("Regras de Bolso" — Sempre Válidas!)

| Regra de Inferência | Premissas | Conclusão Válida | Exemplo Rápido / Dica |
| :--- | :--- | :---: | :--- |
| **1. *Modus Ponens*** *(Afirmação do Antecedente)* | $P_1: p \to q$ <br> $P_2: p$ | **$q$** | Se chove, molha. Choveu → Molhou. |
| **2. *Modus Tollens*** *(Negação do Consequente)* | $P_1: p \to q$ <br> $P_2: \sim q$ | **$\sim p$** | Equivale ao *Modus Ponens* na contrapositiva ($\sim q \to \sim p$). Atenção a **De Morgan** se $p$ for composto! |
| **3. Silogismo Hipotético** | $P_1: p \to q$ <br> $P_2: q \to r$ | **$p \to r$** | Efeito dominó / transitividade pura da condicional. |
| **4. Dilema Construtivo** | $P_1: p \to q$ <br> $P_2: r \to s$ <br> $P_3: p \lor r$ | **$q \lor s$** | Disjunção dos **antecedentes** gera disjunção dos **consequentes**. |
| **5. Dilema Destrutivo** | $P_1: p \to q$ <br> $P_2: r \to s$ <br> $P_3: \sim q \lor \sim s$ | **$\sim p \lor \sim r$** | Disjunção da **negação dos consequentes** gera disjunção da **negação dos antecedentes**. |

---

## 5. 🚨 Raio-X FAPEC (Pegadinhas Mortais do Tema)

1. **Falácia da Afirmação do Consequente ($p \to q, \; q \vdash p$ — INVÁLIDO!):** *"Se o servidor falha, o backup é acionado. O backup foi acionado."* → **NÃO** conclui que o servidor falhou! Como `q = V`, `p` fica **indeterminado** (`F → V` também é `V`).
2. **Falácia da Negação do Antecedente ($p \to q, \; \sim p \vdash \sim q$ — INVÁLIDO!):** *"Se estudo, passo. Não estudei."* → **NÃO** conclui que não passei (`F → V` é `V`!).
3. **Confundir Validade Formal com Verdade/Plausibilidade no Mundo Real:** *"Se a Lua é de queijo, sou astronauta. A Lua é de queijo. Logo, sou astronauta"* é **100% VÁLIDO** (forma *Modus Ponens*), mesmo com premissas absurdas!
4. **Esquecer De Morgan no *Modus Tollens* com Antecedente Composto:** Em `(f ∧ a) → m` e `~m`, concluir `~(f ∧ a)` exige transformar em **`~f ∨ ~a`** (e **NÃO** `~f ∧ ~a`!).
5. **Atalho Booleano sem Checar Indeterminação:** Nunca atribua `V` ou `F` a uma letra que só aparece em antecedente com consequente `V` ou em consequente com antecedente `F` — a alternativa que disser *"não é possível afirmar"* pode ser o gabarito!

---

## 6. ✅ Questões-Modelo Resolvidas do PDF *(Todas Inéditas Frente ao Caderno)*

### Modelo 01 — Cadeia de Condicionais com Proposição Simples Negativa *(FUNDATEC / Pref. Campo Bom-RS — 2023 — pág. 10)*
> Se Laura canta, então Luciana fecha a porta do seu quarto. Se Luciana fecha a porta do seu quarto, então Marcos assiste televisão na sala. Se Marcos assiste televisão na sala, então Júlio cozinha o jantar. Se Júlio cozinha o jantar, então Sandra faz as tarefas escolares. Se Sandra faz as tarefas escolares, então sua mãe Cláudia lê um livro. Ora, a mãe de Sandra, Cláudia, não lê um livro, pode-se afirmar que:
> - `A)` Laura canta e Luciana não fecha a porta do seu quarto.
> - `B)` Marcos não assiste televisão na sala.
> - `C)` Sandra faz as tarefas escolares.
> - `D)` Luciana fecha a porta do seu quarto.
> - `E)` Júlio não cozinha o jantar e Marcos assiste televisão na sala.
- **Gabarito: B**
- **Análise:** Ataque o formato fácil `~c` (`V`, logo `c = F`). Como toda a cadeia `a → u → m → j → s → c` é verdadeira e o último consequente `c` é `F`, aplicando *Modus Tollens* de trás para frente, **todas** as letras (`s, j, m, u, a`) são obrigadas a ser **`F`** (para evitar `V → F`). Logo, `~m` (*"Marcos não assiste televisão na sala"*) é `V`. As letras `A` e `E` falham por trazerem `a` e `m` verdadeiros numa conjunção.

### Modelo 02 — Disjunções Inclusivas (`∨`) + Proposição Simples Negativa *(FGV / SEFAZ-ES — 2021 — pág. 12)*
> Valter fala sobre seus hábitos no almoço:
> - Como carne ou frango.
> - Como legumes ou não como carne.
> - Como macarrão ou não como frango.
> - Certo dia, no almoço, Valter não comeu macarrão.
> É correto afirmar que, nesse dia, Valter:
> - `A)` comeu frango e carne. / `B)` não comeu frango nem carne. / `C)` comeu carne e não comeu legumes. / `D)` comeu legumes e carne. / `E)` não comeu frango nem legumes.
- **Gabarito: D**
- **Análise:** Formato fácil: `~m = V` (`m = F`). Na 3ª afirmação (`m ∨ ~f = V`), como `m = F`, então `~f = V` (`f = F`: não comeu frango). Na 1ª (`c ∨ f = V`), como `f = F`, então `c = V` (comeu carne). Na 2ª (`l ∨ ~c = V`), como `~c = F`, então `l = V` (comeu legumes). Conclusão verdadeira: **`l ∧ c`** (*comeu legumes e carne*).

### Modelo 03 — Validade × Veracidade das Hipóteses *(Instituto AOCP / PM-PE — 2024 — pág. 153)*
> A partir de uma série de dados, foi estabelecido um conjunto de hipóteses que apontavam para um evento sísmico global. Entretanto tal evento sísmico não ocorreu. Nesse caso, deve-se concluir corretamente que:
> - `A)` todas as hipóteses do conjunto são falsas.
> - `B)` pelo menos uma hipótese do conjunto é falsa.
> - `C)` pelo menos uma hipótese do conjunto é verdadeira.
> - `D)` a maioria das hipóteses do conjunto é falsa.
> - `E)` a maioria das hipóteses do conjunto é verdadeira.
- **Gabarito: B**
- **Análise:** Se o argumento é válido e a conclusão é **falsa** no mundo dos fatos, é **impossível** que todas as premissas (hipóteses) sejam verdadeiras (pois argumento válido nunca tem premissas todas `V` e conclusão `F`). Basta que **pelo menos uma** hipótese seja falsa para impedir a combinação proibida `V → F`.

### Modelo 04 — Validade Formal × Plausibilidade *(FCC / TRT-15 — 2018 — págs. 218–220)*
> Considere os dois argumentos a seguir:
> `I.` Se Ana Maria nunca escreve petições, então ela não sabe escrever petições. Ana Maria nunca escreve petições. Portanto, Ana Maria não sabe escrever petições.  
> `II.` Se Ana Maria não sabe escrever petições, então ela nunca escreve petições. Ana Maria nunca escreve petições. Portanto, Ana Maria não sabe escrever petições.  
> Comparando a validade formal dos dois argumentos e a plausibilidade das primeiras premissas de cada um, é correto concluir que: *(gabarito: E)*
- **Gabarito: E** → *"o argumento I é válido e o argumento II é inválido, mesmo que a primeira premissa de II seja mais plausível que a de I."*
- **Análise:**
  - **Argumento I:** `n → s`, `n ⊢ s` (**Modus Ponens** → **Válido**!).
  - **Argumento II:** `s → n`, `n ⊢ s` (**Falácia da Afirmação do Consequente** → **Inválido**! Pelo método da conclusão falsa: `s = F` e `n = V` deixam `F → V = V` e `n = V` com conclusão `F`).
  - **Plausibilidade** entra no campo da *verdade material* da premissa: no mundo real, é mais plausível que quem não sabe escrever nunca escreva (`s → n`) do que quem nunca escreve não saiba escrever (`n → s`), mas isso **não altera** a validade lógica formal.

---

## 7. 🎯 Roteiro Prático no PDF (`Modo ⚡ Estudo Reverso + Questões`)

1. **PDF Principal (`226 págs`):** [5 Lógica de Argumentação.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/5%20L%C3%B3gica%20de%20Argumenta%C3%A7%C3%A3o.pdf)
2. **Mapa Mental (`5 págs`):** [5.1 Conectivos Lógicos — Mapa Mental.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/L%C3%B3gica%20de%20Argumenta%C3%A7%C3%A3o/5.1%20Conectivos%20L%C3%B3gicos%20-%20Quest%C3%B5es%20Cl%C3%A1ssicas%20-%20Mapa%20Mental%20-%20Racioc%C3%ADnio%20L%C3%B3gico%20-%20Estrategia%20academy%20-%20L%C3%B3gica%20de%20Argumenta%C3%A7%C3%A3o.pdf)
3. **O que ler / pular:**
   - **Pule** a leitura linear das `págs. 5–25` e `70–131` (o Ramp-Up + Mapa Mental condensam 100% da teoria; passe os olhos apenas nos **Resumos** das `págs. 3–4` e `64–69` se quiser revisar algo).
   - **Ataque direto (Bloco 2):** resolva as **10 questões inéditas `A–E`** em [[Dia-19-08.12-Logica-de-Argumentacao|📝 Caderno de Questões RLM-05 (Dia 19)]] **e** as **2 revisões programadas de hoje**: [[Dia-19-08.12-Rev-R2-GTI04|🔁 R2 MPS.BR (`GTI-04`)]] + [[Dia-19-08.12-Rev-R1-RLM04|🔁 R1 Diagramas Lógicos (`RLM-04`)]].
   - **Reforço no PDF (se necessário):** baterias `5.2` (`págs. 26–62`), `5.4` (`págs. 132–169`) e `5.5` (`págs. 170–226`).

---

## 📊 Resultado da Prática de Questões (`08/12` a `16/12/2026`)

- **Dia 0 (`08/12`):** **`5/5` (`100,0%`)** (`Q01–Q05` do caderno inicial; bateria longa pausada).
- **Revisão `R1 (+7d)` (`16/12` — Dia 27 Real):** **`10/10` (`100,0%`)** no caderno [[Dia-27-16.12-Rev-R1-RLM05|🔁 Dia-27-16.12-Rev-R1-RLM05]] *(gabarito completo em cadeias de condicionais, Modus Tollens/Ponens, disjunções, validade de argumentos `I/II/III` e dedução de falsidade)*.
- **Consolidado `RLM-05`:** **`15/15` (`100,0%`)** 🟢.
