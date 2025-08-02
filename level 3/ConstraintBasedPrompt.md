# 🧱 3.3 – Constraint-Based Prompting

Constraint-based prompting forces GPT to operate within **strict rules and formats**. It’s used when accuracy, structure, and reliability are essential.

---

## ✅ What is Constraint-Based Prompting?

This technique defines:
- What **must be done**
- What **must not** be done
- How the **output must look**
- What to do if the input is **invalid or incomplete**

---

## 🧠 When to Use

| Use Case                   | Example Constraint                    |
|----------------------------|----------------------------------------|
| Output format enforcement  | “Return as JSON only”                 |
| Avoid unwanted behavior    | “Do not explain anything”             |
| Structure control          | “Include only fields: name, score”    |
| Logic enforcement          | “If field is missing, return error”   |
| Style enforcement          | “Return markdown table only”          |

---

## 🧱 Prompt Template

```
You are a [domain expert].

Task: [What should GPT do.]

Context: [Explain scenario or give input.]

Constraints:
- DO NOT do [behavior or output]
- Output must follow [format]
- Handle missing/extra input by [rule]
```

---

## 🧪 Mini Task (User Answer)

```
You are a 5+ years experienced Fitness Coach.

Task: Design me a weekly workout routine in calisthenics for muscle growth.

Context: I’m 28, already fit enough to do 10 pushups and 5 pull-ups. I want to bulk up using calisthenics.

Constraints:
- Must be **calisthenics only**, **no equipment**
- Limited to **30 minutes/day including warmup/cooldown**
- Must focus on **muscle growth**
- Do NOT include intermediate/advanced movements
- Do NOT suggest equipment-based routines
- Saturday and Sunday are compulsory REST
- Output must be a **markdown table**
- Do not explain the exercises — but explain **why you chose the frequency**
```

---

## ✅ Evaluation: **9.7 / 10**

- ✔️ Strong DO/DO NOT constraints
- ✔️ Formatting locked (table only)
- ✔️ Clarity and real-world context
- ✔️ Smart logic control ("explain frequency, not exercises")

Minor typo noted, otherwise top-tier execution.

---

Constraint-based prompts are perfect for dev work, document generation, form validation, and structured planning — where creativity needs a leash.
