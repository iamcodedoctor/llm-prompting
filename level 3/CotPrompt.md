# 🔗 3.1 – Chain-of-Thought (CoT) Prompting

Chain-of-Thought prompting encourages GPT to reason step-by-step instead of jumping to a conclusion. This improves accuracy in logic-based, math, or debugging problems.

---

## ✅ What is Chain-of-Thought Prompting?

Rather than solving directly, GPT is instructed to explain and walk through each logical step.

**Best for:**
- Math problems
- Logic puzzles
- Multi-step reasoning
- Debugging and root-cause tracing

---

## 🧱 Prompt Template

```
You are an expert in [subject].

Task: Solve this problem step-by-step using reasoning.

Problem:
[insert problem]

Constraints:
- Use structured steps
- Don’t jump to the final answer
- Return the final answer at the end
```

---

## 🧪 Mini Task (User Answer)

```
You are expert in mathematics and algebra.

Task: Calculate the hypotenuse of a triangle with sides measuring 8cm and 15cm.

Context: Use the Pythagoras theorem to solve the above-mentioned problem.

Constraints:
- Use the formula h² = a² + b²
- Example: If a=3, b=4 → h = √(3² + 4²) = 5
- Follow the same style
- Return only the final answer, no extra explanation
```

---

## ✅ Evaluation: 9 / 10

- Very clear task and structure
- Used concrete mathematical instruction
- Constraints were strong
- Just needed a slightly cleaner “step-by-step” request for full marks
