# ✍️ Level 1: Prompting Mastery – Full Summary

This level teaches you to command ChatGPT like a pro: with clarity, structure, and control.

---

## ✅ 1.1 – Prompt Structure: Role → Task → Context → Constraints

**Prompt Blueprint:**
```
You are a [ROLE].

Task: [What should GPT do?]

Context: [Relevant input or background.]

Constraints:
- [Format, tone, structure, etc.]
```

Use this to eliminate vagueness and guide GPT precisely.

---

## ✅ 1.2 – Zero-shot vs Few-shot Prompting

| Type       | Description                              |
|------------|------------------------------------------|
| Zero-shot  | Ask without examples (fast, generic)     |
| Few-shot   | Give 1–3 examples to teach format/style  |

**Few-shot Example:**
```
Input: "Radha sings a song."
Output: "A song was sung by Radha."

Input: "Sujay eats an apple."
Output: "An apple was eaten by Sujay."

Now convert: "He drinks water."
```

---

## ✅ 1.3 – Delimiters and Code Blocks

Use delimiters to cleanly separate input, output, or instructions.

| Delimiter      | Use Case                     |
|----------------|------------------------------|
| `"""`          | Wrap paragraphs or text input |
| ````markdown```| Output markdown cleanly       |
| ```js ``` etc. | Highlight and return code     |

Helps GPT avoid mixing input and output, and format cleanly.

---

## ✅ 1.4 – Prompting for Clarity: Lists, Markdown, Tables

Add formatting constraints:

| Instruction             | Output Style               |
|-------------------------|----------------------------|
| “bullet points”         | `- Item`                   |
| “checklist”             | `- [ ] Task`               |
| “markdown table”        | `| Col1 | Col2 |`          |
| “code block only”       | Returns code, no text      |
| “JSON only”             | `{"key": "value"}`         |

Use these to get UI-ready or structured output.

---

## ✅ 1.5 – Role-Based Prompting

Tell GPT who it is:

| Role               | GPT Behavior                    |
|--------------------|----------------------------------|
| “UX Expert”        | Design feedback, visual clarity |
| “Coach”            | Motivational, practical advice  |
| “Senior Dev”       | Optimized code, concise review  |

Works great with formatting + constraints.

**Example:**
```
You are a senior software architect.

Task: Review this API structure and suggest 3 improvements.

Constraints:
- Output in markdown bullet points
```

---

## 🧠 Final Takeaways

✅ Combine Role + Task + Context + Constraints  
✅ Use Few-shot for style/structure control  
✅ Use delimiters to isolate inputs  
✅ Force markdown/tables/checklists for clean output  
✅ Role = lens. Use it to change GPT’s tone and focus

---

🎯 You now prompt like a pro. Time to apply it to real-world workflows.
