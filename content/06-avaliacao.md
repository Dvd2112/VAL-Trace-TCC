---
title: Estratégia de avaliação
---

Dois estudos **independentes**: um mede percepção, o outro mede capacidade de detecção.

## Estudo de caso — Auriga e equipe

**Caso primário:** ecossistema Auriga/CooperaSIS (Rails/React, mantido profissionalmente pelo autor), cuja arquitetura é documentada pelo **AI Kit** — vault de ADRs em Markdown publicado via Quartz. A equipe tem 5 devs; na prática, apenas 2 mantêm o vault de forma quase constante (um dev e um QA que também desenvolve produtos internos). Isso dá um corpus multiautor (não solo), mas concentrado — não uma amostra representativa da equipe inteira. Ver [[09-ia-vibe-architecture#Confronto com o AI Kit (caso Auriga)]].

**Caso secundário (triangulação):** projeto pessoal do autor, fora do vínculo empregatício, em stack distinta (PHP/Laravel). Adoção prospectiva do modelo de dados do VAL-TRACE a partir de dez/2026 — contraponto independente (projeto, empregador e stack diferentes) ao caso primário.

> [!warning] Pendências antes da coleta
> - Autorização formal da empresa para uso dos ADRs do Auriga com fins acadêmicos, e definição do que será anonimizado.
> - Termo de consentimento para os colegas de equipe participantes da avaliação de aceitação.

### Adoção desigual como achado, não só limitação

A concentração de uso (2 de 5 devs) é tratada como objeto de análise, não só como ameaça à validade:

- **Quantitativo:** segmentar CA/ID/TO por autor/responsável de módulo — comparar módulos dos 2 devs ativos contra os dos 3 inativos. Hipótese: módulos dos inativos devem ter cobertura mais baixa/orfandade mais alta.
- **Qualitativo:** estender o TAM aos 5 devs (não só aos 2 ativos), com um roteiro curto sobre barreiras percebidas (tempo, prioridade, hábito).

### Desenho pré/pós (proposta, sujeita a prazo)

Em vez de só comparar os dois grupos num corte transversal, avaliar a **implantação** nos 3 devs inativos como intervenção observada:

1. **Linha de base** — TAM + barreiras percebidas (5 devs) + CA/TO atual dos módulos dos 3 inativos.
2. **Implantação** — orientação para registrar decisões no formato do AI Kit, numa janela de tempo definida.
3. **Remedição** — TAM/SUS pós-exposição + CA/TO dos mesmos módulos; comparar antes/depois.

> [!question] Depende do cronograma
> Este desenho precisa de tempo para três fases sequenciais mais análise. Sem folga suficiente (recomendação: ~4–6 semanas), manter só a comparação transversal acima e registrar o pré/pós como **trabalho futuro**.

Ameaças específicas deste desenho: efeito observador (Hawthorne), intervenção mínima/fraca fidelidade de rollout, necessidade de consentimento explícito dos colegas.

## Estudo 1 — Aceitação da ferramenta (TAM)

Avalia o **Technology Acceptance Model**:

- utilidade percebida;
- facilidade de uso percebida;
- intenção de utilização.

> [!note]
> Se for preciso avaliar a **usabilidade da interface**, usar também o **System Usability Scale (SUS)**, mantendo o TAM para aceitação.

**A definir:** número e perfil dos participantes, tarefa realizada, instrumento (itens, escala Likert), forma de análise.

## Estudo 2 — Detecção de impacto

Compara o resultado automático com a análise manual de especialistas, **sem** misturar com a percepção de uso.

**Cenários** contendo: ADRs vigentes e substituídas, relações `supersedes`, módulos/componentes associados e uma nova ADR.

**Procedimento:** especialistas indicam quais módulos consideram afetados; o resultado é comparado com o do VAL-TRACE.

### Matriz de confusão

| | Especialista: afetado | Especialista: não afetado |
|---|---|---|
| **VAL-TRACE: afetado** | Verdadeiro Positivo (VP) | Falso Positivo (FP) |
| **VAL-TRACE: não afetado** | Falso Negativo (FN) | Verdadeiro Negativo (VN) |

$$ Precisao = \frac{VP}{VP + FP} \qquad Revocacao = \frac{VP}{VP + FN} $$

$$ F1 = 2 \times \frac{Precisao \times Revocacao}{Precisao + Revocacao} $$

Com mais de um especialista, medir a **concordância entre avaliadores** (ex.: Cohen/Fleiss κ) antes de fixar o conjunto de referência.

## Variantes da regra

Para mostrar o ganho real da sobreposição automática, comparar:

1. **Baseline:** só Condição A (`supersedes` manual).
2. **A + B (≥ 1 componente em comum).**
3. **A + B com proporção** (ex.: Jaccard acima de um limiar).

Cada variante tem seu P/R/F1. Ver [[03-metricas#Questões em aberto|questões da métrica]].

## Riscos e questões em aberto

> [!question] Circularidade
> Se o algoritmo só compara listas declaradas e os especialistas veem as mesmas listas, a concordância pode ser quase trivial. Os cenários precisam incluir impacto **semântico/indireto**, que o modelo atual não representa.

> [!question] Só "afetado" é avaliado
> A classificação **Recoberto/Órfão**, contribuição central, ficaria sem validação. Pedir também esse rótulo aos especialistas.

> [!question] Tamanhos amostrais e origem dos cenários
> Número de cenários, origem (projetos open-source com ADRs reais? sintéticos? ambos?), número e perfil de especialistas.
