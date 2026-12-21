# Rock Paper Scissors Cup

An animated Rock Paper Scissors knockout tournament for team events, in one HTML file.

**Play it online:** https://unpreditable.github.io/rock-paper-scissors-cup/

## Run it

1. Open the link above, or open `rock-paper-scissors-cup.html` in a browser (it works offline).
2. Load a players file, for example `sample-players-20.txt`.
3. Click **Draw the names** and play the cup through to the champion and the stats.

## Players file

One person per line: a name, a colon, and 10 turns (`R` rock, `P` paper, `S` scissors).

```
Dana: RSPSPRRSSS
Marcus: SSSSPPPPSS
Leo
```

A name without turns gets a random hand. Everything after `#` on a line is a note and is ignored. 4 to 32 players.

## Rules

- Every match starts at turn 1. First to 3 wins.
- After 10 turns, the higher score wins. A tie replays the turns as sudden death; identical hands go to a coin flip.
- Semi-finals, the 3rd place match and the final are played on the big stage.
