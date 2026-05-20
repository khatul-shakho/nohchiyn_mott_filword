# Нохчийн Филворд / Chechen Fillword

An interactive, browser-based word-search puzzle game designed to help **4th-grade students** learn the names of birds, animals, and insects in the **Chechen language** (Нохчийн мотт). The game makes vocabulary practice fun and engaging through colorful puzzles, themed backgrounds, and instant feedback.

---

## Purpose

This project was developed as an educational tool for primary school students studying the Chechen language. It targets two groups equally:

- **Native Chechen speakers** reinforcing their vocabulary
- **Beginners** discovering Chechen words for the first time

Through play, students develop:
- Vocabulary in three thematic categories (birds, animals, insects)
- Attention and concentration
- Logical thinking and pattern recognition

---

## Features

- **3 themed levels**, each with 15 words to find:
  - **Олхазарш / Birds** — sky-blue theme (stork, eagle, dove, etc.)
  - **Акхарой / Animals** — forest-green theme (wolf, fox, bear, etc.)
  - **Сагалматаш / Insects** — meadow theme (butterfly, bee, ant, etc.)
- **Sequential level unlock** — complete a level to unlock the next
- **Bilingual word list** — every word shown with its Russian translation
- **Drag-to-select** — words can be found left-to-right, right-to-left, top-to-bottom, or bottom-to-top
- **Color-coded highlights** — each found word gets a unique pastel color; intersecting words never share a color
- **Progress bar** — tracks how many words have been found in the current level
- **Completion modals** — celebratory popups on level finish and full-game completion
- **Puzzle regeneration** — a "New puzzle" button reshuffles the grid while keeping the same words
- **Responsive design** — works on desktop and mobile (touch events supported)
- **Beautiful animated backgrounds** — gradient themes change per level

---

## Project Structure

The entire project is a **single self-contained HTML file** — no build tools, no dependencies, no server required.

```
filword_nohchiin_mott.html   ← open this in any browser to play
```

Internally, the file is organized in three sections:

| Section | Role |
|---|---|
| `<head>` / `<style>` | CSS custom properties, theming, animations, responsive layout |
| `<body>` | Semantic HTML — header, level pills, grid, word legend, modal |
| `<script>` | All game logic in vanilla JavaScript |

---

## How to Play

1. Open `filword_nohchiin_mott.html` in any modern browser.
2. Read the word list on the right (Chechen word + Russian translation).
3. Find each word hidden in the letter grid by clicking/dragging across its cells.
4. Words run **horizontally** or **vertically** (forward or backward).
5. Found words light up in color and are checked off the list.
6. Complete all 15 words to unlock the next level.

---

## Technical Details

### Technologies

| Technology | Role |
|---|---|
| **HTML5** | Page structure and semantic markup |
| **CSS3** | Theming, glassmorphism cards, animations, responsive grid |
| **Vanilla JavaScript (ES6+)** | All game logic — puzzle generation, interaction, state management |
| **Google Fonts (Noto Sans)** | Unicode-friendly font supporting Chechen characters |
| **ChatGPT Codex** | Bug detection and code correction during development |

### Puzzle Generation Algorithm

The grid is built using a **backtracking placement algorithm**:

1. Words are sorted longest-first to minimize dead-ends.
2. For each word, all valid placements are scored by how many letters overlap with already-placed words (maximizing density).
3. If no placement fits, the algorithm backtracks and retries.
4. Empty cells are filled with random letters drawn from the same alphabet used by the words, keeping the puzzle language-consistent.
5. A time budget (≈520 ms per attempt, up to 28 attempts per grid size) prevents the UI from freezing.

### Color Assignment

Found-word highlights use a greedy graph-coloring approach: each word is assigned the first pastel color not already used by any intersecting word, ensuring adjacent overlapping words are always visually distinct.

---

## Word Lists

<details>
<summary>Birds — Олхазарш (15 words)</summary>

| Chechen | Russian |
|---|---|
| Лайлат | аист |
| Хьоза | воробей |
| Къиг | ворона |
| Хьаргӏа | галка |
| Човка | грач |
| Кхокха | голубь |
| Гӏаз | гусь |
| Котам | курица |
| Гӏургӏаз | лебедь |
| Аьрзу | орёл |
| Боргӏал | петух |
| Цӏирцӏирхьоза | синица |
| Цӏаьлгӏарз | снегирь |
| Бухӏа | сова |
| Бад | утка |

</details>

<details>
<summary>Animals — Акхарой (15 words)</summary>

| Chechen | Russian |
|---|---|
| Цициг | кот |
| Жӏаьла | собака |
| Говр | лошадь |
| Газа | коза |
| Уьстагӏ | овца |
| Етт | корова |
| Пхьагал | кролик |
| Лергъяхар | заяц |
| Цхьогал | лиса |
| Борз | волк |
| Ча | медведь |
| Зу | ёж |
| Цӏоькъалом | тигр |
| Лом | лев |
| Цӏокъберг | ирбис |

</details>

<details>
<summary>Insects — Сагалматаш (15 words)</summary>

| Chechen | Russian |
|---|---|
| Нӏаьна | червь |
| Гезг | паук |
| Дадолаг | божья коровка |
| Чхьаьвриг | жук |
| Полла | бабочка |
| Накхармоза | пчела |
| Зӏуга | оса |
| Бомоза | шершень |
| Бумбари | шмель |
| Моза | муха |
| Чуьрк | комар |
| Неца | моль |
| Зингат | муравей |
| Цаьпцалг | кузнечик |
| Меза | вошь |

</details>

---

## Contributing

Contributions are welcome! Some ideas for extending the project:

- Add more thematic levels (colors, numbers, body parts, etc.)
- Add a timer and scoring system
- Add audio pronunciation of each word
- Add an English translation column alongside Russian
- Localize the UI text into Chechen

---

## License

This project is intended for educational use. Feel free to adapt it for other minority or regional languages.
