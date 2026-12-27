# Python Projects

**Small Python projects collection**

**Two small, standalone Python programs that each solve one puzzle: finding where a number first appears in the EKG number sequence, and picking the square that blocks a two-in-a-row in tic-tac-toe.**

## What it does

- `ECGSequence.py` builds the EKG sequence (OEIS [A064413](https://oeis.org/A064413)) only as far as needed and returns the 0-based position of a number you ask about, e.g. 3, 5 and 7 are at positions 4, 9 and 13.
- `tic_tac_toe_blocker.py` takes two squares (0-8) held by one player and returns the third square on their shared line, or `-1` if they do not share one.
- Both are written to be read: the EKG code uses a list and a set, and the blocker models the 8 winning lines as plain data instead of special cases.

## Who it is for

Readers who want to see early, coursework-style Python (written April 2024) and how a precise rule turns into a few lines of code. It is not a library or a tool, and no further work is planned. This README describes it at that small size.

## How it works

The EKG program keeps the sequence so far plus a set of used numbers, then repeatedly appends the smallest unused number that shares a factor greater than 1 with the last term, until the requested number appears. The blocker looks up the one winning line that contains both squares and returns its remaining square. A diagram is in [How it works (detail)](#how-it-works-detail) below.

## Try it

```bash
git clone https://github.com/AlexRosen23/Python-Projects.git
cd Python-Projects
python3 ECGSequence.py            # prints 4, 9 and 13
python3 -c "from tic_tac_toe_blocker import tic_tac_toe_blocker as b; print(b(0, 1))"   # prints 2
```

## At a glance

| | |
|---|---|
| **Status** | Finished small exercises (2024). No further work planned. |
| **Stack** | Python 3, standard library only. No dependencies, no tests. |
| **Run it** | `python3 ECGSequence.py` (prints `4`, `9`, `13`) |
| **Verified** | 2026-11-09 against `main` at `07b6e00`, with Python 3.9.6 on macOS ([how](#testing-and-ci)) |

## Why this exists

Both programs are small exercises in turning a precise rule into code, written as coursework-style problems
during my studies (the original 2024 README describes them as "concise and straightforward programs" from that
period).

- **The EKG sequence** (OEIS [A064413](https://oeis.org/A064413)) starts 1, 2, then each next term is the
  smallest positive integer not yet used that shares a factor greater than 1 with the previous term. The rule is
  easy to state and easy to get subtly wrong (forgetting "not yet used", or searching from the wrong starting
  point). The exercise is to generate the sequence only as far as needed and answer "at what position does `n`
  appear?".
- **The tic-tac-toe blocker** asks for the one square that stops an opponent who holds two squares of the same
  line. The question is how to represent the board so the answer falls out of a lookup instead of a pile of
  special cases. Listing the 8 winning lines as data does that.

What they show is limited and stated plainly: basic control flow, sets for membership checks, and modelling a
rule as data. They are not a library or a tool.

## What works today

| capability | status | how it was verified |
|---|---|---|
| `ecg_seq_index(n)` returns the 0-based index of `n` in the EKG sequence | Working for `n ≥ 1` | `python3 ECGSequence.py` printed `4`, `9`, `13` (2026-11-09); the indices of the first 20 terms all match OEIS A064413 (checked with a throwaway script, not committed) |
| `tic_tac_toe_blocker(pos1, pos2)` returns the blocking square, or `-1` | Working for two different squares 0–8; anything else returns `-1` | called directly on 2026-11-09: `(0,1)→2`, `(1,0)→2`, `(2,4)→6`, `(0,5)→-1` |
| Input validation | Basic | `ecg_seq_index(n)` raises `ValueError` for `n < 1` (it used to loop forever); `tic_tac_toe_blocker` returns `-1` for a repeated or out-of-range square (it used to return a meaningless square) |
| Tests | Not built | none in the repo |

## Quick start

**Requirements:** Python 3 (checked with 3.9.6). Nothing to install.

```bash
git clone https://github.com/AlexRosen23/Python-Projects.git
cd Python-Projects
python3 ECGSequence.py            # prints 4, 9 and 13: the positions of 3, 5 and 7
python3 -c "from tic_tac_toe_blocker import tic_tac_toe_blocker as b; print(b(0, 1))"   # prints 2
```

`python3 tic_tac_toe_blocker.py` on its own prints nothing: it only defines the function, and its example call is
a comment. The `ECGSequence` examples run only when the file is run directly, not when it is imported.

## How it works (detail)

```mermaid
flowchart LR
  subgraph ecg["ECGSequence.py"]
    a["sequence = [1, 2]<br/>included = {1, 2}"] --> b{"n in included?"}
    b -->|no| c["smallest unused candidate ≥ 2<br/>sharing a factor > 1 with the last term"]
    c --> d["append + add to set"] --> b
    b -->|yes| e["return sequence.index(n)"]
  end
  subgraph ttt["tic_tac_toe_blocker.py"]
    f["8 winning lines as data"] --> g{"line contains<br/>pos1 and pos2?"}
    g -->|yes| h["return the third square"]
    g -->|"no line does"| i["return -1"]
  end
```

**`ECGSequence.py`.** The sequence lives in a list (for the final `index` call) and a set (for constant-time
"already used?" checks). Each step scans candidates upward from 2 and tests the shared-factor rule by trial
division up to the smaller number. That is quadratic-ish, but fast enough here: finding 97 (index 181) takes about
0.01 s.

**`tic_tac_toe_blocker.py`.** The board is numbered 0–8 row by row. The 8 winning lines (3 rows, 3 columns, 2
diagonals) are a list. The function returns the remaining square of the first line that contains both given
squares. Two squares share at most one line, so the first match is the only one.

## How it was built

| date | commit | what |
|---|---|---|
| 2024-04-29 | `e0effa7` | `tic_tac_toe_blocker.py` |
| 2024-04-29 | `7f2822f` | first README (a short introduction) |
| 2024-04-29 | `2da30bb` | `ECGSequence.py` |
| 2026-11-07 | `817d23b`, [PR #1](https://github.com/AlexRosen23/Python-Projects/pull/1) | README rewritten with Claude Code |
| 2026-11-09 | [PR #2](https://github.com/AlexRosen23/Python-Projects/pull/2) | full write-up, with the code re-run and its limits measured |
| 2026-11-10 | audit | `.gitignore` for Python caches and virtual environments |

The two programs were written in April 2024, before Claude Code existed, and no Claude Code session on record
touched the code. The only AI-assisted changes are the README rewrites in 2026.

## Limitations and what's next

- **Only basic input validation.** `ecg_seq_index` rejects `n < 1` with a `ValueError` and the blocker returns `-1` for a
  repeated or out-of-range square, but neither checks types.
- **No tests.** The checks above were run by hand for this README.
- **Next, if this repo is ever revisited:** add a few `pytest` cases built from OEIS A064413.
  Nothing is planned. Newer work lives in other repositories.

## Repository map

| path | what it is |
|---|---|
| `ECGSequence.py` | EKG sequence index finder (45 lines) |
| `tic_tac_toe_blocker.py` | tic-tac-toe blocking move (44 lines) |
| `README.md` | this file |
| `FEATURES.md` | feature-by-feature rundown |
| `.gitignore` | keeps `__pycache__/`, virtual environments and macOS metadata out of git |

## Testing and CI

There is no test suite. For this README (2026-11-09, Python 3.9.6, macOS) I ran `python3 ECGSequence.py`
(output `4`, `9`, `13`, as the comments expect), checked the first 20 sequence positions against OEIS A064413,
and called the blocker on the cases in [What works today](#what-works-today).

GitHub Actions is enabled on this repository, but it has no workflow files, so nothing runs.

## Related

- The EKG sequence: [OEIS A064413](https://oeis.org/A064413).
- MIT License, Copyright (c) 2026 Alex T. Rosen. See [LICENSE](LICENSE).
