# Hidden ships: watch a small model learn a game with multi-turn RL

**Status: plan only. Nothing implemented or run.**

**Goal.** Show, with numbers and replays, a small open model learning a game it cannot play at the start, using
multi-turn GRPO with a verifiable reward. Then build a small app where people watch replays and play against it.

**Why this game.** Battleship-style play is information gathering: pick the probe that tells you most, read the answer,
repeat. That is the same shape as triage-gym (pick the next question), but on a board where the best move is
computable exactly, so we can score the model against an optimal player. It also exercises the part of our stack that
has never worked yet: multi-turn RL with tool calls (triage-gym's single-turn GSM8K GRPO did work, 70.9% to 80.0%,
triage-gym `docs/experiment-log.md` entry 26).

**Prior result we follow.** Google's "Multi-turn agentic RL with Tunix and Gemma 4" post (19 Nov 2026, code
`windmaple/planestrike-gemma4-rl`) trained Gemma 4 E2B-it on a 6x6 board with one hidden 8-cell plane and a 23-strike
budget. Reported held-out win rate: 9.4% to 95% after 100 steps (their numbers, read from the blog post only). We
reimplement the rules from the post on GPU with PyTorch/TRL; we do not copy their code (repo licence unchecked).

## The game

- 6x6 board, cells `A1`..`F6`. Hidden pieces are placed from a seed, so every board is reproducible and a GRPO group
  plays the same board.
- Each turn the model calls one tool, `strike(cell)`. The environment answers `hit`, `miss`, `sunk`, `repeat` or
  `invalid`, and shows the current board as text (`.` unknown, `o` miss, `X` hit).
- Two presets, same code: `plane` (one 8-cell plane, 4 orientations, 23 strikes, to compare with the post) and
  `fleet` (ships of length 3, 2, 2, the classic genre, for the app).
- Episode reward (trajectory level, as in the post): +1 for clearing the board within budget, a bonus for unused
  strikes, small penalties for repeats and invalid calls. Pure, deterministic, unit tested.

## Reference players (no model)

| Player | What it does | Role |
|---|---|---|
| Random | uniform over untried cells | floor |
| Hunt and target | random until a hit, then probe neighbours | the "obvious human" strategy |
| Exact Bayesian | enumerate every placement consistent with the board, strike the most likely cell | ceiling |

The board is small enough to enumerate all placements, so the Bayesian player is exact. Its posterior also drives the
app's "where the ships probably are" heatmap.

## Steps (one PR each, review after each)

1. **Environment and players, no GPU.** `src/lab/games/hidden_ships.py` (env, reward, text rendering, tool schema)
   and the three reference players, with offline tests. Script that plays N seeded boards per player and writes
   win rate, mean strikes, repeat rate to `results/`. A terminal mode to play it yourself. Cost: free.
2. **Base model baseline.** Qwen3-1.7B and Qwen3.5-2B (the models our triage-gym Modal images already serve), thinking
   short or off, on 200 held-out seeds, with vLLM. Same metrics, plus full transcripts saved. Cost: about $1 on a Modal
   L4, or free on the local 5080.
3. **GRPO, trajectory-level reward.** TRL `GRPOTrainer` with `environment_factory` (the adapter pattern from
   triage-gym `envs/trl_env.py`), LoRA, vLLM colocated, Hub checkpoints. Start from the post's settings: 8 boards x
   8 games per step, lr 2e-6 for full fine-tune (LoRA will want more, around 1e-5 to 2e-5), 100 to 300 steps.
   Copy only the launcher pieces we need from triage-gym's `gpu/modal.py`. Cost estimate: 4 to 6 h on one L40S,
   about $8 to $15 (scaled from triage-gym GSM8K step times, not measured).
   Guard rails learned from triage-gym's failed GRPO run: end the episode when the game ends (no tool calls after the
   last strike), mask truncated completions, log full rollouts from step 1, check that tool-response tokens get no
   loss.
4. **Evaluation and replays.** Base vs trained vs the three reference players on the same 200 held-out seeds, with
   confidence intervals. Export a few hundred games as JSON replays (moves, model text, posterior per turn).
5. **App.** A static web page first: replay viewer (before vs after training, side by side), and play against the
   Bayesian player in the browser. Then a Hugging Face Space where you hide your fleet and the trained model hunts
   it (ZeroGPU or a small paid GPU; terms unverified). Says plainly that it is a research demo.
6. **Optional ablation.** Per-turn reward vs trajectory-level reward at equal compute, against the solver ceiling.

## What counts as success

On held-out boards, the trained model beats its own base on win rate and mean strikes by more than the confidence
interval, and its repeat and invalid rates fall near zero. Matching the post's 95% is a target, not a requirement;
we report where we land relative to hunt-and-target and the exact player either way.

## Risks

- Long episodes (up to 23 turns) make rollouts slow and push against the token cap. Keep thinking short and the
  per-turn observation compact; measure tokens per game in step 2 before choosing `max_completion_length`.
- Small models may fail at the coordinate format. If base invalid rate is very high, add a short SFT warm-up on
  hunt-and-target games before RL.
- Zero-variance GRPO groups if every game in a group wins or loses. Track `frac_reward_zero_std`; the strike bonus
  should keep groups varied.
