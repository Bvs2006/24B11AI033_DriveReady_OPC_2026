# 🌾 Day 2: Raw API Calls, Python Basics & Chat History

**Project:** Multi-Farmer AI Assistant (*Kisan Sahayak*)

## 🎯 Learning goals
1. Call the LLM with the **OpenAI client** pointed at Groq (`base_url`)
2. Use **temperature** and read **token usage**
3. Use a **dict** for supply prices and **JSON** for requests and farmer records
4. Write **functions** with type hints and a **decorator** (`@log_call`)
5. Build a **chat loop with history**, `MAX_TURNS` and `try/except` error handling

## 📁 Files
| File | Description |
|---|---|
| `Day2_Kisan_Sahayak_API_and_Python.ipynb` | Day 2 notebook (Google Colab) |
| `README.md` | This guide |

## ⚙️ Setup
Add `GROQ_API_KEY` to Colab Secrets, then run top to bottom. Locally: `pip install openai`.

## 🧩 Steps
| Step | Concept | Key idea |
|---|---|---|
| 1 | OpenAI client | Same client library, different `base_url` (Groq) |
| 2 | System prompt + usage | Low temperature for facts; `response.usage` shows tokens |
| 3 | dict and JSON | `dict.get()` avoids crashes; `json.dumps` / `json.loads` convert both ways |
| 4 | Functions | Type hints, docstrings, `.lower().strip()` to clean input |
| 5 | Decorator | `@log_call` adds logging without changing the function |
| 6 | Chat with memory | Resend `history` each call; keep the system prompt plus the last `MAX_TURNS`; catch `RateLimitError` and `APIConnectionError` |

## 🧪 What to observe
- The bot should remember the farmer's name in the second message
- `get_price("Paddy Seed")` works despite capital letters
- With a small `MAX_TURNS`, older details are forgotten

## ✍️ Practice
Add `"potash"` to the dict · write a timing decorator · set `MAX_TURNS = 2` · print total tokens per call.

## 🛠️ Troubleshooting
| Problem | Fix |
|---|---|
| `KeyError` in `get_price` | Item not in `SUPPLIES`; use `.get()` (Day 4 handles this inside the tool) |
| Auth error | Check the Colab secret name is exactly `GROQ_API_KEY` |
| `input()` loop does not stop | Type `bye`, `exit` or `quit` |

## ➡️ Next: Day 3
LangChain prompt templates, chains, per-farmer memory and an automatic test runner.
