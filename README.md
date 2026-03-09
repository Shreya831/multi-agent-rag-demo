# Multi-Agent RAG Demo

A **multi-agent AI system** demonstrating **Retrieval-Augmented Generation (RAG)**.  
This project showcases how multiple AI agents can **retrieve relevant documents, generate explanations, and select the clearest answer** using a judge agent.  

---

## 🔹 Features

- **Retriever Agent:** Uses a vector database (FAISS + SentenceTransformers) to find the most relevant documents.  
- **Explanation Agents:** Two separate AI agents (FLAN-T5) generate independent explanations.  
- **Judge Agent:** Selects the clearest explanation based on reasoning.  
- **Multi-Agent Reasoning:** Demonstrates collaboration and evaluation between AI agents.  

---

## 🔹 How It Works

1. **Input a question** into the system.  
2. **Retriever Agent** searches the knowledge base for relevant documents.  
3. **Two Explanation Agents** generate answers based on the retrieved information.  
4. **Judge Agent** chooses the best explanation to present.  
5. **Output:** A clean, structured response showing retrieval, explanations, and final decision.

---

## 🔹 Technologies Used

- **Python 3.x**  
- **Gradio** – Web interface for demos  
- **FAISS** – Vector similarity search  
- **SentenceTransformers** – Convert text to embeddings  
- **Transformers (FLAN-T5)** – Text generation  
- **NumPy** – Array computations  

---

## 🔹 Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/multi-agent-rag-demo.git
cd multi-agent-rag-demo
