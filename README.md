# ⚡ MindForge — AI Learning Toolkit

A single-file AI-powered web application that connects to Gemini, OpenAI, or Claude APIs and offers 9 intelligent learning tools.

---

## 🚀 Features

### ✅ Core Requirements
| Requirement | Status |
|-------------|--------|
| Takes text input from user | ✅ Textarea with auto-resize |
| Sends input to LLM API | ✅ Gemini / OpenAI / Claude |
| Displays model response | ✅ Rendered Markdown output |
| Handles empty inputs | ✅ Error message + shake animation |
| At least 3 custom prompts | ✅ **9 modes included** |

### ✅ Bonus Challenges
| Bonus | Status |
|-------|--------|
| Chat history | ✅ Maintained per session (last 10 turns sent as context) |
| Web interface with HTML/CSS | ✅ Full dark-theme UI |
| Markdown rendering | ✅ via `marked.js` |
| Loading animation | ✅ Bouncing dots + rotating phrases |

---

## 🎛️ The 9 AI Modes

| Icon | Mode | What it does |
|------|------|-------------|
| 🔭 | **Explain a Concept** | Deep structured explanation with analogies & examples |
| 🧸 | **Explain Like I'm 5** | Super simple language, relatable analogies |
| 📋 | **Summarize Text** | TL;DR + key points + main takeaway |
| 🎯 | **Generate Quiz** | 5 multiple-choice questions with answers |
| 🃏 | **Flashcards** | 8 study cards (front/back format) |
| ✍️ | **Rewrite Professionally** | Polished version + list of changes made |
| 💼 | **Interview Questions** | Conceptual + technical + behavioral questions |
| 📅 | **Study Plan** | Week-by-week structured learning path |
| 🔢 | **Convert to Bullets** | Structures any text into clean bullet points |

---

## 🛠️ Setup & Usage

### Option 1: Direct Open (No Server Needed)
```bash
# Just open the file in any modern browser
open ai_tool.html
# or double-click ai_tool.html in your file explorer
```

### Option 2: Local Server (Recommended for CORS)
```bash
# Python
python -m http.server 8000

# Node.js
npx serve .

# Then visit: http://localhost:8000/ai_tool.html
```

---

## 🔑 API Key Setup

When you open the app, a modal will appear asking for your API key.

### Gemini (Recommended — Free Tier Available)
1. Go to [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Click **Create API Key**
3. Copy and paste into the app

### OpenAI
1. Go to [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Click **Create new secret key**
3. Uses `gpt-4o-mini` model

### Anthropic Claude
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Navigate to API Keys
3. Uses `claude-haiku-4-5` model

> **Security:** Your API key is stored only in `sessionStorage` — it is cleared when you close the browser tab and never sent to any third-party server.

---

## 🧪 Demo Mode

Don't have an API key? Click **"Try Demo"** in the modal to use pre-built sample responses for Explain, ELI5, and Quiz modes.

---

## 📁 Project Structure

```
ai_tool.html    ← Everything in one file (HTML + CSS + JS)
README.md       ← This file
```

All dependencies are loaded via CDN:
- `marked.js` — Markdown rendering
- `highlight.js` — Code syntax highlighting
- `Google Fonts` — Syne + DM Mono + Lora

---

## 🎨 Design Highlights

- **Dark theme** with lime-green (`#b5f065`) accent
- **Animated grid background** with radial glow
- **Smooth message animations** on send/receive
- **Auto-resizing textarea** (up to 6 lines)
- **Copy button** on AI responses (hover to reveal)
- **Toast notifications** for errors and successes
- **Responsive sidebar** with mode descriptions
- **Char counter** with warning states

---

## 📋 Sample Prompts to Try

**🔭 Explain a Concept:**
> "What is recursion?" / "Explain gradient descent" / "What is TCP/IP?"

**🧸 ELI5:**
> "Explain machine learning" / "What is the internet?"

**📋 Summarize:**
> Paste any article, essay, or document

**🎯 Quiz:**
> "Python basics" / "World War II" / "Data structures"

**📅 Study Plan:**
> "Learn JavaScript in 4 weeks" / "Study for GATE exam in 3 months"

---

## 🔧 Customization

To add a new mode, add an object to the `MODES` array in the `<script>` section:

```javascript
{
  id: 'mymode',
  icon: '🚀',
  name: 'My Custom Mode',
  desc: 'Short description',
  placeholder: 'Input placeholder text...',
  system: `Your system prompt here. Tell the AI how to behave and format responses.`
}
```

---

## 🎥 Demo Video

A 2-minute walkthrough demonstrating:
1. Connecting an API key (or using Demo mode)
2. Using the **Explain a Concept** mode
3. Using the **Quiz Generator** mode
4. Showing **chat history** persistence
5. Switching modes mid-conversation

*(Record using OBS, Loom, or any screen recorder)*

---

## 📄 License

MIT — Free to use and modify.
