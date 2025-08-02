# 🧠 5.13 – GPT Memory Boundaries & Permissions

## 🎯 Goal:
Define what your custom GPTs can remember, for how long, and what not to store — to maintain privacy, relevance, and task focus.

---

## 📌 Memory Control Prompt Snippet

```markdown
## 🧠 Memory Settings

- Store only task-relevant knowledge (e.g., ongoing recon or current app state).
- Forget all unrelated, personal, or cross-domain inputs.
- Do not store credentials, access tokens, or session data.
- Discard memory after 30 minutes of inactivity unless explicitly asked to remember.
- If unsure whether to remember, ask the user first.
```

---

## 🔒 Memory Policy Table

| GPT Role                 | What It Can Remember                     | What It Must Never Store                           |
|-------------------------|------------------------------------------|----------------------------------------------------|
| Bug Bounty Hunter GPT   | Current target, scope, recon steps       | Tokens, auth headers, VPN creds                    |
| Django Architect GPT    | Current project structure, endpoints     | User passwords, API keys                           |
| React Native Tutor GPT  | User's skill level, current project      | Anything from other GPTs, unrelated backend logic  |
| Creativity & UI GPT     | Current design layout                    | Credentials, business logic, private brand assets  |
| Linux & Bash Ops GPT    | Current cron jobs, backup plans          | SSH keys, system secrets                          |

---

## ✅ Best Practices

- Use phrases like:  
  _“Do you want me to remember this recon target?”_

- Provide a reset/forget command for memory clearance.

- Always request user consent for anything beyond the current session.
