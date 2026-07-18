# **Memory-Driven AI with LangGraph**
Welcome to the **Memory-Driven AI with LangGraph** repository!
This series is a hands-on exploration of every major type of AI memory — from simple conversational buffers to self-reflecting, decay-aware agents — built with **LangGraph** and **Python**.
Each notebook walks you through a real, runnable example so you can understand not just *how* each memory type works, but *when* to use it in production agentic systems.

---

## 🐍 **Install Python Using Miniconda / Miniforge**
To keep your AI projects clean and organized, it is recommended to use **conda environments**. Follow the steps below to install Miniforge and set up your environment.

---

### 🔗 **Download Miniforge for macOS (ARM64)**
Download from the official repository:
https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-arm64.sh

---

### 💻 **Install Miniforge**
Run the following commands:
```bash
chmod +x ~/Downloads/Miniforge3-MacOSX-arm64.sh
sh ~/Downloads/Miniforge3-MacOSX-arm64.sh
source ~/miniforge3/bin/activate
```

---

### 🧱 **Create a project-specific conda environment**
```bash
conda create --prefix ./env python=3.13
conda activate ./env
```

---

### 📦 **Install packages from requirements.txt**
```bash
pip install -r requirements.txt
```

Your Memory-Driven AI with LangGraph environment is ready to build powerful, memory-aware AI agents 🚀

---

# **📺 Episode Breakdown**

### **01. Conversational Buffer Memory: The Simplest Way to Give AI Context**
- The starting point for every memory system.
- Store the full conversation history and pass it back to the model on every turn.
- Understand why this works for short chats and where it breaks down.

**Notebook:** `01_conversational_buffer_memory.ipynb`

---

### **02. Sliding Window Memory: Keep It Recent, Keep It Relevant**
- Instead of keeping everything, keep the last N messages.
- Explore how a fixed-size window preserves recent context without blowing up your token budget.

**Notebook:** `02_sliding_window_memory.ipynb`

---

### **03. Summary Memory: When Less Is More**
- Summarize the conversation instead of storing it raw.
- See how an LLM can compress its own history into a running summary that fits neatly into the context window.

**Notebook:** `03_summary_memory.ipynb`

---

### **04. Summary Buffer Memory: The Best of Both Worlds**
- Combine a live buffer with a rolling summary.
- Keep recent messages verbatim and summarize the older ones for both recency and long-term context.

**Notebook:** `04_summary_buffer_memory.ipynb`

---

### **05. Token Buffer Memory: Memory That Respects Your Context Limit**
- Trim memory by token count, not message count.
- Learn how to stay within model limits precisely, and why tokens are a better unit of measurement than messages.

**Notebook:** `05_token_buffer_memory.ipynb`

---

### **06. Vector Store Memory: Search Your Past Conversations**
- Move beyond linear history.
- Store memories as embeddings and retrieve only what's relevant to the current query — the foundation of long-term, scalable AI memory.

**Notebook:** `06_vector_store_memory.ipynb`

---

### **07. Entity Memory: Teaching AI to Remember People & Things**
- Extract and track named entities (people, places, objects) across a conversation.
- Build an agent that maintains a live knowledge base about the world it's discussing.

**Notebook:** `07_entity_memory.ipynb`

---

### **08. Episodic Memory: Giving AI a Personal History**
- Store memories as discrete episodes — specific events that happened at a specific time.
- Learn how episodic memory mimics human autobiographical recall.

**Notebook:** `08_episodic_memory.ipynb`

---

### **09. Semantic Memory: What Your AI Actually Knows**
- Separate facts from conversations.
- Build a semantic memory layer where the agent stores general world knowledge it can reference across any session.

**Notebook:** `09_semantic_memory.ipynb`

---

### **10. Procedural Memory: AI That Remembers How to Do Things**
- Encode skills and workflows into memory.
- Build an agent that learns and reuses step-by-step procedures instead of rediscovering them every time.

**Notebook:** `10_procedural_memory.ipynb`

---

### **11. Self-Reflection Memory: AI That Learns From Itself**
- Give your agent the ability to reflect on past interactions and critique its own responses.
- Update memory based on what worked and what didn't.

**Notebook:** `11_self_reflection_memory.ipynb`

---

### **12. Memory Routing: Choosing the Right Memory at the Right Time**
- Build a unified memory system that routes queries to the right memory type.
- Dynamically select episodic, semantic, procedural, or vector memory depending on context.

**Notebook:** `12_memory_routing.ipynb`

---

### **13. Forgetting & Decay: Why Your AI Needs to Forget**
- Not all memories should last forever.
- Implement forgetting mechanisms and memory decay to keep your agent's knowledge fresh, relevant, and efficient.

**Notebook:** `13_forgetting_and_decay.ipynb`

---

## ✅ **Prerequisites**
- Python 3.11+
- LangGraph
- LangChain
- An Anthropic or OpenAI API key

---

## 📄 **requirements.txt**
```
langgraph>=0.2.0
langchain>=0.3.0
langchain-community>=0.3.0
langchain-openai>=0.2.0
langchain-anthropic>=0.2.0
langgraph-checkpoint>=1.0.0
chromadb>=0.5.0
tiktoken>=0.7.0
pydantic>=2.0.0
python-dotenv>=1.0.0
jupyter>=1.0.0
```

---

## ⚙️ **Setup**
```bash
pip install -r requirements.txt
```

Clone the repo and run each notebook in order for the best learning experience:
```bash
git clone <your-repo-url>
cd memory-driven-ai-langgraph
jupyter notebook
```

---

## 🤝 **Contributing**
Got suggestions or improvements?
Feel free to open an issue or submit a pull request.

---

## 📜 **License**
This project is licensed under the **MIT License**.
See the `LICENSE` file for details.

---

## 📬 **Stay Connected**
- [YouTube Channel](https://www.youtube.com/@YashJainIO))
- [LinkedIn](https://www.linkedin.com/in/yashjainio)

---

Thank you for checking out **Memory-Driven AI with LangGraph**!
Happy building with AI 🚀
