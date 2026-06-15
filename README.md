# ⚽ Offside Lab

An interactive simulator that teaches the football **offside rule** by playing.

**▶ Play it: https://asafshm.github.io/offside-lab/**

![Offside Lab — a top-down pitch with players, the offside line, and a live onside/offside verdict](screenshot.png)

Drag the players around a top-down pitch. A live offside line follows the
second-to-last defender, the runner shows an instant **onside / offside** verdict,
and hitting **PASS** freezes the moment the ball is kicked — the instant that
actually decides offside. There's a free-play sandbox, four teaching scenarios,
a random generator, and a scored quiz.

- Single self-contained `index.html` — no build step, no dependencies, works offline.
- Mouse **and** touch — phone-friendly.

> **Simplified for learning.** It focuses on the core mechanics — the
> second-to-last defender, *level = onside*, and *never offside in your own half* —
> and intentionally leaves out finer points of the Laws of the Game such as
> "interfering with play", throw-ins, corners and goal-kicks.

Built for fun to explain offside to my kid during the World Cup. 🙂
