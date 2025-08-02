# 🌳 3.2 – Tree-of-Thought (ToT) Prompting

Tree-of-Thought prompting asks GPT to explore multiple strategies or options, compare them, and select the best. It mimics decision-making trees used by humans.

---

## ✅ What is Tree-of-Thought Prompting?

Instead of solving linearly, GPT breaks down the problem into **branches** (options), evaluates them, and converges on the optimal one.

**Best for:**
- Strategy planning
- Decision making
- Tool comparisons
- Architecture or tech stack selection

---

## 🧱 Prompt Template

```
You are an expert [strategist / engineer / domain expert].

Task: Explore multiple ways to solve this or make a choice.

Context: [insert real-world need]

Constraints:
- Break into 2–3 strategies/classes/branches
- Compare options using clear parameters
- Score or rate each option
- Recommend the best with reason
```

---

## 🧪 Mini Task (User Answer)

```
You are an automobile expert.

Task: I am planning to buy a bike under 3 lakh rupees.

Context: I have 3 lakh rupees, and I want a bike for daily commute and occasional 200–250km weekend tours.

Constraints:
- Consider 3 types of bikes:
    - Naked (RTR 310, MT-15, CB300R)
    - Commuter (RE Classic 350, CB350, Jawa 42)
    - Sports (R15, RC200, RS200)
- Rate each class from 1–10 for:
    - Performance, Looks, Comfort, Mileage, Touring Capabilities
- Then pick the best class
- Compare bikes inside that class using same parameters
```

---

## ✅ Evaluation: 9.5 / 10

- Branches (bike classes) were clear
- Evaluation criteria well-defined
- Follow-up instruction to compare within chosen class was excellent
- Small grammar tweaks would make it perfect
