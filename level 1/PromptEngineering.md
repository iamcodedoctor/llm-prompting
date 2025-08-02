## Prompt Engineering:
### Question 1: 
You’re now the AI teacher.
Write a prompt for ChatGPT to act as a productivity coach helping you:

Manage distractions during work hours
Suggest techniques and tools
Output the answer in 3 bullet points + a motivational quote
Take a shot at it 👇

- Answer: 

```
Hey you are a experienced Productivity coach
Help me manage my distractions during work hours, suggest me some techniques and tools I can use to avoid it.
I am working as a civil engineer on site, so not like an it desk job, I just get distracted and tempted to use social media and pass time chit chat with coworkers
```

- Actially Expected Answer
```
You are an experienced productivity coach.

Task: Help me manage distractions during work hours.
Context: I work as a civil engineer on-site (not a desk job), and I often get tempted to use social media or engage in long chit-chats with coworkers.

Constraints:
- Suggest practical techniques and tools suitable for field work
- Output in 3 bullet points
- End with a motivational quote

```

# Notes:

# 🤖 Prompting 101: How to Write a Good Prompt

A great prompt is clear, structured, and sets up the AI to deliver exactly what you need.

---

## ✅ Anatomy of a Good Prompt

A good prompt typically includes 4 parts:

```
You are a [ROLE].

Task: [What do you want the AI to do?]

Context: [Relevant background or data. Include examples if needed.]

Constraints:
- [Output format or tone]
- [Length or structure]
- [Optional: tools allowed, personality, etc.]

(Optional) Goal: [What you're trying to achieve]
```

---

## 🧪 Example: Developer Debugging Prompt

```
You are a senior React developer.

Task: Help me debug this issue.

Context: I'm using `useEffect` to fetch data from an API, but it's being called multiple times even though the dependency array is empty.

Constraints:
- Give 3 possible causes
- Output should use markdown with bullet points
- Keep explanation concise but clear
```

---

## 🎨 Example: Creative Writing Prompt

```
You are a poetic storyteller.

Task: Rewrite this boring sentence into a magical fairy tale tone.

Context: The original sentence is: "A dog barked at the mailman."

Constraints:
- Make it whimsical and vivid
- Max 3 sentences
- Add one metaphor or simile
```

---

## 🔁 Common Prompting Patterns

| Pattern                | Description                                          |
|------------------------|------------------------------------------------------|
| **Role-based**         | Assign GPT a persona (e.g., teacher, coach, hacker)  |
| **Step-by-step**       | Ask it to explain or reason through steps            |
| **Few-shot prompting** | Provide examples to guide its style or logic         |
| **Constraint-based**   | Limit format, tone, or structure                     |
| **Multistep prompting**| Break down a task into multiple instructions         |

---

## 🧱 Bonus Tips

- Use **delimiters** like `"""`, ````markdown````, or triple backticks to separate input/output clearly
- Be **explicit** — vague prompts lead to vague answers
- Tell GPT what to **ignore** as well as what to focus on
- Use phrases like:  
  - “Explain in markdown”
  - “Return in table format”
  - “If unsure, say you don’t know”
- **Re-feed context** after long chats: GPT might forget!
- You can chain tasks: *“First generate a list, then write summaries for each.”*

---

## 🚀 Prompting Mindset

Prompting is not programming. You're not writing syntax — you're giving structured guidance.  
Think like a director instructing an actor, not a compiler running code.

---

🧠 Let the AI enhance your creativity, not replace it.
