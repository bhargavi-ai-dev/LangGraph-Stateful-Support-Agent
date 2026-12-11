# Stateful AI Customer Support Router (LangGraph & LangChain)

## 📌 Project Overview
A Python-based stateful AI agent built using **LangGraph**, **LangChain**, and **Groq LLM** (`openai/gpt-oss-20b`). It dynamically inspects incoming customer queries, classifies urgency using shared graph state, and routes requests through conditional edges either to an immediate human escalation path or an automated LLM response generator.

## 🏗️ Graph Architecture & Logic
1. **Shared Agent State (`TypedDict`):** Tracks `query`, `category`, and `reply` across execution nodes.
2. **Classifier Node (`classify_node`):** Evaluates incoming messages to detect urgent keywords (e.g., *refund*, *urgent*) and updates the routing state.
3. **Conditional Routing (`add_conditional_edges`):**
   - **Urgent Path (`urgent_handler`):** Immediately escalates critical issues to a Senior Support Manager without delay.
   - **Standard Path (`ai_responder`):** Uses `ChatGroq` via LangChain to generate polite, concise automated responses for routine queries.

## 🛠️ Tech Stack
- **Language:** Python
- **Agent Frameworks:** LangGraph (`StateGraph`), LangChain (`langchain-groq`, `langchain-core`)
- **LLM Inference:** Groq API (`openai/gpt-oss-20b`)
- **Environment:** Google Colab / Jupyter Notebook (`.ipynb`)

## 🚀 How to Run
1. Open `LangGraph_Customer_Support_Router.ipynb` in **Google Colab** or Jupyter.
2. Install dependencies:
   ```bash
   pip install langgraph langchain-groq langchain-core
   ```
3. Replace `"YOUR_GROQ_API_KEY"` with your active Groq API key and run all cells.
