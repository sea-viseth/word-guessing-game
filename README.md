# Word Connect

A word puzzle for the browser. Letters sit in a circle: swipe across them to spell the hidden words, then move on to the next level.

## How to play

- **Swipe** (or click and drag) across the letters to spell a word, then let go to check it.
- Slide back to an earlier letter to undo the letters after it, without starting over.
- Each round hides **three words**, all made from the letters in the circle. Find them all to complete the level.
- **Shuffle** rearranges the letters when you're stuck.
- **Hint** reveals the first letter of the next word, once per word, and costs 5 points.
- **Restart Level** starts the current level again.

## Scoring

- Each word scores 10 points per letter: a 4-letter word is worth 40.
- Your best score is saved in the browser, so it's still there next time.

## Features

- Works with mouse and touch, with a line that follows your finger as you connect letters.
- 36 rounds of 3- to 5-letter words, picked at random each level.
- Confetti when you find a word, and the next level starts automatically.
- Fits on one phone screen, with no scrolling.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No build step and no dependencies.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Adding words

Rounds live in the `wordSets` array in `index.html`. Each round lists its three words and the letters shown in the circle:

```js
{ words: ['vie', 'move', 'movie'], letters: 'movie' },
```

Every word must be spelled using only the letters in `letters`, each letter used at most once.
