# 🚀 Ramp-Up & Guia de Decorebas — Dia 25 (14/12/2026)

**Disciplina:** Raciocínio Lógico (Básica) — **Aula 09: Conjuntos Numéricos**  
**Referência no Cronograma:** Dia 25 (`14/12/2026` • Abertura da Sprint 2 — Base Matemática 1/4)

> **🔗 Navegação Rápida:** [[Dia-25-14.12-Conjuntos-Numericos|📝 Caderno de Questões]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]

> **🎯 Foco Estratégico:** **`🧊 Base Matemática (1/4)`** | **PDF Principal:** `65 págs.` (`9.1` Introdução págs. 3–11; `9.2` Questões da Introdução págs. 12–17; `9.3` Teoria Completa + Propriedades das Operações págs. 18–36; `9.4` Questões Comentadas Multibancas págs. 37–64) | **Modo:** `⚡ Fast-Track (65 págs)` — foco em inclusão ($\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$), fechamento das 4 operações (especialmente armadilhas com irracionais), dízimas periódicas e paridade.

---

## ⚠️ Alerta Edital × PDF (Auditoria da Aula 09)

- **Escopo real do PDF:** O PDF `9 Conjuntos Numéricos.pdf` (`65 págs.`) trata **exclusivamente** de conjuntos numéricos ($\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{I}, \mathbb{R}$ e breve menção a $\mathbb{C}$), notações de subconjuntos (`*`, `+`, `-`), antecessor/sucessor, dízimas periódicas, intervalos reais, propriedades de fechamento das 4 operações e paridade.
- **MMC e MDC não constam neste PDF:** Apesar de mencionados na nota do cronograma, **MMC e MDC** não aparecem nesta aula (são tratados em frações/matemática básica na Aula `10` quando necessário). Não perca tempo procurando-os aqui.
- **Seção `9.1` (págs. 3–11) × `9.3` (págs. 18–36):** A seção `9.3` repete toda a introdução da `9.1` e adiciona o que realmente cai em prova (**fechamento das operações e paridade**, págs. 28–36). Para ganhar tempo, pule direto para as tabelas deste resumo e depois ataque o caderno de questões.
- **Questões da FAPEC no PDF:** Não há questões da banca FAPEC neste PDF; predominam `CESPE/CEBRASPE`, `FGV`, `VUNESP`, `Instituto AOCP`, `IDECAN`, `FCC`, `FUNDATEC` e `QUADRIX`.

---

## 1. 🧭 Hierarquia e Definições dos Conjuntos Numéricos *(págs. 18–27)*

```text
                         ┌───────────────────────────────────────────────┐
                         │           Números Complexos (ℂ)               │
                         │  ┌─────────────────────────────────────────┐  │
                         │  │           Números Reais (ℝ)             │  │
                         │  │  ┌───────────────────────┐  ┌────────┐  │  │
                         │  │  │  Racionais (ℚ)        │  │Irrac.  │  │  │
                         │  │  │  ┌─────────────────┐  │  │  (𝕀)   │  │  │
                         │  │  │  │  Inteiros (ℤ)   │  │  │        │  │  │
                         │  │  │  │  ┌───────────┐  │  │  │ π, e,  │  │  │
                         │  │  │  │  │Naturais(ℕ)│  │  │  │ √2, √3 │  │  │
                         │  │  │  │  │ 0,1,2,... │  │  │  │        │  │  │
                         │  │  │  │  └───────────┘  │  │  └────────┘  │  │
                         │  │  │  │  ..., -2, -1    │  │              │  │
                         │  │  │  └─────────────────┘  │  ℚ ∩ 𝕀 = ∅   │  │
                         │  │  │  0,5 ; -3/4 ; 0,333...│  ℚ ∪ 𝕀 = ℝ   │  │
                         │  │  └───────────────────────┘              │  │
                         │  └─────────────────────────────────────────┘  │
                         │  z = a + bi (i = √-1)                         │
                         └───────────────────────────────────────────────┘
```

| Conjunto | Símbolo | Quem Entra? | Regras & Pegadinhas de Prova |
| :--- | :---: | :--- | :--- |
| **Naturais** | $\mathbb{N}$ | $\{0, 1, 2, 3, 4, \dots\}$ | Sem negativos e sem "quebrados". **Zero (`0`) é o único natural sem antecessor natural.** Todos têm sucessor ($n + 1$). |
| **Inteiros** | $\mathbb{Z}$ | $\{\dots, -2, -1, 0, 1, 2, \dots\}$ | Contém $\mathbb{N}$ ($\mathbb{N} \subset \mathbb{Z}$). Todo natural é inteiro, mas nem todo inteiro é natural (negativos). |
| **Racionais** | $\mathbb{Q}$ | Todo número da forma $\frac{a}{b}$ com $a \in \mathbb{Z}$ e $b \in \mathbb{Z}^*$ ($b \neq 0$) | Inclui **inteiros** ($\mathbb{Z} \subset \mathbb{Q}$), **decimais exatos/finitos** (`0,845 = 845/1000`) e **dízimas periódicas** (`0,333... = 1/3`, `1,7454545...`). |
| **Irracionais** | $\mathbb{I}$ ou $\mathbb{R} - \mathbb{Q}$ | Decimais **infinitos e NÃO periódicos** | **Não** podem ser escritos como fração de inteiros. Clássicos: $\pi \approx 3,14159\dots$, número de Euler $e \approx 2,71828\dots$, razão áurea $\phi = \frac{1+\sqrt{5}}{2}$ e **raízes não exatas** ($\sqrt{2}, \sqrt{3}, \sqrt[3]{4}$). **Disjunto de $\mathbb{Q}$:** $\mathbb{Q} \cap \mathbb{I} = \emptyset$. |
| **Reais** | $\mathbb{R}$ | $\mathbb{Q} \cup \mathbb{I}$ | União dos racionais com os irracionais. Preenche toda a reta numérica. |
| **Complexos** *(pág. 12)* | $\mathbb{C}$ | $z = a + bi$ ($a, b \in \mathbb{R}$, $i = \sqrt{-1}$) | Todo real é complexo ($\mathbb{R} \subset \mathbb{C}$, basta $b = 0$), mas nem todo complexo é real. |

### Notações Especiais de Subconjuntos *(págs. 18, 20–21)*

| Símbolo | Significado | Exemplo | Pegadinha |
| :---: | :--- | :--- | :--- |
| **`*`** (asterisco) | **Exclui o zero (`0`)** | $\mathbb{N}^* = \{1, 2, 3, \dots\}$; $\mathbb{Z}^* = \{\dots, -1, 1, \dots\}$ | Em $\mathbb{N}^*$, o `1` não tem antecessor. |
| **`+`** (subscrito) | **Não negativos** ($\ge 0$, **inclui o `0`!**) | $\mathbb{Z}_+ = \{0, 1, 2, 3, \dots\} = \mathbb{N}$ | `0` é neutro, logo entra em $\mathbb{Z}_+$ e em $\mathbb{Z}_-$. |
| **`-`** (subscrito) | **Não positivos** ($\le 0$, **inclui o `0`!**) | $\mathbb{Z}_- = \{\dots, -2, -1, 0\}$ | Estritamente positivos = $\mathbb{Z}_+^*$; estritamente negativos = $\mathbb{Z}_-^*$. |

> **Dízima Periódica × Fração Geratriz** *(complemento rápido ao PDF, pág. 25)*:
> - **Simples** (`0,333...` ou `0,4545...`): período sobre tantos `9` quantos forem os algarismos do período → $0,\overline{3} = \frac{3}{9} = \frac{1}{3}$; $0,\overline{45} = \frac{45}{99} = \frac{5}{11}$.
> - **Composta** (`0,1222...`): $\frac{\text{(antiperíodo + período)} - \text{antiperíodo}}{\text{um } 9 \text{ por alg. do período e um } 0 \text{ por alg. do antiperíodo}} = \frac{12 - 1}{90} = \frac{11}{90}$.
> - **Cuidado clássico:** $0,999\dots = \frac{9}{9} = 1$ (é inteiro e racional!).

---

## 2. 🔒 Tabela Ouro — Fechamento das Operações *(págs. 28–36)*

> **O tópico que mais derruba candidatos!** Pergunta clássica da FAPEC/CEBRASPE/VUNESP: *"A operação entre dois elementos do conjunto $X$ resulta **SEMPRE** em um elemento de $X$?"*

| Conjunto | Adição (`+`) | Subtração (`−`) | Multiplicação (`×`) | Divisão (`÷`, divisor $\neq 0$) | Contraexemplo quando `NÃO` |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **$\mathbb{N}$** | ✅ Sempre $\mathbb{N}$ | ❌ Pode dar $\mathbb{Z}_-^*$ | ✅ Sempre $\mathbb{N}$ | ❌ Pode dar $\mathbb{Q}$ | $2 - 5 = -3 \notin \mathbb{N}$; $1 \div 2 = 0,5 \notin \mathbb{N}$ |
| **$\mathbb{Z}$** | ✅ Sempre $\mathbb{Z}$ | ✅ Sempre $\mathbb{Z}$ | ✅ Sempre $\mathbb{Z}$ | ❌ Pode dar $\mathbb{Q}$ | $-5 \div 2 = -2,5 \notin \mathbb{Z}$ |
| **$\mathbb{Q}$** | ✅ Sempre $\mathbb{Q}$ | ✅ Sempre $\mathbb{Q}$ | ✅ Sempre $\mathbb{Q}$ | ✅ Sempre $\mathbb{Q}$ *(com $b \neq 0$)* | — *(corpo fechado nas 4 operações)* |
| **$\mathbb{I}$** | ❌ **Pode dar $\mathbb{Q}$!** | ❌ **Pode dar $\mathbb{Q}$!** | ❌ **Pode dar $\mathbb{Q}$!** | ❌ **Pode dar $\mathbb{Q}$!** | **Veja abaixo — $\mathbb{I}$ NÃO é fechado em NENHUMA operação!** |
| **$\mathbb{R}$** | ✅ Sempre $\mathbb{R}$ | ✅ Sempre $\mathbb{R}$ | ✅ Sempre $\mathbb{R}$ | ✅ Sempre $\mathbb{R}$ *(com $b \neq 0$)* | — *(corpo fechado nas 4 operações)* |

### 🚨 Contraexemplos Obrigatórios para Irracionais ($\mathbb{I}$) *(págs. 29, 34–36)*
- **Soma:** $(5 + \sqrt{2}) + (5 - \sqrt{2}) = 10 \in \mathbb{Q}$ (ou $\sqrt{2} + (-\sqrt{2}) = 0 \in \mathbb{Q}$).
- **Subtração:** $\sqrt{2} - \sqrt{2} = 0 \in \mathbb{Q}$.
- **Multiplicação:** $\sqrt{5} \times \sqrt{20} = \sqrt{100} = 10 \in \mathbb{Q}$ (ou $\sqrt{2} \times \sqrt{2} = 2 \in \mathbb{Q}$).
- **Divisão:** $\frac{\sqrt{1000}}{\sqrt{10}} = \sqrt{100} = 10 \in \mathbb{Q}$ (ou $\frac{\pi}{\pi} = 1 \in \mathbb{Q}$).
- **Potenciação:** $(\sqrt{2})^2 = 2 \in \mathbb{Q}$.
- **Regra de ouro:** O resultado de qualquer operação entre dois irracionais é **necessariamente REAL ($\mathbb{R}$)**, mas **não necessariamente irracional**.
- **Exceção útil** *(complemento de prova)*: **Racional + Irracional = SEMPRE Irracional**; **Racional ($\neq 0$) × Irracional = SEMPRE Irracional**.

---

## 3. ⚖️ Paridade (Pares e Ímpares) & Conceitos Rápidos *(págs. 22, 29–31)*

| Operação | Regra | Forma Algébrica |
| :--- | :--- | :--- |
| **Par $\pm$ Par** | **PAR** | $2k + 2m = 2(k+m)$ |
| **Ímpar $\pm$ Ímpar** | **PAR** | $(2k+1) + (2m+1) = 2(k+m+1)$ |
| **Par $\pm$ Ímpar** | **ÍMPAR** | $2k + (2m+1) = 2(k+m) + 1$ |
| **Par $\times$ Qualquer inteiro** | **PAR** | Basta **um** fator par para o produto ser par |
| **Ímpar $\times$ Ímpar** | **ÍMPAR** | Produto só é ímpar se **todos** os fatores forem ímpares |
| **Soma de $n$ números = PAR** | **Quantidade de ímpares é PAR** | Cada par de ímpares vira par; se sobrar um ímpar avulso, a soma fica ímpar |
| **Soma de 2 inteiros consecutivos** | **Sempre ÍMPAR** | $x + (x+1) = 2x + 1$ |

- **Números Primos:** Inteiros maiores que `1` com **exatamente dois divisores naturais distintos** (`1` e ele mesmo): `2, 3, 5, 7, 11, 13...`.
  - **`1` NÃO é primo** (só tem 1 divisor).
  - **`2` é o único primo par.**
  - **Existem infinitos números primos.**

---

## 4. 🎯 Raio-X FAPEC (As 4 Pegadinhas Clássicas do Tema)

1. **Inversão de Inclusão ($\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$):** Trocar *"todo inteiro é racional"* (✅) por *"todo racional é inteiro"* (❌) ou *"todo inteiro é natural"* (❌).
2. **Raiz Disfarçada de Irracional:** Colocar $\sqrt{36} = 6$, $\sqrt[3]{64} = 4$ ou $\sqrt[3]{8} = 2$ no meio de raízes não exatas ($\sqrt{2}, \sqrt{5}, \pi, e$) e perguntar qual **NÃO** é irracional.
3. **Generalização Falsa nos Irracionais:** Afirmar que soma, produto, quociente ou potência de irracionais é *"sempre irracional"* — **sempre falso** (teste $\sqrt{2}$ com $-\sqrt{2}$ ou $\sqrt{2}$ com $\sqrt{2}$).
4. **Dízima Periódica × Aperiódica:** Chamar `0,666...` ou `1,351351...` de irracional porque "é infinito". **Falso:** infinito **periódico** = **racional ($\mathbb{Q}$)**; infinito **não periódico** (`4,2324252627...`) = **irracional ($\mathbb{I}$)**.

---

## 5. 🧩 Questões-Modelo Resolvidas do PDF

### Modelo 1 — Propriedades de $\mathbb{N}^*$, Sucessor e Quociente *(IDHTEC / CM Itapissuma-PE — 2024 • pág. 19)*
> Considere o conjunto dos números naturais em que o `1` não é sucessor de nenhum outro. Nesse sentido, **não podemos garantir que**
> A) O quociente entre números naturais resulte em um número natural.
> B) O sucessor de $a$ é $a + 1$.
> C) Um número $b$ é dito primo quando seus únicos divisores forem $1$ e o próprio $b$.
> D) O sucessor de $a$ mais o sucessor de $b$ resulta no sucessor do sucessor de $a + b$.
> E) Um número natural $N$ qualquer, exceto a unidade, tem como antecessor o número $N - 1$.

- **Gabarito:** **`A`**
- **Por quê:** O enunciado define $\mathbb{N}^* = \{1, 2, 3, \dots\}$. A divisão de dois naturais **nem sempre** é natural (ex.: $5 \div 2 = 2,5 \notin \mathbb{N}$).
- **Pegadinhas derrubadas:** Em `D`, $(a+1) + (b+1) = (a+b) + 2$ (sucessor do sucessor — correta); em `E`, como `1` não tem antecessor em $\mathbb{N}^*$, a ressalva *"exceto a unidade"* torna o item verdadeiro.

### Modelo 2 — Pedido de `INCORRETA` sobre Fechamento e Dízimas *(Pref. Araranguá — 2016 • pág. 33)*
> Assinale a alternativa **INCORRETA**:
> A) A diferença entre dois números naturais pode não ser um número natural.
> B) O produto entre dois números racionais é sempre um número racional.
> C) A soma entre dois números irracionais é sempre um número irracional.
> D) $0,845$ e $1,7454545\dots$ são números racionais.
> E) $\sqrt{2}$, $\sqrt[3]{4}$ e $\pi$ são números irracionais.

- **Gabarito:** **`C`**
- **Por quê:** $\mathbb{I}$ não é fechado para a adição — contraexemplo: $(5 + \sqrt{2}) + (5 - \sqrt{2}) = 10 \in \mathbb{Q}$.
- **Pegadinhas derrubadas:** `D` mistura decimal finito (`845/1000`) com dízima periódica composta (`45` se repete) — ambos são $\mathbb{Q}$; `E` traz $\sqrt[3]{4}$ (não exata, pois $1^3=1$ e $2^3=8$), logo irracional.

### Modelo 3 — Itens `I, II, III` sobre Operações em $\mathbb{I}$ *(CEBRASPE / Pref. Camaçari-BA — 2024 • págs. 34–35)*
> Acerca das operações entre números irracionais, julgue os itens a seguir, considerando que $a$ e $b$ sejam números irracionais ($\mathbb{I}$) distintos.
> I. Se $c = a + b$, então, para todo $a, b \in \mathbb{I}$, $c$ é irracional.
> II. Se $c = a \times b$, então, para todo $a, b \in \mathbb{I}$, $c$ é irracional.
> III. Se $c = a^n$, sendo $n \in \mathbb{N}$, então, para todo $a \in \mathbb{I}$ e $n \in \mathbb{N}$, $c$ é irracional.
> A) Apenas I. | B) Apenas II. | C) Apenas III. | D) Apenas I e II. | E) Nenhum item está certo.

- **Gabarito:** **`E`**
- **Por quê:** Todos falham com $a = \sqrt{2}$, $b = -\sqrt{2}$ (distintos!) e $n = 2$:
  - `I`: $\sqrt{2} + (-\sqrt{2}) = 0 \in \mathbb{Q}$ ❌
  - `II`: $\sqrt{2} \times (-\sqrt{2}) = -2 \in \mathbb{Q}$ ❌
  - `III`: $(\sqrt{2})^2 = 2 \in \mathbb{Q}$ (e para $n = 0$, $a^0 = 1 \in \mathbb{Q}$) ❌

---

## 6. 🗺️ Roteiro Prático no PDF (`Fast-Track`)

- **PDF Principal:** [📄 9 Conjuntos Numéricos.pdf (65 págs)](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/9%20Conjuntos%20Num%C3%A9ricos.pdf)
- **Mapa Mental:** [🧠 Mapa Mental — Conjuntos Numéricos](file:///home/caio/Documentos/github/00.caderno/materias/Racioc%C3%ADnio%20L%C3%B3gico%20para%20UFMS/Conjuntos%20Num%C3%A9ricos/9.1%20Introdu%C3%A7%C3%A3o%20-%20Teoria%20-%20Mapa%20mental%20-%20Conjuntos%20num%C3%A9ricos.pdf)
- **O que pular sem culpa:** Teoria linear repetida nas `págs. 3–11` e `18–27` (já 100% condensada nas tabelas acima).
- **Ordem de execução (30–40 min total):**
  1. Ler este Ramp-Up + passar o olho no Mapa Mental (`10 min`).
  2. Resolver o caderno **[[Dia-25-14.12-Conjuntos-Numericos|📝 Caderno RLM-09 — Conjuntos Numéricos (10q A–E)]]** (`15–20 min`).
  3. Se errar algum ponto de paridade ou fechamento, consultar apenas as `págs. 28–36` do PDF.

---

## 📊 Resultado da Prática de Questões (`14–15/12/2026`)

- **Estreia (`14–15/12` — Dia 25):** **`10/10` (`100,0%`)** no caderno [[Dia-25-14.12-Conjuntos-Numericos|📝 Dia-25-14.12-Conjuntos-Numericos]] *(corrigido em `16/12/2026`)*.
- **Cobertura consolidada:** Relações de inclusão ($\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$), sucessor/antecessor em $\mathbb{N}$, operações entre conjuntos, irracionais, fechamento em $\mathbb{R}$, dízimas periódicas, paridade e produto máximo.
- **Status:** Base fechada sem erros! Próxima revisão: **`R1 (+7d)` em `21/12/2026`**.
