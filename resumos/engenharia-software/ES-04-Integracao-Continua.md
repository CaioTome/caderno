# 🚀 Ramp-Up & Guia de Decorebas — Dia 30 (`19/12/2026`)

## 💻 Engenharia de Software (`ES-04`) — Integração Contínua (CI/CD)

> **🔗 Navegação Rápida:** [[Dia-30-19.12-Integracao-Continua|📝 Caderno de Questões]] • [[CRONOGRAMA_ESTUDOS|📅 Cronograma]] • [[PAINEL_QUESTOES|📊 Painel de Questões]]
>
> **🎯 Foco Estratégico:** **`⚡ TIER A`** (Ganho Rápido — após Testes e TDD) • PDF curtíssimo de **`12 páginas`** (`4.1` Teoria págs. 3–8 • `4.2` Questões págs. 9–11) • **Modo `⚡ Fast-Track (12 págs)`**.

---

## 1. 🔄 Integração × Entrega × Implantação Contínua (`págs. 3–8`)

A **Integração Contínua (*Continuous Integration — CI*)** originou-se na metodologia ágil **XP (*Extreme Programming*)** e consiste em integrar o código alterado ao repositório principal **frequentemente** (idealmente várias vezes ao dia), verificando cada integração com um **build automatizado + testes** para fornecer **feedback imediato** e detectar defeitos o quanto antes.

| Prática | Nome em Inglês | O que faz *(literal do PDF)* | Entrada em Produção |
| :--- | :--- | :--- | :--- |
| **Integração Contínua** | *Continuous Integration (CI)* | Testes automatizados (unidade/integração) + integração de novo código à base principal (**ambiente de desenvolvimento**) | ❌ Não faz deploy em produção |
| **Entrega Contínua** | *Continuous Delivery (CD)* | Garante que o software pode ser implantado em produção **a qualquer momento** (testes de comportamento/aceitação; fica em **homologação** como versão candidata) | 🟡 **Decisão manual do negócio** |
| **Implantação Contínua** | *Continuous Deployment (CD)* | Publicação (*deploy*) **totalmente automatizada** em produção assim que o código passa por todos os testes | 🟢 **Automática** (sem aprovação manual) |

---

## 2. 🛠️ Práticas & Fluxo do Servidor de CI (`págs. 4–6`)

- **Ferramentas citadas:** **Git** (controle de versão), **Jenkins**, **Hudson**.
- **Síncrona × Assíncrona:** equipes no mesmo local → CI **síncrona**; equipes distribuídas geograficamente → CI **assíncrona**. Em ambos os casos, usar máquina dedicada que seja **cópia idêntica do ambiente de produção**.
- **As 9 Práticas de Martin Fowler no PDF (`pág. 5`):**
  1. Manter um **único repositório** de código-fonte;
  2. **Automatizar** o build;
  3. Tornar o build **autotestável**;
  4. Todo *commit* dispara um build na máquina de integração;
  5. Manter os **builds rápidos**;
  6. Testar em uma **cópia do ambiente de produção**;
  7. Facilitar o acesso ao último executável;
  8. Dar **visibilidade** do processo a todos;
  9. Automatizar o *deployment*.
- **Build Quebrada:** se o build ou algum teste falhar, o servidor alerta a equipe e **novos builds só são integrados após corrigir a build quebrada**.
- **Gerência de Configuração:** exige parametrizar e automatizar **código-fonte, bibliotecas, componentes externos e scripts de build**.

---

## 3. ⚡ Raio-X FAPEC (Pegadinhas Clássicas)

1. **Dizer que CI automatiza o deploy em produção (`ERRADO`):** o objetivo primário da **Integração Contínua** é **feedback rápido e integração frequente** (em desenvolvimento). Deploy automático em produção é **Implantação Contínua (*Continuous Deployment*)**.
2. **Trocar Entrega Contínua por Implantação Contínua:** na **Entrega (*Delivery*)**, o código está *pronto* para ir a produção, mas **o negócio decide quando publicar**; na **Implantação (*Deployment*)**, vai **automaticamente**.
3. **Achar que CI depende só do código-fonte:** depende fortemente de **controle de versão + ferramentas de build + gerência de configuração de bibliotecas/dependências externas**.

---

## 4. 🗺️ Roteiro Prático no PDF (`Modo ⚡ Fast-Track`)

- **PDF Principal (`12 págs`):** [4 Integração contínua.pdf](file:///home/caio/Documentos/github/00.caderno/materias/Engenharia%20de%20Software%20para%20UFMS%20%28Analista%20de%20Tecnologia%20da%20Informa%C3%A7%C3%A3o_Gest%C3%A3o%20de%20Projetos%20de%20Software%29/4%20Integra%C3%A7%C3%A3o%20cont%C3%ADnua.pdf)
- **Ação direta:** Este resumo cobre 100% das 8 páginas de teoria! Resolva direto o **[[Dia-30-19.12-Integracao-Continua|📝 Caderno ES-04 (4q reais do PDF)]]**.
