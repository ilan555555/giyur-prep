# Giyur Prep — Orthodox Judaism Conversion Trainer

A self-contained web app to study for an Orthodox conversion (giyur) exam. Questions are
grounded in your **"Introduction to Judaism"** course document (14 units), from faith
principles through Kashrut, Shabbat, the festivals, prayer, the life cycle, ethics and more.

## How to open it

Just double-click **`index.html`** — it runs in any modern browser, no installation or
internet needed. (Keep `index.html` and `questions.js` in the same folder.)

## What it does

- **Train a Unit** — pick one topic, a difficulty (Easy / Medium / Hard / Mixed) and how
  many questions you want. You get **instant feedback** with an explanation after each
  answer (or choose "at the end").
- **Full Exam** — set how many questions you want **from each unit**, choose the difficulty,
  and you're **graded at the end** with a per-unit breakdown and a full review of every
  question (your answer vs. the correct one, plus the explanation).
- Multiple-choice (4 options). Answer order **and** the position of the correct option are
  **reshuffled every round**, and questions are drawn at random — so each session is
  different.
- Keyboard shortcuts in a quiz: **1–4** to choose, **Enter** for next.

## The 14 units

1. Introduction to Judaism (faith, 13 Principles, Torah, mitzvot)
2. Basic Terms & Concepts (Tanach, Talmud, Halacha, Kohen/Levi/Israel)
3. Kashrut
4. Mezuzah, Tzitzit & Tefillin
5. Shabbat
6. The Jewish Calendar
7. The Jewish Festivals
8. Tzniut (Modesty)
9. Blessings & Prayer
10. The Jewish Life Cycle
11. Moral & Ethical Dimension
12. Family Purity
13. Jewish History
14. Hebrew Reading

## About "infinite" questions

This first version ships with a **curated bank of 233 questions (with harder applied/scenario questions on the Hard tier, e.g. which bracha over a pineapple, Borer with laundry, and Eruv Tavshilin)** written from your course
material, spread across the 14 units and three difficulty levels. Randomised ordering and
shuffled answers make it feel fresh each time, but it is a fixed (large) bank rather than a
literally infinite generator.

To make it truly endless we can, in a later version, plug in an AI question-generator
(it would need an API key and internet) that produces new questions from the document on the
fly. For now the curated bank keeps everything offline, fast and 100% accurate to your notes.

## Adding / editing questions

All questions live in **`questions.js`**. Each one looks like:

```js
{ u:5, d:"med", q:"Question text?", o:["correct","wrong","wrong","wrong"], a:0, e:"Explanation." }
```

- `u` = unit id (1–14)
- `d` = difficulty: `"easy"`, `"med"` or `"hard"`
- `o` = answer options; **the correct one is at index `a`** (here index 0)
- `e` = explanation shown after answering

Tell me which units you'd like deepened (e.g. more Hard questions on Kashrut, Festivals or
Prayer) and I'll expand the bank.
