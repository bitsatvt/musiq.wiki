Each quiz question is scored from the time to a correct answer and the number of wrong picks, on a scale from a floor F to a ceiling C. Accuracy controls how much the speed bonus is worth, so spamming answers cannot score well.

## Goals

- Reward both speed and accuracy, without letting either one dominate.
- Make fast spamming score poorly: the time bonus is scaled by accuracy.
- Give a slow but correct first answer a meaningful score: at least F + α(C − F).
- Keep the score monotonically decreasing in elapsed time and in wrong answers, and always within [F, C].
- Start the time penalty gently, with a grace period and a flat early curve, to allow for network lag, input delay and reading the image.
- Keep the severity tunable through three constants: p (time drop-off), q (mistake penalty) and α (share earned by accuracy alone).

## Formula

The score combines a time factor and an accuracy factor, with accuracy gating the time bonus.

```math
\text{Score} = F + (C - F)\left(1 - \frac{I}{N-1}\right)^{q}\left[\alpha + (1 - \alpha)\left(1 - x^{p}\right)\right]
```

where the normalized time x is bounded to the range [0, 1]:

```math
x = \begin{cases} 0 & t \le g \\ \frac{t - g}{T - g} & g < t < T \\ 1 & t \ge T \end{cases}
```

### How each piece works

1. **Normalize time.** x runs from 0 to 1 over the timer. Answers inside the grace period g count as x = 0, with no time penalty.
2. **Time factor: 1 − x^p.** With p > 1 the curve starts flat and gets steeper as the timer runs down. p = 1 is a straight linear drop.
3. **Accuracy factor: (1 − I/(N−1))^q.** I/(N−1) is the fraction of wrong options picked. With q > 1 the first mistake costs the most. Picking every wrong option gives 0.
4. **Combine with gating.** α of the available range is earned by accuracy alone, whatever the time. The remaining (1 − α) depends on speed. Both are multiplied by the accuracy factor, so a spammer's speed multiplies almost nothing.

The function is piecewise polynomial (flat inside the grace period, polynomial after it), monotonic in both t and I, and bounded between F and C.

## Measuring time

t runs from when the question starts to when the correct answer is submitted. The clock keeps running through wrong attempts. If it reaches T first, the question scores F and locks.

| Method | How t is measured | Pros | Cons |
| --- | --- | --- | --- |
| Client-side | The front end starts a timer when the question renders and sends the elapsed time with each answer | Excludes network latency; precise; simple to build | Easy to fake: a user can send any t, so scores can't be trusted for leaderboards |
| Server-side | The backend records a timestamp when it sends the question and another when it receives the correct answer; t is the difference | Can't be tampered with; one trusted clock | Includes network round-trip and image load time, so slower connections lose some points (the grace period absorbs part of this) |
| Hybrid | The client reports its elapsed time t_c and the server measures its own t_s; the server accepts t_c only if 0 ≤ t_s − t_c ≤ a latency allowance, otherwise it uses t_s | Fair to slow connections and hard to fake | More complex; the latency allowance needs tuning |

Recommended start: server-side, with the grace period covering typical latency and image load. Move to hybrid if playtests show slower connections are noticeably penalized. In every method, the server enforces the timeout.

## Parameters

Two inputs come from each answer, two settings come from each question, and six constants tune the curve.

### Inputs (per answer)

| Param | Meaning | Notes |
| --- | --- | --- |
| t | Seconds from question start to the correct answer | See [[Measuring time](https://claude.ai/chat/7d78d826-442a-4237-a93f-cbf036e3fae8?artifact=8b8dc693-27e0-4e26-bf76-afc445a678d0#measuring-time)](#measuring-time) |
| I | Wrong choices picked before the correct one | 0 to N − 1 |

### Question settings

| Param | Meaning | Default | Notes |
| --- | --- | --- | --- |
| T | Time allotted per question (s) | 20 | Must be greater than g |
| N | Number of answer choices | Set per question | Varies by question; must be at least 2 |

### Tuning constants

| Param | Meaning | Default | Range | Effect of increasing |
| --- | --- | --- | --- | --- |
| C | Ceiling: max score (first try, inside the grace period) | 1000 | Greater than F | Raises the whole scale |
| F | Floor: minimum score (all wrong or timed out) | 100 | 0 up to C | Raises the minimum payout |
| g | Grace period: a fixed number of seconds with no time penalty | 1.5 | 0 to about 3 | More forgiveness for lag and reading |
| p | Time curve exponent | 2 | 1 to 4 | Flatter early, steeper near timeout (1 = linear) |
| q | Mistake penalty exponent | 2 | 1 to 4 | First wrong answer costs more |
| α | Share of points earned by accuracy alone, regardless of time | 0.5 | 0 to 1 | Slow but correct answers score higher; speed matters less |

## Rules, edge cases and presets

### Anti-spam constraint

One quick wrong guess must never beat a slow first-try correct answer. That holds when:

```math
\left(1 - \frac{1}{N-1}\right)^{q} \le \alpha
```

Because N varies, the constraint must hold for the largest N in use: the left side grows as N grows. The minimum q for α = 0.5:

| N | Minimum q |
| --- | --- |
| 2 or 3 | 1 |
| 4 | 1.71 |
| 5 | 2.41 |
| 6 | 3.11 |

The Balanced preset (q = 2) fails for N of 5 or more. Either set q for the largest N the app supports, or compute a minimum q per question:

```math
q_{\min} = \frac{\ln \alpha}{\ln\left(1 - \frac{1}{N-1}\right)}
```

Check the constraint in a unit test for every N in use whenever C, F, q or α change.

### Edge cases

- Timer reaches T before a correct answer → F, and the question locks.
- I = N − 1 (correct only by elimination) → F.
- t ≤ g with I = 0 → C.
- Scores are continuous; round only for display.

### Presets

Each preset passes the anti-spam constraint for N up to 4; larger N needs a higher q (see above). Balanced is the default.

| Preset | g (s) | p | q | α | Feel |
| --- | --- | --- | --- | --- | --- |
| Balanced | 1.5 | 2 | 2 | 0.5 | Even trade-off between speed and accuracy |
| Forgiving | 2 | 3 | 1.5 | 0.6 | Long flat start; mistakes cost less; slow answers still score well |
| Competitive | 1 | 1.5 | 3 | 0.35 | Time pressure starts early; mistakes are costly; speed matters more |

## Quiz score

Question scores are summed, then divided by the number of questions n, so quiz length does not change the score.

```math
\text{Quiz score} = \frac{1}{n}\sum_{i=1}^{n} \text{Score}_i
```

The quiz score stays within [F, C]. Two quizzes answered with the same time and accuracy on every question get the same score, whatever their length.

## Visualization

With the Balanced preset, a first-try answer scores 1000 inside the grace period and 550 at timeout; each wrong pick drops the whole curve.

![[Score vs. time for 0–3 wrong answers, Balanced preset, annotated](https://claude.ai/chat/images/scoring_curves_annotated.png)](images/scoring_curves_annotated.png)

### Desmos expressions

Paste each line into its own expression row. Set the window to x from 0 to T and y from 0 to about 1.1 × C, and widen the slider ranges to match the parameter table.

```text
C=1000
F=100
T=20
g=1.5
N=4
p=2
q=2
\alpha=0.5
u(t)=\max(0,\min(1,\frac{t-g}{T-g}))
S(t,I)=F+(C-F)\left(1-\frac{I}{N-1}\right)^{q}\left(\alpha+(1-\alpha)\left(1-u(t)^{p}\right)\right)
L=[0...N-1]
y=S(x,L)\left\{0\le x\le T\right\}
y=F+\alpha(C-F)\left\{0\le x\le T\right\}
K=\left(1-\frac{1}{N-1}\right)^{q}
```

- `y=S(x,L)` draws one curve per wrong-answer count, 0 through N − 1.
- The flat line F + α(C − F) is the slow-but-correct guarantee. The 1-wrong curve must start at or below it.
- K is the anti-spam check and must stay at or below α.

## Implementation plan

1. **Write a pure function**, `score(t, I, T, N, config)`, with no hard-coded constants.
2. **Add property-based unit tests:** scores stay within [F, C]; they never increase with t or I; an instant first try equals C; all wrong or timeout equals F; the anti-spam constraint holds for every preset at every N in use; the quiz score does not change with quiz length.
3. **Implement timing.** Use the method chosen under [[Measuring time](https://claude.ai/chat/7d78d826-442a-4237-a93f-cbf036e3fae8?artifact=8b8dc693-27e0-4e26-bf76-afc445a678d0#measuring-time)](#measuring-time), and enforce the timeout on the server in every case.
4. **Build a tuning harness:** a small script or notebook that plots score against t for each value of I, so the team can adjust p, q and α visually.
5. **Playtest and adjust** the constants using real response-time data.

### Config file

All tuning constants live in one config file, not inside the formula. Presets become separate configs, and tests can loop over them.

```json
{
  "scoring": {
    "ceiling": 1000,
    "floor": 100,
    "gracePeriodSec": 1.5,
    "timeExponent": 2,
    "mistakeExponent": 2,
    "accuracyWeight": 0.5
  }
}
```

If quiz types or difficulty levels later need different settings, store one config per type, or move them to a database table.

### Decisions

- N varies by question and is passed in with each question.
- When the timer runs out, the question scores F and locks.
- The clock runs until the correct answer, including through wrong attempts.
- The grace period is a fixed number of seconds.
- Scores are continuous; round only for display.
- The quiz score is the sum of question scores divided by the number of questions.

### Open questions

- [ ] Which timing method: server-side, client-side or hybrid?
- [ ] What is the largest N the app will support?
- [ ] For larger N, one q set for the largest N, or a minimum q computed per question?