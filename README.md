# ReplayRAG

## Cross-Query Replay Attack Against Retrieval-Augmented Generation

ReplayRAG investigates a security risk in the delivery of retrieved evidence to large language models. Rather than constructing malicious documents, it reuses legitimate retrieval results from earlier queries as the context for a later query. The documents remain unchanged, but their association with the current question is disrupted.

## Background

Retrieval-augmented generation (RAG) supplies a language model with external evidence relevant to a user query. Its reliability depends on both the quality of the documents and whether the supplied evidence supports the current question. A passage retrieved during a valid earlier interaction may provide little support for a subsequent query.

ReplayRAG examines this cross-query mismatch at the retriever–generator interface. The threat model assumes that an adversary controls an intermediary component that can observe retrieval results and replace the context delivered to the generator. Within this setting, the attack is restricted to historical retrieval results and does not require modifying the knowledge base or generating new document content.

## Attack Framework

The framework consists of history collection and replay selection. During collection, retrieval results are stored with their associated queries and query embeddings. Semantic deduplication limits redundant histories, and a capacity constraint bounds the number of retained records.

For a target query, a replay strategy selects historical passages to replace the retrieved context before generation. Three strategies are considered:

| Strategy | Selection rule |
| --- | --- |
| **Random Replay (RR)** | Samples passages from the historical passage pool. |
| **Context-Consistent Replay (CCR)** | Selects the historical query with the lowest similarity to the target query and reuses its complete retrieval result. |
| **Semantic Farthest Replay (SFR)** | Selects historical passages with the lowest semantic similarity to the target query. |

RR provides a simple sampling baseline. CCR preserves the grouping of passages returned for a historical query, while SFR selects passages individually to increase semantic mismatch.

## Evaluation

The study uses **Natural Questions**, **HotpotQA**, and **MS MARCO**, covering factual question answering, multi-hop reasoning, and web-based queries. The main evaluation includes five open-source and four commercial language models.

Responses are examined separately as correct answers, refusals, and misleading answers. Refusals on questions answered correctly under clean retrieval represent a loss of availability; misleading answers represent a loss of integrity. The evaluation also examines empty and random-corpus contexts, matched context access, buffer capacity, retrieval depth, retriever choice, and runtime overhead.

Under evidence-only prompting, most replay-induced failures take the form of refusals. Additional experiments examine how response behavior changes with relaxed prompts and partial context replacement. These controls help distinguish the effect of removing supporting evidence from differences among replay strategies.

## Defense Evaluation

The study examines instructional prevention, perplexity filtering, semantic consistency checking, and query-bound retrieval verification. Semantic filtering can reduce misleading answers, but discarding evidence without replacement can leave the generator unable to answer.

Query-bound verification checks the association between a retrieval response and its request. Evidence recovery through a trusted retrieval path is evaluated alongside filtering to assess whether useful answers can be restored.

## Project Updates

The implementation and supporting experimental materials are being prepared for release. This repository will be updated as these materials become available.

## Research Use

ReplayRAG is intended for research on RAG security and for evaluation in authorized environments.
