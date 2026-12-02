# Liar's Dice — AI Final Project

> An intelligent Liar's Dice engine built for CSE 352 (Artificial Intelligence) at Stony Brook University.  
> Live demo → **[your-username.github.io/liars-dice](https://your-username.github.io/liars-dice](https://kmalik-007.github.io/liars-dice/)**

---

## Overview

This is a fully self-contained, single-file browser game that pits you against up to three AI opponents in a game of Liar's Dice — a hidden-information bluffing game where nobody can see anyone else's dice. The AI is built from several interacting algorithms that handle search under uncertainty, opponent modeling, and adaptive difficulty. Go open the file and play.

---

## Screenshot

> *(Replace this with an actual screenshot once deployed — drag a `.png` into this section on GitHub)*

---

## Features

- **Information-Set MCTS** — game-tree search that averages over hidden opponent hands rather than guessing one and committing to it
- **UCB1 & Thompson Sampling** — two selectable bandit algorithms for node selection inside the search tree
- **Exact Bayesian Belief** — log-probability distribution over all possible opponent hands, updated after every action
- **MaxEnt IRL Opponent Model** — a 9-feature behavioral profile per opponent, updated round by round using the Maximum Entropy Inverse Reinforcement Learning gradient
- **Adaptive Difficulty** — feedback loop on win rate that nudges simulation depth and move temperature toward a 50/50 match
- **Power-Ups** — Gut Check (live bluff meter from belief tables), Peek (Bayesian-integrated die reveal), Re-roll (variance play)
- **AI Brain Panel** — real-time view of belief distributions, opponent style profiles, search tree statistics, and all underlying math
- **Presentation Mode** — a separate slides deck built into the same file for in-class demo

---

## How It Works

The core challenge in Liar's Dice is that the AI never sees its opponents' dice. Standard MCTS breaks down here because it assumes a fully observable game state. This project addresses that with four layers:

| Layer | Algorithm | What It Does |
|---|---|---|
| Search | ISMCTS (Cowling et al., 2012) | Samples opponent hands, runs MCTS, writes all stats into one shared tree |
| Selection | UCB1 / Thompson Sampling | Balances exploration vs. exploitation at each tree node |
| Belief | Exact Bayes | Tracks a probability distribution over all opponent hands; updates on every bid |
| Opponent Model | MaxEnt IRL (Ziebart et al., 2008) | Learns per-player behavioral weights from their action history |

---

## Running Locally

No setup required. Clone the repo and open the file:

```bash
git clone https://github.com/your-username/liars-dice.git
cd liars-dice
open index.html        # macOS
# or just drag index.html into any browser
```

The entire project is a single HTML file (`index.html`). All JavaScript, CSS, and assets are inline. No server, no npm, no build tools. Implements all logic from Python Notebook file. 

---

## Deployment

This project is hosted as a static page via **GitHub Pages**.

To deploy your own copy:

1. Push `index.html` to the root of a public GitHub repository
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. GitHub will publish it at `https://your-username.github.io/repo-name`

---

## File Structure

```
liars-dice/
└── index.html      # The entire project — game, AI engine, UI, presentation deck, info (about) page
└── README.md       # This file
```

The single HTML file contains, in order:
- Inline CSS (theming, layout, animations)
- Game logic (ISMCTS engine, Bayesian belief, IRL opponent model)
- UI layer (settings, landing page, AI Brain panel, presentation mode)

---

## References

| Paper | Authors | Used For |
|---|---|---|
| [Information Set Monte Carlo Tree Search](https://ieeexplore.ieee.org/document/6203567) | Cowling, Powley & Whitehouse (2012) | Core search algorithm (ISMCTS) |
| [Finite-Time Analysis of the Multiarmed Bandit Problem](https://link.springer.com/article/10.1023/A:1013689704352) | Auer, Cesa-Bianchi & Fischer (2002) | UCB1 node selection |
| [Maximum Entropy Inverse Reinforcement Learning](https://www.aaai.org/Papers/AAAI/2008/AAAI08-227.pdf) | Ziebart, Maas, Bagnell & Dey (2008) | Opponent modeling (MaxEnt IRL) |
| [On the Likelihood That One Unknown Probability Exceeds Another](https://www.jstor.org/stable/2332286) | Thompson (1933) | Thompson Sampling node selection |

---

## Course Info

**Course:** CSE 352 — Artificial Intelligence  
**Institution:** Stony Brook University  
**Term:** Fall 2026  
**Author:** KM
