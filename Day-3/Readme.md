# 🌾 Day 3: LangChain Chains, Per-Farmer Memory & Automatic Tests

**Project:** Multi-Farmer AI Assistant (*Kisan Sahayak*)

## 🎯 Learning goals
1. Build a prompt with `ChatPromptTemplate` and `MessagesPlaceholder`
2. Create a chain: `prompt | llm | StrOutputParser()`
3. Keep a **separate history for each farmer**
4. Test the bot automatically from a **CSV** of questions

## 📁 Files
| File | Description |
|---|---|
| `Day3_Kisan_Sahayak_Chains_and_Memory.ipynb` | Day 3 notebook (Google Colab) |
| `test.csv` | Sample test cases (`question`, `must_include`); the notebook also creates it |
| `README.md` | This guide |

## ⚙️ Setup
Add `GROQ_API_KEY` to Colab Secrets and run top to bottom. Locally: `pip install langchain langchain-groq`.

## 🧩 Steps
| Step | Concept | Key idea |
|---|---|---|
| 1 | Prompt template and chain | System rules, a history slot and the question, piped into the model and parser |
| 2 | Per-farmer memory | `histories[farmer_id]` keeps Ramaiah's and Lakshmi's chats apart |
| 3 | Test runner | Each row passes if the `must_include` text appears in the answer |

## 🧪 What to observe
- Ramaiah is asked his name and answers correctly; Lakshmi's chat knows nothing about Ramaiah
- Tests such as "10 kg paddy seed" (expects `600`) and "Is the office open on Sunday?" (expects `closed`) should mostly pass
- Mandi-price questions should answer with "check with the cooperative officer"

A failed test can mean a wording mismatch rather than a wrong answer, so read the printed reply before changing the prompt.

## ✍️ Practice
Add more tests (including Telugu) · remove a rule and write a test that catches it · keep only `history[-6:]` per farmer.

## 🛠️ Troubleshooting
| Problem | Fix |
|---|---|
| `FileNotFoundError: test.csv` | Run the cell that writes `test.csv` first, or upload the file to Colab |
| All tests fail | Check the key and model name; print one `chain.invoke(...)` result |

## ➡️ Next: Day 4
Tools, structured output and saving supply requests.
