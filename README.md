# RAG Evaluation Using RAGAS

An implementation of Retrieval-Augmented Generation (RAG) evaluation using RAGAS, LangChain, ChromaDB and Ollama.

This repository demonstrates two practical RAG evaluation scenarios:

1. Customer Support Assistant
2. College Notes Assistant

## Project Scenarios

### 1. Customer Support RAG Evaluation

A customer support assistant retrieves information from policy documents and generates answers to customer questions.

**Example questions:**
- What is the refund policy for damaged products?
- How long does a refund take after approval?
- When can customers cancel their orders?

**Evaluation objective:** Measure whether generated answers are accurate, relevant and supported by the retrieved policy documents.

### 2. College Notes Assistant Using RAGAS

A college notes assistant retrieves information from Python programming notes and generates answers to student questions.

**Example question:**

What is a Python function?

**Evaluation objective:** Evaluate whether the generated answer is factually correct and grounded in the retrieved educational notes.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| LangChain | RAG pipeline |
| ChromaDB | Vector storage and retrieval |
| Ollama | Local LLM execution |
| Llama 3.2 | Answer generation and evaluation |
| Nomic Embeddings | Text embeddings |
| RAGAS | RAG evaluation |
| Hugging Face Datasets | Evaluation dataset |
| Pandas | Results analysis |

## RAGAS Evaluation Metrics

This project evaluates RAG pipelines using five metrics:

1. **Faithfulness:** Checks whether answers are supported by retrieved context.
2. **Answer Relevancy:** Measures how relevant the answer is to the question.
3. **Context Precision:** Evaluates the relevance of retrieved documents.
4. **Context Recall:** Measures whether the retrieved context contains the required information.
5. **Answer Correctness:** Compares generated answers against reference answers.

Scores range from 0 to 1, with higher scores generally indicating better performance.

## Project Structure

```text
RAG-Evaluation-Using-RAGAS/
│
├── College_Notes_Assistant_using_RAGAS.py
├── rag_evaluation_using_ragas.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── results/
    └── customer_support_ragas_results.csv
```

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/kamali171/RAG-Evaluation-Using-RAGAS.git
```

### 2. Navigate to the project

```bash
cd RAG-Evaluation-Using-RAGAS
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download Ollama models

```bash
ollama pull llama3.2:1b
ollama pull nomic-embed-text
```

### 5. Run the projects

**Customer Support Assistant
