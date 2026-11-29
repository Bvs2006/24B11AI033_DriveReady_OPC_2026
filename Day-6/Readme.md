# 🌾 Day 6: LangGraph Routing with Specialist Agents

**Project:** Multi-Farmer AI Assistant (*Kisan Sahayak*)

## 🎯 Learning goals
1. Classify a farmer's **intent** with structured output (`request` / `faq` / `other`)
2. Share a `TypedDict` **state** between graph steps
3. Build a LangGraph with **nodes, edges and conditional routing**
4. Use two **specialist agents** (supply-request and policy/FAQ)
5. **Visualise** the graph and **stream** its steps

## 📁 Files
| File | Description |
|---|---|
| `Day6_Kisan_Sahayak_LangGraph_Routing.ipynb` | Day 6 notebook (Google Colab) |
| `README.md` | This guide |

## ⚙️ Setup
Add `GROQ_API_KEY` to Colab Secrets and run top to bottom. The notebook installs `langgraph` and `chromadb` (with the same OpenTelemetry pins as Day 5). It re-creates the Day 4 and 5 tools so you can start here without running earlier days.

## 🧩 Steps
| Step | Concept | Key idea |
|---|---|---|
| 1 | Recap | Tools and knowledge base |
| 2 | Intent classifier | `llm.with_structured_output(Intent)` |
| 3 | State | `CoopState` holds `message`, `intent` and `reply` |
| 4 | Minimal graph | New graph, add nodes, connect edges, compile |
| 5 | Specialist agents | Each agent gets only the tools it needs |
| 6 | Full graph | `add_conditional_edges("classify", route, {...})`, then diagram and streaming tests |

## 🧪 What to observe
- "Do you deliver to my village?" routes to **faq**
- "I'm Ramaiah from Kavali, book 3 bags of urea for 24 Dec" routes to **request** and saves a row to `requests.csv`
- "Good morning!" routes to **other**
- `graph.stream(..., stream_mode="updates")` prints the classifier step first, then the specialist's reply

Day 6 agents are stateless per message. To add memory, combine the Day 5 checkpointer with the graph (see practice task 4).

## ✍️ Practice
Add a `complaint` intent and node · add a `crop_advice` agent · test ambiguous messages like "urea?" · add a `thread_id` checkpointer.

## 🛠️ Troubleshooting
| Problem | Fix |
|---|---|
| Graph picture does not render | The notebook prints the Mermaid text instead; paste it into mermaid.live |
| Wrong intent | Improve the `Intent` field description with examples |
| Import error | Restart the runtime after installing, then re-run |

## 🎉 Finished
You now have the full pipeline: prompt → API → chains → tools → RAG → routed agents.
