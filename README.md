# Domain_Independent_Intelligence_Analyst
A domain-independent investigative analysis system that transforms document information into potential inconsistencies, generates competing explanatory hypotheses, and identifies the evidence needed to investigate them.

The goal is not simply to tell whether a document is right or wrong. It is to help an investigator understand **what may be inconsistent, why it may have happened, and what information could help determine the explanation.**

## What it does

The system currently follows a document-analysis and investigation workflow:

1. **Document processing** — extracts text from PDF documents, preserves page information, cleans the text, and divides it into overlapping chunks.
2. **Structured information extraction** — identifies claims, numerical statements, dates, entities, assumptions, conclusions, supporting evidence, and sources.
3. **Document retrieval** — provides semantic and keyword-based retrieval, combines the rankings, and reranks retrieved passages.
4. **Knowledge graph construction** — represents extracted entities, claims, and relationships as graph data.
5. **Inconsistency detection** — examines the structured information for potential conflicts and other inconsistencies.
6. **Hypothesis generation** — produces multiple possible explanations for each detected finding.
7. **Investigation guidance** — identifies the external evidence that would help test each hypothesis.
8. **Report generation** — combines investigation findings, hypotheses, reasoning, evidence requirements, and structured extractions into a PDF report.

## The central feature: hypothesis-driven investigation

A detected inconsistency does not necessarily mean that a document is false or that someone intentionally misled the reader.

There may be several explanations for the same finding.

For each detected finding, the system is prompted to generate **2–5 distinct hypotheses**. These may consider:

- Innocent explanations
- Errors in the original information
- Missing context or omitted information
- Misleading presentation
- Possible manipulation

Each hypothesis contains:

| Field | Purpose |
|---|---|
| `hypothesis_id` | Unique identifier for the hypothesis |
| `finding_id` | Links the hypothesis to its finding |
| `hypothesis` | The proposed explanation |
| `reasoning` | Why the explanation may be plausible |
| `evidence_needed` | External evidence that could help investigate it |

The system does not assign confidence scores or automatically select a winning hypothesis. The purpose is to preserve alternative explanations and make the next investigative steps clearer.

## Types of inconsistencies examined

The inconsistency-detection component is designed to examine:

- **Arithmetic:** incorrect calculations, percentages, totals, ratios, and statistical comparisons.
- **Semantic:** statements that conflict in meaning.
- **Temporal:** conflicting dates, timelines, or event sequences.
- **Entity and relationship:** inconsistent descriptions, identities, roles, or relationships.
- **Evidence:** conclusions that lack sufficient support or rely on unrelated evidence.
- **Narrative and framing:** potentially misleading framing, selective presentation, unsupported generalizations, and loaded language.

The detection instructions also emphasize preserving uncertainty, considering context and scope, and not treating missing evidence as proof that a claim is false.

## Document retrieval

The notebook includes a retrieval pipeline for locating relevant passages within the processed documents.

It combines:

- **Semantic retrieval:** embeddings generated with `all-MiniLM-L6-v2` and stored in ChromaDB.
- **Keyword retrieval:** BM25-based search.
- **Rank fusion:** Reciprocal Rank Fusion combines the two rankings.
- **Reranking:** a CrossEncoder (`cross-encoder/ms-marco-MiniLM-L-6-v2`) reranks candidate passages.

Retrieved passages retain document and page metadata, helping locate the information in the original material.

## Structured extraction

The extraction component organizes document information into eight categories:

1. Claims and assertions
2. Numerical statements and statistics
3. Dates and events
4. Entities and relationships
5. Assumptions
6. Conclusions
7. Supporting evidence
8. Sources and attributions

The extraction instructions aim to preserve the author's meaning, distinguish facts from opinions and interpretations, retain uncertainty, and avoid inventing missing information.

## Output

The system generates structured JSON for its intermediate analysis and can produce a combined PDF report.

The report includes:

- Investigation findings
- Hypotheses grouped by finding
- Reasoning behind each hypothesis
- Evidence needed to investigate each hypothesis
- Structured document extractions

<img width="1536" height="1024" alt="Domain Independent Intelligence Pipeline" src="https://github.com/user-attachments/assets/db7ce355-fe46-45ed-b318-7bed78835b11" />


## What It's For & Who It's For

This project is designed to investigate inconsistencies, contradictions, and gaps in information across documents and datasets. Instead of simply extracting information, it organizes claims, assertions, and supporting evidence into structured representations, helping users identify potential conflicts and explore ways to investigate them.

It can be useful in scenarios such as:

- **Researchers and Analysts** – Comparing findings across research papers or reports, such as identifying when two reports provide different figures for the same metric.
- **Students and Academics** – Examining technical papers to identify differences between stated assumptions, experimental results, and conclusions.
- **Engineers and Technical Teams** – Investigating engineering reports where proposed solutions, measured results, or design specifications do not agree.
- **Data Professionals** – Examining datasets containing conflicting records, such as different dates, values, or descriptions for the same entity.

The goal is to move beyond information extraction towards systematic information investigation, helping users understand not just *what information exists*, but also *where potential inconsistencies occur and how they can be examined*.

## Current limitations

This is an experimental notebook-based project, not a finished autonomous fact-checking platform.

The following distinctions are important:

- The system identifies **potential** inconsistencies; its findings are not automatically established facts.
- Hypotheses are LLM-generated possibilities, not verified explanations.
- `evidence_needed` describes evidence that an investigator should seek. It does not mean that the system has already found that evidence.
- The retrieval component searches processed document content. It does not currently constitute an automated external-source investigation system.
- External sources are not independently authenticated by the current workflow.
- Extraction and analysis quality depend on document quality, the model, and the context supplied to it.
- The current document-processing workflow is built around PDF text extraction. Scanned documents and other formats may require additional processing.

## Technology

The current notebook uses:

- Python
- PyMuPDF
- ChromaDB
- Sentence Transformers
- BM25 (`rank-bm25`)
- NetworkX
- OpenAI-compatible API through OpenRouter
- ReportLab
- Google Colab

## Running the project

The current implementation is provided as a Jupyter notebook intended to run in Google Colab.

1. Open `diias.ipynb` in Google Colab.
2. Run the notebook's installation and setup cells.
3. Add your OpenRouter API key to Google Colab Secrets using the name `OPENROUTER_API_KEY`.
4. Run the notebook cells in order.
5. Upload a PDF when prompted.
6. Run the extraction and analysis workflow to generate the structured outputs and report.

Model availability and API access may affect whether the notebook runs successfully.

<img width="408" height="383" alt="first_1" src="https://github.com/user-attachments/assets/5ca896ed-8f84-4834-869f-b4d4eff9d359" />

<img width="348" height="441" alt="second_2" src="https://github.com/user-attachments/assets/ec6cb220-b014-4d3a-8a4f-c36ebb8e11d9" />

<img width="353" height="443" alt="third_3" src="https://github.com/user-attachments/assets/d58bbbe2-bb0f-4402-92f5-906dcd51d6fb" />

<img width="354" height="412" alt="fourth_4" src="https://github.com/user-attachments/assets/644b8ff6-3f59-4339-9c55-1b27a0e73768" />


## Project direction

The broader goal is to develop a domain-independent investigative analyst that can work with both structured information and unstructured sources such as articles and newsletters.

Potential future directions include:

- Automated external evidence discovery
- Investigation chains connecting hypotheses to relevant sources
- Evidence evaluation and source reliability assessment
- Cross-document inconsistency analysis
- Improved domain-specific reasoning
- More systematic testing and evaluation

These are development goals, not claims about the current implementation.

---

**Project status:** Experimental / actively developing.

The project is intended as an investigative support system: it should help people ask better questions, explore competing explanations, and identify what they need to verify next.
