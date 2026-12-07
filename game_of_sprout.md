
## Overview

Sprouts is a two-player pencil-and-paper game. John Conway and Michael Paterson invented it in 1967.  It is an impartial game, and under normal play the player who makes the last move wins. [mathworld.wolfram](https://mathworld.wolfram.com/Sprouts.html)

## Rules

- You start with n spots on a sheet of paper. [arxiv](https://arxiv.org/html/2511.10339)
- A move draws a curve joining two spots, or one spot to itself. You then place a new spot somewhere on that curve, but not on its endpoints. [en.wikipedia](https://en.wikipedia.org/wiki/Sprouts_(game))
- The curve can't cross or touch itself or any other curve, and it can't pass through a spot. [mathworld.wolfram](https://mathworld.wolfram.com/Sprouts.html)
- No spot may have more than three line ends. A loop at one spot counts as two, and a new spot starts with two already used. [en.wikipedia](https://en.wikipedia.org/wiki/Sprouts_(game))
- Under normal play, the player who makes the last move wins. [en.wikipedia](https://en.wikipedia.org/wiki/Sprouts_(game))
- In the misère variant, the last player to move loses. [mathworld.wolfram](https://mathworld.wolfram.com/Sprouts.html)

## Structural properties

- **Graph model:** The drawing is a planar graph with maximum vertex degree 3. [mathworld.wolfram](https://mathworld.wolfram.com/Sprouts.html)
- **Lives (liberties):** Each spot has 3 lives. A move uses two lives and creates a spot with one life, so the total falls by one each move.  With m moves played, the number of lives is L = 3n − m. [mathworld.wolfram](https://mathworld.wolfram.com/Sprouts.html)
- **Two kinds of move:** A move either merges two clusters or creates a new region. [nrich.maths](https://nrich.maths.org/articles/sprouts-explained)
- **Regions:** The number of regions is at most 2n + 1. [nrich.maths](https://nrich.maths.org/articles/sprouts-explained)

## Game length

- **Maximum:** A game starting with n spots lasts at most 3n − 1 moves. [en.wikipedia](https://en.wikipedia.org/wiki/Sprouts_(game))
- **Minimum:** It lasts at least 2n moves. [en.wikipedia](https://en.wikipedia.org/wiki/Sprouts_(game))
- **Minimal endings:** If a game lasts exactly 2n moves, the final position is made of the "insect" configurations. [homepages.math.uic](http://homepages.math.uic.edu/~kauffman/Conway.pdf)
- **Isolated spots:** In a final position, the number of isolated spots is at most n. [dsi.unive](https://www.dsi.unive.it/~focardi/Journals_publ/sprouts.pdf)
- **Termination:** The game always ends, even though the spot count grows. [en.wikipedia](https://en.wikipedia.org/wiki/Sprouts_(game))

## Game-theoretic properties

- **No draws:** Play is finite, so one player has a winning strategy. [arxiv](https://arxiv.org/html/2511.10339)
- **Sprouts conjecture:** The first player wins the n-spot game exactly when n is 3, 4 or 5 mod 6.  It was proposed by Applegate, Jacobson and Sleator in 1991. [arxiv](https://arxiv.org/html/0908.4407v1)
- **Small cases:** With 2 spots the second player wins. With 3, 4 or 5 spots the first player does. [math.uchicago](http://www.math.uchicago.edu/~may/MISC/Games.pdf)
- **Computation:** The first computer analysis, in 1991, solved up to 11 spots.  Later work with nimbers (Sprague–Grundy numbers) settled every case up to 32 spots. It also settled some larger ones, with 47 spots the largest computed. [cs.cmu](https://www.cs.cmu.edu/~sleator/papers/Sprouts.htm)
- **Status:** Every computed result agrees with the conjecture. The 33-spot outcome is still unknown, and the conjecture remains open. [arxiv](https://arxiv.org/html/1008.2320v1)
- **Nimbers:** They let programs analyze independent subgames separately. [cambridge](https://www.cambridge.org/core/books/abs/games-of-no-chance-4/computer-analysis-of-sprouts-with-nimbers/024B3CAFD0D4DBA1E159119C950AB6F0)
- **Misère version:** It has been analyzed with reduced canonical forms up to 17 spots. [arxiv](https://arxiv.org/html/0908.4407v1)
- **Difficulty:** The complexity grows extremely fast with n. [cs.cmu](https://www.cs.cmu.edu/~sleator/papers/Sprouts.htm)
