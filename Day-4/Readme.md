# 🌾 Day 4: Tools, Structured Output & the Supply-Request Agent

**Project:** Multi-Farmer AI Assistant (*Kisan Sahayak*)

## 🎯 Learning goals
1. Turn chat text into validated data using a **Pydantic** model and `with_structured_output`
2. Write tools with `@tool`: `get_price`, `is_open`, `log_request`
3. Build an **agent** with `create_agent` that decides when to call tools
4. Save requests to **Google Sheets**, with a local `requests.csv` fallback
5. Keep a separate conversation for each farmer

## 📁 Files
| File | Description |
|---|---|
| `Day4_Kisan_Sahayak_Tools_and_Agent.ipynb` | Day 4 notebook (Google Colab) |
| `README.md` | This guide |

## ⚙️ Setup
1. Add `GROQ_API_KEY` to Colab Secrets.
2. Run the install cell (`langchain`, `langchain-groq`, `gspread`).
3. When asked, sign in to Google so the notebook can create the sheet. If it can't, rows go to `requests.csv`.

## 🧩 Steps
| Step | Concept | Key idea |
|---|---|---|
| 1 | Storage | `save_row()` writes to a sheet when available, otherwise to CSV |
| 2 | Model and tools | `SupplyRequest` uses `Literal` and `ge=1`; the tool docstring tells the model when to use it; `log_request` validates before saving |
| 3 | Direct tests | `extractor.invoke(...)` returns a `SupplyRequest`; `get_price.invoke({...})` runs a tool by hand |
| 4 | Agent | Rules force tool use and make the agent ask for missing details before saving |
| 5 | `pretty_print()` | Shows messages, tool calls and results |

## 🧪 What to observe
- 3 bags of urea at the sample price should give **Rs 810**
- Ramaiah's full request is saved as **one row**
- Lakshmi's request has no date, so the agent should **ask** before saving
- An unknown item such as potash returns a helpful message instead of crashing

## ✍️ Practice
Add a `check_stock` tool · add `potash` to `SUPPLIES`, `UNITS` and the `Literal` · try `qty = -2` and watch validation reject it.

## 🛠️ Troubleshooting
| Problem | Fix |
|---|---|
| Google sign-in fails | The notebook falls back to `requests.csv`; open the Colab file panel to view it |
| Agent saves too early | Make the "ask for missing details" rule stricter |
| Tool never called | Improve the tool's docstring and the system prompt rules |

## ➡️ Next: Day 5
RAG with ChromaDB and memory using `thread_id`.
