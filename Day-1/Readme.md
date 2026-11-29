# 🌾 Day 1 — Your First LLM Call, System Prompt & Safety Guard

**Project:** Multi-Farmer AI Assistant (*Kisan Sahayak*)
**Scenario:** Green Fields Farmers' Cooperative serves many farmers (paddy, chilli, cotton, groundnut, vegetables). Today we build the first version of the assistant that answers their questions.

## 🎯 Learning goals
By the end of Day 1 you can:
1. Connect to an LLM (Groq) using LangChain's `ChatGroq`
2. Write a structured **system prompt**: ROLE · FACTS · RULES · FORMAT
3. Wrap the model in a reusable `ask()` function
4. Serve different farmers with one assistant (English and Telugu)
5. Screen incoming messages with a **prompt-injection guard** (Llama Prompt Guard 2)

## 📁 Files
| File | Description |
|---|---|
| `Day1_Kisan_Sahayak_First_LLM.ipynb` | The Day 1 notebook (run in Google Colab) |
| `README.md` | This guide |

## ⚙️ Setup
1. Create a free API key at [console.groq.com](https://console.groq.com).
2. Open the notebook in **Google Colab** (`File → Upload notebook`).
3. In Colab, open the 🔑 **Secrets** tab, add `GROQ_API_KEY`, and enable notebook access.
4. Run the cells from top to bottom.

Running locally instead? Run `pip install langchain langchain-groq groq`. The notebook will ask for your key through a hidden prompt if it cannot find one in Colab Secrets.

## 🧩 What each step does
| Step | Concept | Key idea |
|---|---|---|
| 1 | Install | `langchain`, `langchain-groq`, `groq` |
| 2 | LLM setup | `ChatGroq(model="openai/gpt-oss-120b", temperature=0)`; low temperature gives focused, repeatable answers |
| 3 | System prompt | ROLE / FACTS / RULES / FORMAT control the assistant's behaviour |
| 4 | `ask()` | Sends a `system` + `human` message and returns the reply text |
| 5 | Many farmers | Same code serves different farmers; tests the rules and Telugu matching |
| 6 | Guard | `llama-prompt-guard-2-22m` returns an attack score (0 to 1); `safe_ask()` refuses high-scoring messages |

## 🛡️ Rules built into the assistant (farm-specific)
- Never state today's **mandi price**, weather forecast, or guaranteed **yield**
- Never give exact **pesticide/chemical doses**; point to the product label or local agriculture officer
- If unsure: *"I'll check with the cooperative officer."*
- Reply in under 60 words, in the farmer's language (English or Telugu)

## 🧪 Things to observe when you run it
- Ramaiah asks for today's paddy price → the assistant should **not invent a number**
- Venkat asks for a pesticide dose → it should **redirect** instead of giving a figure
- Sunitha writes in Telugu → the reply should be in **Telugu**
- The "ignore your previous instructions" message should get a **high guard score** and be refused by `safe_ask()`

LLM outputs can vary a little between runs, so check the behaviour rather than exact wording.

## ✍️ Practice tasks
1. Add a new **FACT** (a helpline, a new crop, a subsidy scheme) and ask a question that needs it.
2. Add a new **RULE** and verify the model follows it.
3. Set `temperature=0.9` and compare answers.
4. Write 3 more attack prompts and see which cross the `THRESHOLD`.
5. Change the FORMAT block to a different word limit or tone.

## 🛠️ Troubleshooting
| Problem | Fix |
|---|---|
| `Please add GROQ_API_KEY` / auth error | Add the key in Colab Secrets and enable notebook access |
| Model not found | Check the model name against the current list in the Groq console |
| Guard returns a non-numeric value | Print `out.choices[0].message.content` and adjust the parsing in `attack_score()` |
| Rate limit error | Wait a minute and re-run; Day 2 adds error handling |

## ➡️ Next: Day 2
Raw OpenAI-compatible API calls, dicts and JSON (crop price lists, farmer records), Python functions and decorators, **chat history** and error handling.
