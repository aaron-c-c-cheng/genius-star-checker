# Genius star checker

Solver and virtual dice for the Genius Star puzzle. It tells you whether the light blue "genius star" can be made for a roll, counts every solution and shows you each one.

**Play it here:** https://aaron-c-c-cheng.github.io/genius-star-checker/

## How to use it

1. Tap **Roll for me**, or roll your real dice, tap **Enter my dice** and tap the seven numbers you rolled.
2. Copy the white tiles onto your real board.
3. Try to solve it. The answer box says whether the star is possible and how many solutions there are.
4. Stuck? Tap **Show me** and page through the solutions.
5. Want to race yourself? Tap **Start timer** before you begin and **Done!** when you finish. The **Solved** tab lists every puzzle with its time, your best and your average, and lets you play the same roll again. Times are saved in your own browser.

## Roll modes

| Mode | What you get |
| --- | --- |
| Any roll | Like the real dice. The star is possible on about 58% of rolls |
| Star is possible | Only boards where the star can be made |
| Star, no flipping | Only boards you can solve without turning a piece over |

## How it works

Everything runs in your browser from one file, `index.html`, with no build step and no account needed. For each place the star fits, the solver tries every way to fill the rest of the board, always starting with the triangle that has the fewest options left.

Photo scanning of the dice only works in the version of this page hosted on Claude, so it is hidden here.

## Credits

The numbers on the dice come from [johnrudge/genius_star](https://github.com/johnrudge/genius_star), a Python solver for the same puzzle.

This is an unofficial fan project and is not connected with the makers of The Genius Star. Built with Claude.
