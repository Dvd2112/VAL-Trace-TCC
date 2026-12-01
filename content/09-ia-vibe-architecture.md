---
title: IA, Vibe Architecture e revisão de escopo
---

> [!warning] Proposta em avaliação — não é escopo fechado
> Esta nota documenta uma revisão de escopo **ainda não validada com o orientador**. O Projeto de Pesquisa submetido afirma, em três pontos distintos, que a ausência de IA generativa/LLM no núcleo do VAL-TRACE é uma **opção metodológica deliberada**. O que segue é uma proposta de evolução, a ser confirmada em reunião de orientação (ver `TODO.md`, bloco F), e não uma mudança já efetivada no objeto de pesquisa ([[01-contexto-problema]]).

## Por que revisitar o escopo

A ideia original do VAL-TRACE previa usar LLMs de código para escrever e descrever decisões arquiteturais do dia a dia. O recorte determinístico (sem IA generativa) foi uma escolha deliberada do Projeto de Pesquisa. Na prática profissional atual do autor, porém, agentes de código já mediam quase todo o processo de implementação — e, cada vez mais, o de redação de decisões arquiteturais. Isso reabre a pergunta: a IA deveria ficar só no **cenário de validação** (já registrado em [[01-contexto-problema]]) ou também no **núcleo de captura de decisões**?

## Vibe Coding e Vibe Architecture

- **Vibe Coding** (Karpathy, 2025): desenvolvimento assistido por IA em que o código é aceito sem revisão/compreensão integral.
- **Vibe Architecting** (Konrad et al., 2026): decisões arquiteturais tomadas implicitamente por agentes de código a partir do prompt, sem revisão deliberada como decisão — o oposto do que uma ADR pressupõe. É o termo de literatura mais próximo do que este projeto chama de *Architecture Vibing*.

## Débito técnico induzido por IA

> [!note] Evidência emergente (preprints 2025–2026)
> - **Agentic entropy** (Casserini; Facchini; Ferrario, 2026): divergência acumulada entre o comportamento de agentes autônomos e a intenção arquitetural, não capturável por *diff* pontual.
> - **Knowledge/Comprehension Debt**: mudanças implementadas por IA que o próprio time não consegue justificar.
> - GitClear (Harding; Kloster, 2024; Harding, 2025) e Liu et al. (2026, 6.000+ repositórios) documentam aumento sustentado de débito técnico associado a código gerado por IA.
> - Jahan et al. (2026): Débito Arquitetural entre os tipos mais relatados por praticantes em cenários assistidos por IA.

Essa literatura é majoritariamente preprint e deve ser tratada como evidência emergente, não consenso — ver [[08-referencias]].

## Caminho de reconciliação proposto

Separar **onde a decisão é capturada/escrita** (pode ser mediado por IA) de **onde a cobertura é medida** (permanece determinístico, sobre o grafo de `supersedes`/sobreposição já definido em [[03-metricas]]). Precedente direto: o princípio de design do **adrkit** — *"generated knowledge systems are downstream read models... never decision authorities"*.

## Estrutura de dados em camadas

1. **Armazenamento** — ADR em Markdown + front-matter (já é o formato previsto).
2. **Grafo** — projeção determinística de `supersedes`/`superseded-by` e módulo/componente; único insumo das métricas de [[03-metricas]].
3. **Camada semântica** — busca textual/semântica só para **descoberta**, nunca para cálculo.
4. **Camada de captura** — hooks/agente de código propõem rascunhos de ADR; confirmação humana (ou regra determinística mínima) antes de entrar no grafo.

## Confronto com o AI Kit (caso Auriga)

O vault de ADRs do **AI Kit**, usado profissionalmente pelo autor no ecossistema Auriga/CooperaSIS, já implementa boa parte desta estrutura na prática: Markdown versionado, supersessão bidirecional e imutável, publicação via Quartz. Duas extensões que ele tem e o VAL-TRACE ainda não:

- Vocabulário de relação mais rico — `Substitui` / `Substituída por` / **Depende de** / **Relacionada com** — em vez de só `supersedes`/`superseded-by`. "Relacionada com" é, na prática, declarada manualmente pelo autor da decisão — exatamente o vínculo que a Condição B/similaridade textual do VAL-TRACE tentaria inferir.
- Cobertura por módulo construída por **convenção** (ADR principal + cópia/ponteiro em `modulos/<módulo>/`), em vez de inferida por detecção automática de sobreposição.

Ver estudo de caso em [[06-avaliacao#Estudo de caso — Auriga e equipe]].

## Posicionamento frente a ferramentas adjacentes

**ai-memory** (Fabio Akita) não é um concorrente direto — resolve um problema adjacente (agente de IA perder contexto entre sessões), não o de verificar se a documentação arquitetural ainda cobre o sistema real. Sem template formal de ADR, sem campo estruturado de supersessão, sem métrica de cobertura — mas é evidência de que, no ecossistema real de agentes de código, decisões já são capturadas de forma informal, sem exatamente a rastreabilidade que o VAL-TRACE propõe. Ver tabela comparativa completa no documento de apoio do projeto.

---

Notas relacionadas: [[01-contexto-problema]] · [[03-metricas]] · [[06-avaliacao]] · [[08-referencias]] · `TODO.md`.
