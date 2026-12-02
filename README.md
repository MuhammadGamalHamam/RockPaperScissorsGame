# RockPaperScissorsGame

> Rock Paper Scissors game - play against the house with a live score and a rules modal - a Frontend Mentor challenge built with HTML, CSS and JavaScript.

![HTML](https://img.shields.io/badge/HTML-Static-E34F26)
![CSS](https://img.shields.io/badge/CSS-Plain-1572B6)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

Built as a Frontend Mentor challenge solution: the classic Rock Paper Scissors game against the house, with a scoreboard, a result screen and a rules modal. Pick rock, paper or scissors, the house picks randomly, and the winner is shown with a highlight.

## Features

- Scoreboard with the game logo and a live score (starts at 0)
- Stage 1: pick rock, paper or scissors on a triangle background
- Stage 2: "You Picked" and "The House Picked" - the house pick appears after 1 second, the result after 1.5 seconds
- Result: "You Win" / "You Lose" / "Drawn", with a highlight on the winner's side
- Score: +1 on a win, -1 on a loss (never below 0), unchanged on a draw - kept across rounds
- "Play Again" button to start a new round
- "Rules" button opening a modal with the 3-item rules diagram

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML (`index.html`, 129 lines) |
| Styling | CSS (`css/style.css`, 587 lines) |
| JavaScript | Vanilla JS (`js/main.js`, 172 lines) - a Game class, no framework |
| Fonts | Google Fonts - Barlow Semi Condensed 600;700 (via CSS `@import`) |

## Getting started

No build step - open `index.html` in a browser, or serve the folder with any static server:

```bash
git clone https://github.com/MuhammadGamalHamam/RockPaperScissorsGame.git
cd RockPaperScissorsGame
```

## Project structure

```
index.html      # Scoreboard, game stages, result, rules modal
css/style.css   # All styles (587 lines, Barlow Semi Condensed)
js/main.js      # Game class (172 lines): picks, timing, winner, score
images/         # Logo, rock/paper/scissors icons, triangle, rules diagram
design/         # Frontend Mentor design files (original + bonus)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
