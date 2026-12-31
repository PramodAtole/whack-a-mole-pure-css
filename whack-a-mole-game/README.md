# Neon Whack-a-Mole Arcade (100% Pure HTML5 & CSS3)

An interactive, arcade-style **Whack-a-Mole** browser game built strictly with **HTML5 and CSS3—zero JavaScript and zero external dependencies**.

## Features
- **Zero-JS Game Engine:** Powered by hidden `<input type="checkbox">` state trackers, `<label>` triggers, CSS Counters, and the modern `:has()` selector.
- **Progressive Difficulty:** Automatically ramps up across 3 stages over 22.5 seconds (`Stage 1: Medium` → `Stage 2: Fast` → `Stage 3: Hardcore`) with a live HUD stage ticker.
- **Golden Bonus Moles:** 3 special Golden Moles award **+2 points** using weighted CSS counters (`counter-increment: score 2`).
- **Arcade Visual Feedback:** Custom inline-SVG mallet cursor with click-swing animation and comic-book hit bursts (`BONK! +1`, `GOLD! +2`).
- **Instant Replay:** `<form>` + `<button type="reset">` restarts all animations and resets the score cleanly without reloading the page.

## How to Play
1. Open `index.html` in any modern web browser (Chrome, Edge, Safari, or Firefox).
2. Click **START GAME**.
3. Whack **12 or more moles** before the 22.5-second timer runs out to win (catch Golden Moles for +2 bonus points).
4. Click **PLAY AGAIN** to restart instantly.

## Pure-CSS Techniques Used
- **State Tracking:** Off-screen `.sr-only` checkboxes + `:checked` pseudo-class.
- **Live Scoreboard:** `counter-reset` and weighted `counter-increment`.
- **Win/Lose Detection:** Chained `:has()` sibling selectors.
- **Animations & Timing:** Scrambled `@keyframes` schedules and `steps(1)` HUD stage transitions.

## Project Structure
- `index.html` — Semantic HTML5 markup, hidden state inputs, 3×3 game board, and HUD overlays.
- `style.css` — Responsive grid layout, custom SVG cursor, `@keyframes` spawn schedule, CSS counters, and win/lose logic.
- `README.md` — Project documentation.