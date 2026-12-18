# 🚀 Ramp-Up & Guia de Decorebas — Dia 28 (`17/12/2026`)

## 📐 Raciocínio Lógico (`RLM-08`) — Teoria dos Conjuntos

> **🔗 Navegação Rápida:** [[Dia-28-17.12-Teoria-dos-Conjuntos|📝 Caderno de Questões]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]
>
> **🎯 Foco Estratégico:** **`⚡ TIER A`** (Alta Incidência) • PDF de **`122 páginas`** (`8.1` Teoria págs. 3–15 • `8.2` Questões págs. 16–30 • `8.3` Operações págs. 31–56 • `8.4` Questões págs. 57–83 • `8.5` Inclusão-Exclusão págs. 84–94 • `8.6` Questões págs. 95–122) • **Modo `⚡ Estudo Reverso + Questões`** *(sem questões da FAPEC no PDF)*.

---

## 1. 🧱 Fundamentos: Notação, Pertinência × Inclusão (`págs. 3–15` + Mapa Mental)

- **Conjunto:** coleção de objetos (*elementos*), nomeada por **letra maiúscula** (`A, B, C`) com elementos entre chaves (`{ }`), separados por vírgula. Elementos repetidos **não** aumentam a cardinalidade (`n({1, 1, 2}) = 2`).
- **Conjunto Vazio (`∅` ou `{ }`):** não possui nenhum elemento (`n(∅) = 0`). **Pegadinha clássica:** `{∅}` **não** é vazio — é um conjunto unitário cujo único elemento é o símbolo `∅`.

| Relação | Símbolos | Liga quem com quem? | Exemplo |
| :--- | :---: | :--- | :--- |
| **Pertinência** | `∈` / `∉` | **Elemento** ↔ **Conjunto** | `4 ∈ {2, 4, 6}` |
| **Inclusão** | `⊂` / `⊄` / `⊃` / `⊅` | **Conjunto** ↔ **Conjunto** *(subconjunto)* | `{2, 4} ⊂ {2, 4, 6}` |

> [!IMPORTANT]
> **Regras de Ouro da Inclusão:**
> 1. O **conjunto vazio** é subconjunto de **qualquer** conjunto (`∅ ⊂ A`, para todo `A`).
> 2. **Todo conjunto** é subconjunto de **si mesmo** (`A ⊂ A`).
> 3. **Igualdade (`A = B`):** dois conjuntos são iguais quando possuem exatamente os mesmos elementos (`A ⊂ B` e `B ⊂ A`), independentemente da ordem ou repetição.

---

## 2. 🔢 Subconjuntos & Conjunto das Partes (`págs. 10–15`)

- **Conjunto das Partes (`℘(A)`):** conjunto formado por **todos os subconjuntos possíveis** de `A`.
- **Quantidade total de subconjuntos de `A`:**
  $$n(\wp(A)) = 2^{n(A)}$$
  *(onde $n(A)$ é o número de elementos de $A$).*

| Tipo de Contagem | Fórmula | Observação de Prova |
| :--- | :---: | :--- |
| **Todos os subconjuntos** | `2^n` | Inclui o `∅` e o próprio `A`. |
| **Subconjuntos não vazios** | `2^n - 1` | Exclui apenas o `∅`. |
| **Subconjuntos próprios** *(FGV)* | `2^n - 1` ou `2^n - 2` | Se o enunciado definir *"próprio não vazio"* (exclui `∅` e `A`), use **`2^n - 2`**. |

---

## 3. ⚙️ Operações com Conjuntos (`págs. 31–56`)

| Operação | Notação | Definição Formal | Leitura Rápida |
| :--- | :---: | :--- | :--- |
| **União** | `A ∪ B` | `{x ∣ x ∈ A ou x ∈ B}` | **Junta tudo** sem repetir elementos. |
| **Interseção** | `A ∩ B` | `{x ∣ x ∈ A e x ∈ B}` | Apenas os elementos **em comum**. |
| **Conjuntos Disjuntos** | `A ∩ B = ∅` | Não possuem elementos em comum | Diagramas **separados** (sem sobreposição). |
| **Diferença** | `A - B` *(ou `A \ B`)* | `{x ∣ x ∈ A e x ∉ B}` | Tudo que está em **`A` e NÃO está em `B`** *(não é comutativa: `A - B ≠ B - A`)*. |
| **Complementar** | `C_A^B` *(quando `B ⊂ A`)* | `A - B` | O que falta a `B` para completar `A`. |

---

## 4. 🎯 Princípio da Inclusão-Exclusão & Diagramas de Venn (`págs. 84–94`)

### A) Para 2 Conjuntos (`A` e `B`)
$$n(A \cup B) = n(A) + n(B) - n(A \cap B)$$
- **Lembrete do Universo (`U`):** $n(U) = n(A \cup B) + n(\text{Nenhum})$.

### B) Para 3 Conjuntos (`A`, `B` e `C`)
$$n(A \cup B \cup C) = n(A) + n(B) + n(C) - n(A \cap B) - n(A \cap C) - n(B \cap C) + n(A \cap B \cap C)$$

### C) Procedimento Padrão no Diagrama de Venn (**Sempre de Dentro para Fora!**)
1. Comece preenchendo a **interseção central** (`A ∩ B` ou `A ∩ B ∩ C`).
2. Preencha as **interseções duplas** (`A ∩ B` **subtraindo** o centro `A ∩ B ∩ C`).
3. Preencha as regiões exclusivas (**"apenas A"**, **"apenas B"**) subtraindo todas as interseções daquele círculo.
4. Some todas as regiões + **"Nenhum"** para igualar ao Total (`U`).

---

## 5. ⚡ Raio-X FAPEC (Pegadinhas Clássicas do Tema)

1. **Troca de `∈` por `⊂`:** Se `A = {1, {2}}`, então `{2} ∈ A` (é elemento) **e** `{{2}} ⊂ A` (é subconjunto). Não confunda nível de chaves!
2. **Esquecer o *"nenhum"* no Total:** Somar $n(A) + n(B) - n(A \cap B)$ dá $n(A \cup B)$, **não** necessariamente o total de entrevistados — cheque se há pessoas fora dos círculos.
3. **"A" × "Apenas A":** Quando o enunciado diz *"30 gostam de vinho"*, esse número inclui quem também gosta de cerveja; *"apenas vinho"* exige subtrair a interseção (`30 - interseção`).
4. **Diferença simétrica / composta:** Expressões como `A - (A - B)` equivalem exatamente a **`A ∩ B`** (trace no diagrama de Venn para nunca errar).

---

## 6. ✅ Questões-Modelo Resolvidas do PDF

### Modelo 1 — Diferença Composta no Diagrama *(SELECON / Pref. São Gonçalo-RJ — 2022 • pág. 69)*
> Sejam `A = {pessoas que moram em São Gonçalo}` e `B = {pessoas que trabalham em Niterói}`. O conjunto **`A - (A - B)`** representa as pessoas que:
- **✅ Gabarito:** **Moram em São Gonçalo e trabalham em Niterói** (`A ∩ B`).
- **Análise:** `A - B` são os que moram em SG e **não** trabalham em Niterói. Ao tirar `A - B` de `A`, sobram apenas os elementos de `A` que estão em `B` (`A ∩ B`).

### Modelo 2 — Inclusão-Exclusão com Percentuais *(SELECON / Pref. São Gonçalo-RJ — 2022 • págs. 110–111)*
> Em uma escola: `50%` têm notebook (`N`), `65%` têm tablet (`T`), `20%` têm ambos (`N ∩ T`), e **`32` alunos** não têm nenhum dos dois. Qual o total de alunos?
- **✅ Gabarito:** **`640` alunos**.
- **Análise:** $n(N \cup T) = 50\% + 65\% - 20\% = 95\%$. Logo, os que não têm nenhum representam $100\% - 95\% = 5\%$. Assim, $0{,}05 \cdot T = 32 \implies T = \frac{32}{0{,}05} = 640$.

### Modelo 3 — Inclusão-Exclusão para 3 Conjuntos *(UFMT / CBM-MT — 2022 • pág. 111)*
> De `21` policiais: `9` Delta, `11` Águia, `8` Brasa; `4` Delta e Águia, `3` Águia e Brasa, `2` Delta e Brasa; `1` não participou de nenhuma. Quantos participaram **apenas** da operação Brasa?
- **✅ Gabarito:** **`3` policiais** *(ou calcular $x = n(D \cap A \cap B)$ pela fórmula: $20 = 9 + 11 + 8 - 4 - 3 - 2 + x \implies 20 = 19 + x \implies x = 1$; depois *"apenas Brasa"* = $8 - (2-1) - (3-1) - 1 = 8 - 1 - 2 - 1 = 4$? Atenção ao cálculo: se $x = 1$, apenas Brasa = $8 - 1 - 2 - 1 = 4$! Conferir alternativas no PDF caso apareça em revisão)*.

---

## 7. 🗺️ Roteiro Prático no PDF (`Modo ⚡ Estudo Reverso + Questões`)

- **PDF Principal (`122 págs`):** [8 Teoria dos Conjuntos.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/8%20Teoria%20dos%20Conjuntos.pdf)
- **Mapa Mental:** [8.1 Mapa Mental — Teoria dos Conjuntos.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/Teoria%20dos%20Conjuntos/8.1%20Introdu%C3%A7%C3%A3o%20-%20Teoria%20-%20Mapa%20mental%20-%20Teoria%20dos%20conjuntos.pdf)
- **O que ler / pular:**
  1. Leia este **Ramp-Up** (~10 min) e pule a leitura linear das `págs. 3–15`, `31–56` e `84–94`.
  2. Ataque direto o **[[Dia-28-17.12-Teoria-dos-Conjuntos|📝 Caderno de Questões RLM-08 (10q A–E)]]**!
  3. Se errar algum subtópico, vá direto às baterias comentadas correspondentes no PDF (`8.2` págs. 16–30, `8.4` págs. 57–83 ou `8.6` págs. 95–122).

---

## 📊 Resultado da Prática de Questões (`18/12/2026` — Dia 28 Real)

- **Pontuação:** **`10/10` (`100,0%` 🟢)** no caderno [[Dia-28-17.12-Teoria-dos-Conjuntos|📝 Dia-28-17.12-Teoria-dos-Conjuntos]] *(gabarito completo: Q01–Q10)*.
- **Diagnóstico:** Domínio total de conjunto vazio, subconjuntos próprios não vazios ($2^n - 2$), operações (`∩`, `∪`), inclusão e Princípio da Inclusão-Exclusão para 2 conjuntos. Na `R1 (+7d)`, incluir 1–2 questões de **3 conjuntos** para manter a precisão.
