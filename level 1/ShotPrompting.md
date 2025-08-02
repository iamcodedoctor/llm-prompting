# ✍️ Zero-shot vs Few-shot Prompting (Prompting 101)

This guide explains the difference between zero-shot and few-shot prompting — and how to use them to get better results from LLMs like ChatGPT.

---

## 🎯 What is Zero-shot Prompting?

> **Zero-shot prompting** is when you ask the AI to do something **without giving any examples**.

### ✅ Example
```
Summarize this sentence in 5 words:

"Artificial intelligence is rapidly evolving."

→ "AI is growing very fast"
```

Used when:
- You want quick output
- You trust GPT to figure out the format
- The task is simple or common

---

## 🧠 What is Few-shot Prompting?

> **Few-shot prompting** means giving the AI **1–3 examples** before asking it to do the actual task.  
It’s like saying: "Here’s how I want it done — now do the next one."

### ✅ Example: Emoji Conversion

```
Convert these sentences into emojis:

Input: "I love pizza."
Output: 🍕❤️

Input: "Going to sleep now."
Output: 😴🛏️

Now convert this one:
Input: "It’s raining outside."
```

→ GPT: 🌧️☔

### ✅ Example: Active → Passive Voice

```
Convert active voice to passive voice:

Input: "Radha sings a song."
Output: "A song was sung by Radha."

Input: "Sujay eats an apple."
Output: "An apple was eaten by Sujay."

Now convert this one:
Input: "Vasco da Gama discovered sea route to India."
```

→ GPT: "Sea route to India was discovered by Vasco da Gama."

---

## 🔁 When to Use What?

| Situation                              | Use          |
|----------------------------------------|---------------|
| Fast answers with simple format        | Zero-shot     |
| Teaching GPT your format/style         | Few-shot      |
| Mimicking a tone, pattern, or logic    | Few-shot      |
| Precise formatting (logs, tables, JSON)| Few-shot      |

---

## 💡 Tips for Few-shot Prompts

- Use **clear input/output structure**
- Separate with **labels** like `Input:` and `Output:`
- Stick to 1–3 examples — too many can eat tokens
- Works best for **transformations, formatting, mimicry**

---

Mastering these techniques makes your prompts consistent, powerful, and reusable.  
Train the model like a teammate — by showing it exactly how you want things done.
