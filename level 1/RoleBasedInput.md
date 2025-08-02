# 🎭 Role-Based Prompting (Prompting 101 – 1.5)

Role-based prompting improves GPT responses by assigning it a clear identity or persona. This helps guide tone, focus, and context.

---

## ✅ Why Use a Role?

Assigning GPT a specific role helps shape how it "thinks" and responds.

| Role               | Behavior GPT Adopts                      |
|--------------------|------------------------------------------|
| UI/UX Expert       | Design-focused responses                 |
| Senior Developer   | Scalable, maintainable code              |
| Tutor/Teacher      | Clear, step-by-step explanation          |
| Bash Hacker        | Minimal CLI commands                     |
| Product Manager    | Planning, prioritization                 |
| Resume Reviewer    | Impactful language, career-focused tips  |
| Fitness Coach      | Goal-specific workout optimization       |
| Cybersecurity Expert | Focused on risks, exploits, hardening |

---

## 🧱 Role-Based Prompt Template

```
You are a [ROLE].

Task: [What do you want GPT to do?]

Context: [Any details or examples GPT should consider.]

Constraints:
- [Formatting style]
- [Tone or brevity]
- [Technical/language restrictions]
```

---

## 🧪 Example Prompt

```
You are a very experienced Calisthenics Fitness Coach.

Task: Help me improve my workout for bulking.

Context: I will share my workout routine for a full week. Help me optimize it for gaining muscle mass.

Constraints:
- Point out weaknesses in the current workout
- Return the improved version as a markdown table
- Explain the changes made
- Keep focus on bulking, not cutting or leaning
```

---

## 💡 Tips

- Pair with constraints like “no explanation,” “markdown only,” or “respond as JSON.”
- Can stack with other techniques (few-shot, formatting, system instructions).
- Roles can be fun too: "You're a sarcastic pirate explaining OAuth."

---

Role = Context.  
Use it like a lens that shapes how GPT sees your task.
