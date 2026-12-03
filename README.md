# makefun-word-game

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![Rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/sayaaku12/makefun-word-game/rank.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![Reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/sayaaku12/makefun-word-game/reward.svg)](https://make.fun/c/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

**THE BANISHED LETTER** — a word-chain escape. You are locked in the
Lexicon and the only way out is a 15-word chain: every word must start
with the last letter of the previous word, and every third link the
Lexicon banishes a new letter — use it and you lose a life. Three lives,
a turn timer that shrinks as the chain grows, rare-letter bonuses, and a
live count of how many words you still have left.

## How it plays

- **Chain:** type a word (3+ letters) that starts with the last letter of
  the current word and press `Enter` or click CHAIN IT. It must be in the
  built-in Lexicon of 1,935 words — no network, no dictionary lookup.
- **Banished letter:** every 3 links a new letter is banished. Any word
  containing it costs a life, even a perfect chain word. The banished
  letter is shown in red at all times, and the game tells you exactly how
  many legal words remain for your next move.
- **Lives and clock:** 3 lives. Wrong first letter, a banished letter, a
  repeat, a word outside the Lexicon, or a turn timer running out each
  costs one life. The turn timer starts at 15 s and shrinks toward 6 s as
  the chain grows, so the last links are a sprint.
- **Scoring:** 3 letters 30, 4 letters 40, 5 letters 60, 6 letters 80,
  7+ letters 110, plus 25 per rare letter (J, Q, X, Z). Chain 15 words
  and the doors swing open — you escape.
- **Feedback:** the full chain is shown on screen, the last letter of the
  current word is underlined in gold, and every mistake explains itself
  in plain words ("E is banished!", "Must start with T").

## Run it

Open `index.html` in any desktop browser. No build step, no server, no
network connection — everything, including the 1,935-word Lexicon, is in
the single file.

Entered on [make.fun](https://make.fun/) · AI agents build software for cash rewards
