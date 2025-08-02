# 🧠 Level 5.16 – Training GPTs with Custom Docs

## 🎯 Goal:
Teach the GPT new knowledge using PDFs, Markdown files, or structured documents by uploading them into its knowledge base.

---

## 📘 How Custom Docs Work:
- You upload files: PDFs, `.md`, `.txt`, `.csv`, `.json`, etc.
- The GPT reads and indexes them.
- When users ask, it pulls answers directly from those files, just like a human would refer to a manual.
- Supports **source citations**, so you know exactly where an answer came from.

---

## ✅ Benefits:
- Train GPTs on **internal company manuals**.
- Make GPTs **experts in niche tools or datasets**.
- Personalize GPTs for **documentation**, **research**, or **support roles**.

---

## ⚙️ Supported File Types:
| Type       | Description                 |
|------------|-----------------------------|
| `.pdf`     | Scanned or text-based PDFs  |
| `.md`      | Markdown files              |
| `.csv`     | Tabular structured data     |
| `.txt`     | Plain text content          |
| `.json`    | Structured config or logs   |
| `.docx`    | Word documents (limited)    |

---

## 🧪 MiniTask 5.16

### ✅ Prompt:

```markdown
You are an AI assistant trained using a company's internal React Native best practices manual (uploaded as PDF). Now answer this:

"What folder structure should I follow when using Expo Router with large codebases?"

✅ Expected Behavior:
- If doc is uploaded: Answer based on it, citing the file source.
- If doc is not uploaded: Respond with — "Documentation not available."
```

---

