# StudyClaw

AI-powered study assistant for [OpenClaw](https://github.com/openclaw/openclaw) that turns any material into interactive learning sessions with flashcards, quizzes, and spaced repetition.

## Install

```bash
clawhub install studyclaw
```

## Features

- **Flashcards** from any input: text, photos, PDFs, URLs, or just a topic name
- **Quizzes** with multiple choice, true/false, short answer, and fill-in-the-blank
- **Spaced repetition** using the SM-2 algorithm — reviews scheduled automatically
- **Practice exams** generated from your decks
- **Deck management** — export, import, and share decks as JSON
- **Multilingual** — works in any language, supports mixed-language decks

## Usage

Just talk to your OpenClaw assistant:

- "Create flashcards from these notes"
- "Quiz me on Biology"
- "What should I review today?"
- "Generate a practice exam for my Spanish deck"

## Requirements

- [OpenClaw](https://github.com/openclaw/openclaw)
- Python 3

## Storage

Decks are stored as JSON in `~/.openclaw/study-buddy/decks/`.

## License

MIT
