# 🌾 Day 5: RAG (Knowledge Base) & Per-Farmer Memory

**Project:** Multi-Farmer AI Assistant (*Kisan Sahayak*)

## 🎯 Learning goals
1. Store cooperative policies in **ChromaDB**
2. Run **semantic search**: match meaning, not just keywords
3. Expose search as a `search_faq` tool (RAG)
4. Give each farmer private memory using `InMemorySaver` and `thread_id`

## 📁 Files
| File | Description |
|---|---|
| `Day5_Kisan_Sahayak_RAG_and_Memory.ipynb` | Day 5 notebook (Google Colab) |
| `README.md` | This guide |

## ⚙️ Setup
Add `GROQ_API_KEY` to Colab Secrets. The first cell installs `chromadb` with pinned OpenTelemetry versions, the same pins your mentor's notebook uses. If Colab asks you to restart the session after installing, restart and run again from the top. Chroma downloads a small embedding model the first time you use it.

## 🧩 Steps
| Step | Concept | Key idea |
|---|---|---|
| 1 | Recap tools | Price, hours and request tools; requests are saved to `requests.csv` |
| 2 | Knowledge base | `faq.upsert(...)` stores 12 sample policies; `faq.query(...)` returns the nearest ones |
| 3 | Agent with memory | `checkpointer=InMemorySaver()` and `config={"configurable": {"thread_id": ...}}` |

## 🧪 What to observe
- "Can you send fertiliser to my farm?" retrieves the **delivery** fact even though the word "delivery" isn't used
- A request of about Rs 6,000 triggers the **advance payment** and **free delivery** policies
- "What's my name, and will I pay for delivery?" combines **memory** (Ramaiah) with **RAG** (delivery fee)
- A question outside the knowledge base gets "I'll check with the cooperative officer"

All policies are **sample data**. Replace them with real ones.

## ✍️ Practice
Add 3 facts · ask something not in the knowledge base · try Telugu questions · change `n_results` from 3 to 1.

## 🛠️ Troubleshooting
| Problem | Fix |
|---|---|
| Import or version error after install | Restart the Colab runtime and re-run from the top |
| Wrong fact retrieved | Make the fact text more specific, or raise `n_results` |
| Memory does not carry over | Make sure the same `thread_id` is used for the same farmer |

## ➡️ Next: Day 6
LangGraph routing with specialist agents.
