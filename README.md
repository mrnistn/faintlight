# Faintlight

A trivia game about rare answers. Each prompt asks for something in a category, and the less common your answer, the more it scores. Score high enough and the sun rises.

Single static page (`index.html`), no build step.

## Modes
- **Classic**: 7 prompts, 25 seconds each
- **Daily**: the same 7 prompts for everyone, one try a day
- **Blitz**: 75 seconds on one clock
- **Survival**: 3 lives; common answers stop counting as you go
- **Letter lock**: answers must start with a given letter
- **Party**: 2-6 players pass one device; same prompt, no repeats

Also: spelling suggestions and did-you-mean confirmation, a 14-day Daily archive with streaks, share sheet, 12 challenges, a generated jazz soundtrack (Web Audio), progress saved in localStorage.

Rarity tiers come from hand-ordered answer lists, not player data.

## Run locally
Open `index.html` in a browser, or `npx serve .`

## Topics

520 categories in all. Pick a topic before you start: Everything, Movies & heroes (Marvel, Pixar, Disney, Star Wars), LEGO, or Everything else. Geography categories were removed.

Autocomplete suggests answers from two letters, ignores spaces and typos, matches any word in a name, and offers a "did you mean" when an answer is close.
