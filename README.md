# Ladder to Legend

A quiz-show trivia game about **League of Legends**, **Valorant**, **The Witcher 3**, the **Crysis** series and **Rainbow Six Siege**.

Answer 15 questions of rising difficulty to climb a prize ladder from $100 to $1,000,000.

## How to play

Open `index.html` in any modern browser. No build step or server is needed.

- **Pick a category:** all five games mixed together, or a single game.
- **Lock in:** click an answer, then click it again or press **Lock in**. Keys **A–D** (or **1–4**) pick an answer and **Enter** locks it in.
- **Checkpoints:** clearing Q5 ($1,000) and Q10 ($32,000) keeps that money safe even if you miss a later question.
- **Walk away:** before you lock in, you can leave with what you have banked.
- **Shot clock (optional):** 30 seconds for Q1–5, 45 seconds for Q6–10, no limit on Q11–15.

### Lifelines (one use each)

| Lifeline | What it does |
| --- | --- |
| 50:50 | Removes two wrong answers. |
| Ask the Chat | Polls the stream audience. The chat is reliable on easy questions and shakier on hard ones. |
| Call a Teammate | Ring Nova (League/Valorant), Moss (Witcher) or Kilo (Crysis/Siege). They are most reliable on their own games. |

## Question bank

122 questions across three tiers (Warm-up, Ranked, Finals), with at least 7 per game per tier. Each question shows a short fact after it's answered. Questions you've seen recently are deprioritized in later runs.

To add questions, append rows to the `RAW` array in `index.html`:

```js
['val', 2, 'Question text?', 'Correct answer', 'Wrong 1', 'Wrong 2', 'Wrong 3', 'Fact shown after answering.'],
```

The game ids are `lol`, `val`, `witcher`, `crysis` and `siege`. The tier is `1`, `2` or `3`. Answers are shuffled at runtime.

Your best score per category and your settings are saved in the browser's local storage.

---

Fan-made trivia. Not affiliated with Riot Games, CD Projekt Red, Crytek, Electronic Arts or Ubisoft.
