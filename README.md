# Agentic RAG System

A knowledge assistant that **plans before it answers**. Given a complex question, the agent decides whether to search, compare, summarize, analyze a table or calculate, refines its own queries, and writes an answer with numbered sources taken only from the knowledge base. A Standard RAG baseline is included so the two approaches can be compared on the same questions.

> Built as part of the Instant Software Solutions AI program (Sprint project: Agentic RAG).

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/185VZMM1fN1oLj7-4nQedQPdeTYLq1MDx?usp=sharing)


## Standard RAG vs Agentic RAG

| | Standard RAG | Agentic RAG (this project) |
|---|---|---|
| Flow | retrieve top-k, answer | plan, choose tools, retrieve, check, answer |
| Multi-step questions | one retrieval only | several steps, each using the previous result |
| Bad retrieval | answers anyway | grades the chunks, rewrites the query, or says "not found" |
| Calculations / tables | not supported | `calculator` and `analyze_data` tools |
| Answer check | none | optional self-verification against the evidence |

## Pipeline

1. **Extraction**: PDF, DOCX, PPTX, TXT and CSV files from several courses.
2. **Cleaning**: doubled characters from badly rendered PDFs fixed, lone page numbers and extra whitespace removed, near-empty pages dropped.
3. **Chunking**: `RecursiveCharacterTextSplitter`, 900 characters with 150 overlap, each chunk keeps course, file and page/slide.
4. **Embeddings**: `intfloat/multilingual-e5-small` (Arabic and English).
5. **Storage**: ChromaDB, cosine similarity.
6. **Retrieval**: dense search + BM25, fused with Reciprocal Rank Fusion, optional cross-encoder reranker (`BAAI/bge-reranker-v2-m3`).
7. **Corrective step**: an LLM grades every chunk as relevant / ambiguous / irrelevant; weak results trigger query rewriting (up to 2 rewrites); if nothing relevant is found the system says so instead of guessing.

## The agent

A planner turns the question into a short plan, then a loop (max 6 steps) picks one tool at a time and reads the result before choosing the next step.

| Tool | What it does |
|---|---|
| `search_kb` | corrective retrieval over the knowledge base (optionally restricted to one course) |
| `summarize` | summarizes a file, a whole course or a topic |
| `compare` | retrieves evidence for each side and builds a comparison |
| `analyze_data` | answers questions about CSV tables (counts, max, averages) |
| `calculator` | safe arithmetic evaluation (no `eval` of arbitrary code) |

Every fact the agent collects gets an evidence id, so the final answer cites `[1]`, `[2]`, ... and the interface lists the real sources. A guard makes sure the agent cannot stop before running its plan, and an optional self-verification step can check the answer against the evidence.

Arabic questions are supported: the agent rewrites them into English search queries when the documents are in English, and answers in the user's language.

## Interface

A Gradio app with conversation memory, a course filter, a choice between Standard RAG and Agentic RAG, and expandable **Plan** and **Trace** panels that show what the agent decided at each step.

**1. A simple question: answer with numbered sources, then the agent's plan and execution trace**

<img alt="Simple question with sources" src="https://github.com/user-attachments/assets/abca270d-db2a-4d21-b4fb-9d113303a600" width="420"> <img alt="Plan and trace for the simple question" src="https://github.com/user-attachments/assets/86302190-17bb-4715-9963-8be215090bfd" width="420">

**2. A comparison question: a table where every cell is cited, then the plan (`compare` + `search_kb`) and trace**

<img alt="Comparison table with citations" src="https://github.com/user-attachments/assets/84fbda86-3bb9-4b6f-b5fe-cf1c7466acf0" width="800">

<img alt="Plan and trace for the comparison question" src="https://github.com/user-attachments/assets/c2264eef-b8ae-46b3-bb15-1002de0c85aa" width="800">

**3. A multi-step data question: `analyze_data` then `calculator`**

<img alt="Table analysis and calculator" src="https://github.com/user-attachments/assets/2229e036-3d8d-4705-9fc3-d30385638402" width="420">

The table tool rounds numbers to two decimals, so this example shows 0.38 where the exact average is 0.376 (see Limitations).

**4. Same question, two modes** (a cost calculation plus a definition). Both answers are correct; only the agentic one shows a plan, uses the calculator as a tool, and lists the calculation as a source.

<table>
<tr><th>Standard RAG</th><th>Agentic RAG</th></tr>
<tr>
<td><img alt="Standard RAG answer" src="https://github.com/user-attachments/assets/0f495f1e-c97f-4d23-82d4-bb8f05e6f42b" width="420"></td>
<td><img alt="Agentic RAG answer" src="https://github.com/user-attachments/assets/fedcfd55-96a1-4194-9144-d2ab68d278e3" width="420"></td>
</tr>
</table>

## Standard RAG vs Agentic RAG in practice

Part 7 of the notebook runs the same complex questions through both systems and prints the answers side by side with the number of sources, the time, and the tools the agent used. The questions are chosen so that a single retrieval cannot answer them: a comparison, a question that needs a calculation, and a question about a data table.

## Evaluation

Both systems were run on the same 23 questions: simple, Arabic, comparison, multi-step with a calculation, summary, data analysis, and out-of-scope questions that must be answered with "not found". Checks: correct status (answered / not found), exact facts that must appear, expected tools used, citations present, and a 1-5 LLM judge score for groundedness and completeness (the judge sees the answer **and** the evidence).

| Metric (23 questions) | Standard RAG | Agentic RAG |
|---|---|---|
| Status accuracy | 0.70 | **1.00** |
| Fact accuracy (questions with a checkable fact) | 0.33 | **0.78** |
| Tool accuracy | n/a | 1.00 |
| Citation rate | 1.00 | 0.95 |
| Groundedness (1-5) | 5.00 | 4.95 |
| Completeness (1-5) | 4.33 | **4.79** |
| Avg seconds per question | 2.95 | 19.23 |
| Avg LLM calls per question | 1.04 | 6.48 |

The agent wins on everything that needs more than one retrieval: calculations (fact accuracy 1.00 vs 0.00), data-table questions, Arabic questions (status 1.00 vs 0.50) and comparisons. Standard RAG is much cheaper and faster, and it cannot use tools.

Two extra experiments (agentic, same questions):

| | baseline | + hybrid search + reranker | + self-verification |
|---|---|---|---|
| Fact accuracy | 0.78 | 0.78 | 0.78 |
| Groundedness (1-5) | 4.95 | 5.00 | 4.74 |
| Completeness (1-5) | 4.79 | 4.74 | 4.68 |
| Avg seconds | 19.2 | 77.1 | 103.9 |

On this question set neither the reranker nor the verification step improved the scores, and both made answers several times slower, so the fast baseline is the default. Differences of a few hundredths in judge scores should be read as noise.

Caveats: one run per question, a small question set, an LLM judge from the same model family as the answers, and the free-tier LLM provider switched between models during the run because of rate limits.

## How to run (Google Colab)

1. Open the notebook in Colab with the badge above, or upload `agentic_rag.ipynb` from this repository to Colab.
2. Upload your documents as `data.zip` (one folder per course). The original course material is **not** included in this repository.
3. Optional: upload a CSV (for example `per_class_test.csv`) to `/content/datasets/` for the `analyze_data` demos.
4. In **Secrets** add `GEMINI_API_KEY` and/or `GROQ_API_KEY` (Notebook access ON). Never write keys in the code.
5. Run the notebook from the top. The last section launches the Gradio app.

### LLM providers

All LLM calls go through one function, `call_llm`. It uses Google Gemini and Groq through their OpenAI-compatible endpoints and keeps a list of models; when one reaches its free daily limit or is overloaded, the next one is used automatically.

## Limitations

- Data questions are the weakest agent results (fact accuracy 0.33): the generated pandas code rounds numbers to two decimals (0.38 instead of 0.376) and sometimes states the winner without its count.
- Free-tier LLM quotas are small, so heavy testing may need to be split over several days.
- Retrieval over Arabic questions against English documents is weaker than English-to-English; the agent compensates by rewriting the query.
- The LLM judge is the same model family that writes the answers and can be generous, so read some answers yourself; check the cited sources for important facts.

## Tech stack

Python, ChromaDB, sentence-transformers, rank-bm25, Gradio, Google Gemini and Groq (OpenAI-compatible API), pandas, matplotlib.
