# Random Chess

Playing and building a model and engine for a chess variant where each player receives a random number of moves per turn.

This repository contains the rules, reference implementation, engine design notes, and research directions for Random Chess — a chess variant that introduces stochasticity in the number of moves available to a player on their turn. The project is focused on building a purpose-built engine and research tooling (game-theory analysis, training pipelines, benchmarking) for this variant.

---

## Table of contents

- Overview
- Rules (core variant)
- Variant Options (including the reveal option)
- Configuration (example)
- Quick start (play & experiment)
- Engine design (high level)
- Search & algorithm adaptations
- Game theory considerations
- Training & evaluation
- Project structure (recommended)
- Contributing
- Research opportunities
- License & contact

---

## Overview

Random Chess is like classical chess except that on each player's turn they are granted a random number of moves (usually sampled from a configurable discrete distribution). A single "turn" may therefore contain multiple plies. The randomness and (optionally) partial information create novel strategic and computational challenges.

This project aims to:
- Provide a playable reference implementation
- Build a specialized engine tailored to this variant
- Explore game-theoretic implications (equilibria, asymmetric information)
- Provide training pipelines for learning agents and tools for benchmarking

---

## Rules (core variant)

- Game starts from the standard chess initial position.
- On each turn, the active player receives an integer number of moves N ≥ 1 sampled from a preconfigured distribution (e.g., uniform between 1 and K, or Poisson, etc.).
- The player may make up to N legal moves in sequence. A "move" follows normal chess move rules (single piece move, captures, promotions, checks, etc.). A player can end the turn earlier if desired.
- If a player delivers checkmate at any intermediate move in their turn the game ends immediately (they win).
- If a player runs out of legal moves (stalemate) or cannot avoid capture on the next forced move according to variant rules, the normal chess draw/loss rules apply (configurable).
- Special rules (castling, en passant) remain as in standard chess, but their handling across multiple moves per turn must be implemented carefully (see engine notes).

---

## Variant Options (including reveal)

Random Chess supports configurable options. One important gameplay option requested and supported by this project:

- reveal_opponent_next_moves:
  - none (default): neither player is told how many moves the opponent will have next turn.
  - both: both players are told the opponent's next-turn move count.
  - white: only White is told how many moves Black will get on Black's next turn.
  - black: only Black is told how many moves White will get on White's next turn.
  - random: reveal is randomly decided each turn according to a probability parameter.

This option introduces asymmetric information and is useful to study the effect of information availability on strategy and engine design.

Design note: When reveal is enabled for a player, that player knows the upcoming sampled N for the opponent before making their own decisions on the current turn.

---

## Configuration (example)

Example config in YAML (configurable keys for UI/CLI/API):

```yaml
# example_config.yaml
move_distribution:
  type: "uniform"     # "uniform", "poisson", "custom"
  min: 1
  max: 3

reveal_opponent_next_moves: "white"  # none | both | white | black | random

reveal_random_probability: 0.5  # used if reveal_opponent_next_moves == "random"

win_on_checkmate_immediate: true  # immediate termination if checkmate happens mid-turn
allow_early_end_of_turn: true     # players may end their turn before using all moves

engine:
  search_depth: 3
  time_per_move_seconds: 2
  use_expectimax: true
```

CLI example (reference):
```
# play with White being told Black's next move count
python play.py --config example_config.yaml --reveal white
```

(Adapt CLI / API names to your implementation.)

---

## Quick start

1. Clone the repository:
   git clone https://github.com/swept-forward/random_chess.git
2. Install dependencies (example):
   pip install -r requirements.txt
3. Run a local game (example):
   python play.py --config configs/example_config.yaml
4. Run engine-vs-engine or self-play scripts (see /tools or /scripts)

Note: actual filenames and scripts depend on implementation; the README documents the expected interface for the repository.

---

## Engine design (high level)

Building an engine for Random Chess requires purpose-built design choices:

- Move generator:
  - Support generation of multiple moves in a single turn (sequences).
  - Efficiently enumerate legal multi-move sequences up to the maximum possible N, respecting game state changes (e.g., captures remove pieces).
  - Prune obviously dominated sequences early.

- Position representation:
  - Board state must capture full chess state (castling rights, en passant, etc.) and turn-local ephemeral state (how many moves remain in current turn).
  - Optionally maintain a "turn counter" and a "remaining-moves-in-turn" field.

- Evaluation:
  - Static evaluation functions adapted to multi-move dynamics (the evaluation of a position with the ability to make multiple moves is different).
  - Consider "potential" measures: material plus mobility across possible multi-move sequences, king safety under chained attacks, and tempo.

- Search architecture:
  - Expectimax or chance-aware search: model the randomness in N as chance nodes in the game tree.
  - For asymmetric reveal options, treat information sets and belief states accordingly.
  - Consider hybrid approaches: depth-limited expectimax with rollout evaluation, MCTS with chance nodes, or CFR-based methods for imperfect-information play.

- Time & performance:
  - Multi-move sequences explode branching factor; heavy pruning and heuristics (quiescence adapted to multiple moves, move ordering, principal variation heuristics) are essential.
  - Parallelization and transposition tables remain important but must encode remaining-moves-in-turn in keys.

---

## Search & algorithm adaptations

Because Random Chess mixes stochasticity and potentially asymmetric information, classical minimax + alpha-beta needs changes:

- Stochastic move count:
  - Model sampling of move counts as chance nodes. Use Expectimax instead of pure Minimax to compute expected values.
  - If distribution of N is known but not revealed, average over possible Ns when computing expected outcomes.

- Revealed opponent next moves (information asymmetry):
  - When one player knows the opponent's next N, the game becomes an imperfect-information game for the other player.
  - Algorithms:
    - If full information for both players: standard expectimax with chance nodes.
    - If asymmetric information: consider information-set search methods, belief-state search, or use algorithms for imperfect information (e.g., Monte Carlo Counterfactual Regret Minimization (MCCFR), CFR variants).
    - Alternatively, model the game as a Partially Observable Markov Decision Process (POMDP) for the uninformed player and compute approximate policies via RL.

- Alpha-beta pruning:
  - Alpha-beta is less effective with chance nodes. Use variants that support chance nodes (e.g., alpha-beta for expectimax) or use MCTS which handles stochasticity more naturally.

- Evaluation under multi-move:
  - Use lookahead that accounts for multi-move tactical sequences — extend quiescence search to consider sequences of captures and checks across a turn.

---

## Game theory considerations

Random Chess provides a rich environment for studying game-theoretic concepts:

- From perfect information to imperfect information:
  - If reveal is none or both, the game retains perfect information (chance nodes for N are visible or averaged).
  - If reveal is asymmetric (one player sees the other's N) the game becomes asymmetric information — strategic choices must consider the opponent's knowledge.

- Nash equilibria and mixed strategies:
  - Randomization over move counts (exogenous) interacts with mixed strategies players might adopt.
  - Compute equilibrium properties under different reveal rules; equilibria may differ markedly from classical chess.

- Expected value and risk:
  - Players should weigh expected gains from multi-move sequences against risk of giving tempo or creating vulnerabilities.
  - Risk-averse vs risk-seeking policies can be studied (e.g., maximizing worst-case vs maximizing expectation).

- Information sets and belief modeling:
  - For the uninformed player, reasoning requires beliefs over the opponent’s knowledge and upcoming move counts. Use Bayesian updates when partial reveals happen.

- Research axes:
  - How does partial reveal affect advantage?
  - Is there an optimal reveal policy for fairness?
  - How does move distribution shape opening theory?

---

## Training & evaluation

Suggested approaches:

- Self-play:
  - Train agents via self-play where the engine learns policies under the chosen reveal option and distribution.
  - Use RL (PPO, SAC) or policy-gradient/MCTS hybrids.

- Supervised imitation:
  - Use generated datasets of strong engine play to bootstrap learning.

- Evaluation metrics:
  - Win/draw/loss rate under different reveal settings.
  - Exploitability (how much a best-response gains against a policy).
  - Robustness to distribution shifts in move counts.

- Benchmarks:
  - Engine vs engine matches across parameter sweeps (distribution, reveal).
  - Elo-style ladder to compare versions.

---

## Project structure (recommended)

A suggested repository layout (adapt to actual files):
- /docs/              — design notes and research writeups
- /src/               — engine, rules, move generator, CLI
  - play.py
  - engine.py
  - evaluator.py
  - search/
- /configs/           — example configs (distributions, reveal options)
- /scripts/           — training, self-play, evaluation scripts
- /benchmarks/        — match results, Elo data
- /notebooks/         — experiments and analysis
- /tests/             — unit and integration tests

---

## API & CLI (reference)

Provide consistent interfaces so engine, UI, and training pipelines can interoperate.

Example function signatures (conceptual):

- sample_move_count() -> int
- make_move_sequence(board, moves: list) -> board
- legal_move_sequences(board, max_moves) -> generator(list_of_moves)
- evaluate(board) -> float
- search(board, to_move, reveal_state, time_limit) -> best_sequence

CLI examples:
- Start human vs engine, reveal White knows Black next N:
  python play.py --config configs/example.yaml --human white --reveal white

- Run self-play for training:
  python selfplay.py --games 1000 --config configs/rl.yaml

---

## Contributing

We welcome contributions of all kinds: code, engine improvements, benchmarks, game-theory analysis, and papers.

Please:
- Open issues for bugs or feature requests.
- Create pull requests for code changes; include tests where possible.
- Use the issue tracker to propose major design changes (new rules, distributions, reveal mechanics).

Suggested first issues:
- Implement the reveal_opponent_next_moves config option end-to-end.
- Add unit tests for multi-move sequence generation.
- Implement expectimax baseline supporting chance nodes.

---

## Research & academic potential

This project is a platform for empirical and theoretical research:
- Study equilibria and strategy under stochastic moves.
- Compare perfect vs imperfect-information variants (effect of reveal).
- Explore new search and learning algorithms adapted to multi-move stochastic games.

If you plan to publish papers using this codebase, please reference the repo and open an issue to link your paper.

---

## Example: how "reveal opponent next moves" affects engine design

- If White is told that Black will have 3 moves next turn, White can:
  - Prefer safer lines that survive a 3-move assault.
  - Use prophylactic moves to limit Black's options.
- Engine implementation:
  - If reveal is enabled for the current player, incorporate the known upcoming N into the search tree for the opponent's next turn (i.e., the opponent's chance node is replaced by a deterministic N).
  - If the reveal is disabled for the current player, treat the opponent's next-turn N as a distribution to marginalize over.

This asymmetry changes search depth and node types and may encourage moving from deterministic search to belief-based or regret-minimizing algorithms.

---

## License

Specify a license (e.g., MIT). Add a LICENSE file to the repo.

---

## Contact

Repo: https://github.com/swept-forward/random_chess  
Author / Maintainer: swept-forward

---

Thank you for building Random Chess! If you'd like, I can:
- produce a template README file matching this content in the repo,
- generate example config and CLI scripts that implement the "reveal" option,
- draft issues for implementing engine components (move generator, expectimax baseline, evaluation).

Which of those would you like me to do next?
