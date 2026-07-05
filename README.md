# 📖 Storybook — AI Edge Gallery Agent Skill

An interactive storybook Agent Skill for [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery), powered by **Gemma 4** on-device inference.

## ✨ Features

- **AI-Generated Stories** — Gemma 4 creates unique, personalized stories on-device
- **Interactive Book UI** — Beautiful page-turning animations with swipe/tap navigation
- **Dark & Light Themes** — Automatically chosen based on story mood
- **Emoji Illustrations** — Each page features character/scene emojis
- **Mobile-First** — Designed for smartphone reading with touch gestures
- **100% Offline** — All inference runs on-device, no internet needed

## 🚀 How to Install

### Method 1: From URL (Recommended)
1. Host this folder on GitHub Pages or any web server
2. In AI Edge Gallery, open Agent Skills → (+) → "Load skill from URL"
3. Enter your hosted URL pointing to the `storybook/` folder

### Method 2: Local Import
```bash
adb push storybook/ /sdcard/Download/
```
Then in the app: Agent Skills → (+) → "Import local skill" → Select the `storybook/` folder

### Method 3: From Featured List
If this skill is listed in the community-featured skills, just tap to add it.

## 📱 How to Use

1. Open **Agent Skills** in AI Edge Gallery with **Gemma 4** selected
2. Type any of these triggers:
   - "Tell me a story"
   - "I want a bedtime story about a space cat"
   - "Make up a fairy tale about a brave mouse"
   - "Story time! A dragon who loves baking"
3. Gemma 4 generates the story and opens it in the interactive storybook
4. **Swipe left/right** or **tap edges** to turn pages
5. Tap 🌙/☀️ to toggle dark/light theme

## 🎨 Story Genres

| Genre | Vibe |
|-------|------|
| Fairy Tale 🏰 | Whimsical, magical |
| Space Adventure 🚀 | Wonder-filled sci-fi |
| Mystery 🔍 | Suspenseful, clever |
| Funny Tale 😂 | Silly, laugh-out-loud |
| Bedtime Story 🌙 | Calm, soothing |
| Animal Adventure 🐾 | Nature-filled warmth |
| Friendship Tale 💖 | Heartwarming |

## 🏗️ Structure

```
storybook/
├── SKILL.md              ← Skill metadata + LLM instructions
├── scripts/
│   └── index.html        ← JS logic layer (headless webview)
└── assets/
    └── storybook.html    ← Interactive book UI
```

## 📄 License

Apache 2.0 — same as the AI Edge Gallery project.