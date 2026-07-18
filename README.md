# Memory-Driven AI with LangGraph

A hands-on YouTube series exploring every major type of AI memory — from simple buffers to self-reflecting agents — built with LangGraph and Python.

## Episodes

### 01 — Conversational Buffer Memory: The Simplest Way to Give AI Context
The starting point for every memory system. Learn how to store the full conversation history and pass it back to the model on every turn. Understand why this works for short chats and where it breaks down.
**Notebook:** `01_conversational_buffer_memory.ipynb`

---

### 02 — Sliding Window Memory: Keep It Recent, Keep It Relevant
Instead of keeping everything, keep the last N messages. Explore how a fixed-size window preserves recent context without blowing up your token budget.
**Notebook:** `02_sliding_window_memory.ipynb`

---

### 03 — Summary Memory: When Less Is More
Summarize the conversation instead of storing it raw. See how an LLM can compress its own history into a running summary that fits neatly into the context window.
**Notebook:** `03_summary_memory.ipynb`

---

### 04 — Summary Buffer Memory: The Best of Both Worlds
Combine a live buffer with a rolling summary. Keep recent messages verbatim and summarize the older ones — so your agent gets both recency and long-term context.
**Notebook:** `04_summary_buffer_memory.ipynb`

---

### 05 — Token Buffer Memory: Memory That Respects Your Context Limit
Trim memory by token count, not message count. Learn how to stay within model limits precisely, and why tokens are a better unit of measurement than messages.
**Notebook:** `05_token_buffer_memory.ipynb`

---

### 06 — Vector Store Memory: Search Your Past Conversations
Move beyond linear history. Store memories as embeddings and retrieve only what's relevant to the current query — the foundation of long-term, scalable AI memory.
**Notebook:** `06_vector_store_memory.ipynb`

---

### 07 — Entity Memory: Teaching AI to Remember People & Things
Extract and track named entities (people, places, objects) across a conversation. Build an agent that maintains a live knowledge base about the world it's discussing.
**Notebook:** `07_entity_memory.ipynb`

---

### 08 — Episodic Memory: Giving AI a Personal History
Store memories as discrete episodes — specific events that happened at a specific time. Learn how episodic memory mimics human autobiographical recall.
**Notebook:** `08_episodic_memory.ipynb`

---

### 09 — Semantic Memory: What Your AI Actually Knows
Separate facts from conversations. Build a semantic memory layer where the agent stores general world knowledge it can reference across any session.
**Notebook:** `09_semantic_memory.ipynb`

---

### 10 — Procedural Memory: AI That Remembers How to Do Things
Encode skills and workflows into memory. Build an agent that learns and reuses step-by-step procedures instead of rediscovering them every time.
**Notebook:** `10_procedural_memory.ipynb`

---

### 11 — Self-Reflection Memory: AI That Learns From Itself
Give your agent the ability to reflect on past interactions, critique its own responses, and update its memory based on what worked and what didn't.
**Notebook:** `11_self_reflection_memory.ipynb`

---

### 12 — Memory Routing: Choosing the Right Memory at the Right Time
Build a unified memory system that routes queries to the right memory type — episodic, semantic, procedural, or vector — depending on the context.
**Notebook:** `12_memory_routing.ipynb`

---

### 13 — Forgetting & Decay: Why Your AI Needs to Forget
Not all memories should last forever. Implement forgetting mechanisms and memory decay to keep your agent's knowledge fresh, relevant, and efficient.
**Notebook:** `13_forgetting_and_decay.ipynb`

---

## Prerequisites

- Python 3.10+
- LangGraph
- LangChain
- An Anthropic or OpenAI API key

## Setup

```bash
pip install langgraph langchain langchain-community
```

Clone the repo and run each notebook in order for the best learning experience.
