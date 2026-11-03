<html><head></head><body><p>Each quiz question is scored from the time to a correct answer and the number of wrong picks, on a scale from a floor F to a ceiling C. Accuracy controls how much the speed bonus is worth, so spamming answers cannot score well. At the end of a quiz, question scores are combined into a final score on a fixed scale, so quiz length does not change it.</p>
<h2>Goals</h2>
<ul>
<li>Reward both speed and accuracy, without letting either one dominate.</li>
<li>Make fast spamming score poorly: the time bonus is scaled by accuracy.</li>
<li>Give a slow but correct first answer a meaningful score: at least F + α(C − F).</li>
<li>Keep the score monotonically decreasing in elapsed time and in wrong answers, and always within [F, C].</li>
<li>Start the time penalty gently, with a grace period and a flat early curve, to allow for network lag, input delay and reading the image.</li>
<li>Use one scoring function for every question type, with any number of answer choices N ≥ 2 and no upper limit.</li>
<li>Keep the severity tunable through three constants: p (time drop-off), r (mistake penalty) and α (share earned by accuracy alone).</li>
</ul>
<h2>Formula</h2>
<p>The score combines a time factor and an accuracy factor, with accuracy gating the time bonus.</p>
<pre><code class="language-math">\text{Score} = F + (C - F) \cdot A(I) \cdot \left[\alpha + (1 - \alpha)\left(1 - x^{p}\right)\right]
</code></pre>
<p>where the accuracy factor A(I) is:</p>
<pre><code class="language-math">A(I) = r^{I}\left(1 - \frac{I}{N-1}\right)
</code></pre>
<p>and the normalized time x is bounded to the range [0, 1]:</p>
<pre><code class="language-math">x = \begin{cases} 0 &amp; t \le g \\ \frac{t - g}{T - g} &amp; g &lt; t &lt; T \\ 1 &amp; t \ge T \end{cases}
</code></pre>
<h3>How each piece works</h3>
<ol>
<li><strong>Normalize time.</strong> x runs from 0 to 1 over the timer. Answers inside the grace period g count as x = 0, with no time penalty.</li>
<li><strong>Time factor: 1 − x^p.</strong> With p &gt; 1 the curve starts flat and gets steeper as the timer runs down. p = 1 is a straight linear drop.</li>
<li><strong>Accuracy factor: A(I).</strong> Each wrong answer keeps a fraction r of the remaining accuracy credit, so the first mistake costs the most points. The (1 − I/(N−1)) term forces the factor to 0 when only the correct option is left, so a correct answer by elimination scores F. When N is large, this term is close to 1 and A(I) is close to r^I.</li>
<li><strong>Combine with gating.</strong> α of the available range is earned by accuracy alone, whatever the time. The remaining (1 − α) depends on speed. Both are multiplied by the accuracy factor, so a spammer's speed multiplies almost nothing.</li>
</ol>
<p>The function is monotonic in both t and I and bounded between F and C, for any N ≥ 2.</p>
<h3>Questions with more answer choices</h3>
<p>For the same number of wrong answers, a question with more choices scores slightly higher, because guessing is harder. This is intended. Fast scores (t ≤ g) with the Balanced preset:</p>

Wrong answers | N = 4 | N = 10 | N = 25
-- | -- | -- | --
0 | 1000 | 1000 | 1000
1 | 400 | 500 | 531
2 | 175 | 275 | 306
3 | 100 | 175 | 198
5 | — | 112 | 122


<h2>Visualization</h2>
<p>With the Balanced preset and N = 4, a first-try answer scores 1000 inside the grace period and 550 at timeout; each wrong pick drops the whole curve.</p>
<p><a href="https://claude.ai/chat/images/scoring_curves.png">Question score vs. time for 0–3 wrong answers, Balanced preset, N = 4</a></p>
<h3>Desmos expressions</h3>
<p>Paste each line into its own expression row. Set the window to x from 0 to T and y from 0 to about 1.1 × C, and widen the slider ranges to match the parameter table. Try raising N to see the large-N behavior.</p>
<pre><code class="language-text">C=1000
F=100
T=20
g=1.5
N=4
p=2
r=0.5
\alpha=0.5
u(t)=\max(0,\min(1,\frac{t-g}{T-g}))
A(I)=r^{I}\left(1-\frac{I}{N-1}\right)
S(t,I)=F+(C-F)A(I)\left(\alpha+(1-\alpha)\left(1-u(t)^{p}\right)\right)
L=[0...N-1]
y=S(x,L)\left\{0\le x\le T\right\}
y=F+\alpha(C-F)\left\{0\le x\le T\right\}
K=A(1)
</code></pre>
<ul>
<li><code>y=S(x,L)</code> draws one curve per wrong-answer count, 0 through N − 1.</li>
<li>The flat line F + α(C − F) is the slow-but-correct guarantee. The 1-wrong curve must start at or below it.</li>
<li>K is the anti-spam check and must stay at or below α.</li>
</ul>
<h2>Implementation plan</h2>
<ol>
<li><strong>Write pure functions</strong>, <code>score(t, I, T, N, config)</code> and <code>finalScore(scores, config)</code>, with no hard-coded constants.</li>
<li><strong>Add property-based unit tests:</strong> question scores stay within [F, C]; they never increase with t or I; an instant first try equals C; all wrong or timeout equals F; A(1) ≤ α for every preset across a wide range of N (for example 2 to 100); the final score does not change with quiz length.</li>
<li><strong>Implement timing.</strong> Use the method chosen under <a href="https://claude.ai/chat/7d78d826-442a-4237-a93f-cbf036e3fae8?artifact=8b8dc693-27e0-4e26-bf76-afc445a678d0#measuring-time">Measuring time</a>, and enforce the timeout on the server in every case.</li>
<li><strong>Build a tuning harness:</strong> a small script or notebook that plots score against t for each value of I and several values of N, so the team can adjust p, r and α visually.</li>
<li><strong>Playtest and adjust</strong> the constants using real response-time data.</li>
</ol>
<h3>Config file</h3>
<p>All tuning constants live in one config file, not inside the formula. Presets become separate configs, and tests can loop over them.</p>
<pre><code class="language-json">{
  "scoring": {
    "ceiling": 1000,
    "floor": 100,
    "gracePeriodSec": 1.5,
    "timeExponent": 2,
    "mistakeRetention": 0.5,
    "accuracyWeight": 0.5,
    "finalScoreCeiling": 100
  }
}
</code></pre>
<h3>Decisions</h3>
<ul>
<li>One scoring function and one set of constants for every question type. Rules such as attempt limits or partial credit are set per test, outside the scoring algorithm.</li>
<li>N varies by question, is passed in with each question, and has no upper limit.</li>
<li>Questions with more answer choices score slightly higher for the same number of wrong answers, since guessing is harder.</li>
<li>When the timer runs out, the question scores F and locks.</li>
<li>The clock runs until the correct answer, including through wrong attempts.</li>
<li>The grace period is a fixed number of seconds.</li>
<li>Scores are continuous; round only for display.</li>
<li>The final quiz score is the sum of question scores scaled to a fixed ceiling M.</li>
</ul>
<h3>Open questions</h3>
<ul>
<li>[ ] Which timing method: server-side, client-side or hybrid?</li>
</ul></body></html>Each quiz question is scored from the time to a correct answer and the number of wrong picks, on a scale from a floor F to a ceiling C. Accuracy controls how much the speed bonus is worth, so spamming answers cannot score well. At the end of a quiz, question scores are combined into a final score on a fixed scale, so quiz length does not change it.

## Goals

- Reward both speed and accuracy, without letting either one dominate.
- Make fast spamming score poorly: the time bonus is scaled by accuracy.
- Give a slow but correct first answer a meaningful score: at least F + α(C − F).
- Keep the score monotonically decreasing in elapsed time and in wrong answers, and always within [F, C].
- Start the time penalty gently, with a grace period and a flat early curve, to allow for network lag, input delay and reading the image.
- Use one scoring function for every question type, with any number of answer choices N ≥ 2 and no upper limit.
- Keep the severity tunable through three constants: p (time drop-off), r (mistake penalty) and α (share earned by accuracy alone).

## Formula

The score combines a time factor and an accuracy factor, with accuracy gating the time bonus.

```math
\text{Score} = F + (C - F) \cdot A(I) \cdot \left[\alpha + (1 - \alpha)\left(1 - x^{p}\right)\right]
```

where the accuracy factor A(I) is:

```math
A(I) = r^{I}\left(1 - \frac{I}{N-1}\right)
```

and the normalized time x is bounded to the range [0, 1]:

```math
x = \begin{cases} 0 & t \le g \\ \frac{t - g}{T - g} & g < t < T \\ 1 & t \ge T \end{cases}
```

### How each piece works

1. **Normalize time.** x runs from 0 to 1 over the timer. Answers inside the grace period g count as x = 0, with no time penalty.
2. **Time factor: 1 − x^p.** With p > 1 the curve starts flat and gets steeper as the timer runs down. p = 1 is a straight linear drop.
3. **Accuracy factor: A(I).** Each wrong answer keeps a fraction r of the remaining accuracy credit, so the first mistake costs the most points. The (1 − I/(N−1)) term forces the factor to 0 when only the correct option is left, so a correct answer by elimination scores F. When N is large, this term is close to 1 and A(I) is close to r^I.
4. **Combine with gating.** α of the available range is earned by accuracy alone, whatever the time. The remaining (1 − α) depends on speed. Both are multiplied by the accuracy factor, so a spammer's speed multiplies almost nothing.

The function is monotonic in both t and I and bounded between F and C, for any N ≥ 2.

### Questions with more answer choices

For the same number of wrong answers, a question with more choices scores slightly higher, because guessing is harder. This is intended. Fast scores (t ≤ g) with the Balanced preset:

| Wrong answers | N = 4 | N = 10 | N = 25 |
| --- | --- | --- | --- |
| 0 | 1000 | 1000 | 1000 |
| 1 | 400 | 500 | 531 |
| 2 | 175 | 275 | 306 |
| 3 | 100 | 175 | 198 |
| 5 | — | 112 | 122 |

## Measuring time

t runs from when the question starts to when the correct answer is submitted. The clock keeps running through wrong attempts. If it reaches T first, the question scores F and locks.

| Method | How t is measured | Pros | Cons |
| --- | --- | --- | --- |
| Client-side | The front end starts a timer when the question renders and sends the elapsed time with each answer | Excludes network latency; precise; simple to build | Easy to fake: a user can send any t, so scores can't be trusted for leaderboards |
| Server-side | The backend records a timestamp when it sends the question and another when it receives the correct answer; t is the difference | Can't be tampered with; one trusted clock | Includes network round-trip and image load time, so slower connections lose some points (the grace period absorbs part of this) |
| Hybrid | The client reports its elapsed time t_c and the server measures its own t_s; the server accepts t_c only if 0 ≤ t_s − t_c ≤ a latency allowance, otherwise it uses t_s | Fair to slow connections and hard to fake | More complex; the latency allowance needs tuning |

Recommended start: server-side, with the grace period covering typical latency and image load. Move to hybrid if playtests show slower connections are noticeably penalized. In every method, the server enforces the timeout.

## Final quiz score

At the end of a quiz, question scores are summed and scaled to a fixed ceiling M. A quiz played equally well scores the same whatever its length, so longer quizzes are not rewarded just for being longer.

```math
\text{Final score} = M \cdot \frac{\sum_{i=1}^{n} \text{Score}_i}{n \cdot C}
```

n is the number of questions. The final score ranges from M · F/C to M (10 to 100 with the defaults), so finishing a quiz always earns some credit for effort. Per-question scores are still shown during play, Kahoot-style.

## Parameters

Two inputs come from each answer, two settings come from each question, and seven constants tune the scoring.

### Inputs (per answer)

| Param | Meaning | Notes |
| --- | --- | --- |
| t | Seconds from question start to the correct answer | See [[Measuring time](https://claude.ai/chat/7d78d826-442a-4237-a93f-cbf036e3fae8?artifact=8b8dc693-27e0-4e26-bf76-afc445a678d0#measuring-time)](#measuring-time) |
| I | Wrong choices picked before the correct one | 0 to N − 1 |

### Question settings

| Param | Meaning | Default | Notes |
| --- | --- | --- | --- |
| T | Time allotted per question (s) | 20 | Must be greater than g |
| N | Number of answer choices | Set per question | Any integer of at least 2; no upper limit |

### Tuning constants

| Param | Meaning | Default | Range | Effect of increasing |
| --- | --- | --- | --- | --- |
| C | Ceiling: max question score (first try, inside the grace period) | 1000 | Greater than F | Raises the whole scale |
| F | Floor: minimum question score (all wrong or timed out) | 100 | 0 up to C | Raises the minimum payout |
| g | Grace period: a fixed number of seconds with no time penalty | 1.5 | 0 to about 3 | More forgiveness for lag and reading |
| p | Time curve exponent | 2 | 1 to 4 | Flatter early, steeper near timeout (1 = linear) |
| r | Share of accuracy credit kept after each wrong answer | 0.5 | Greater than 0, at most α | Mistakes cost less |
| α | Share of points earned by accuracy alone, regardless of time | 0.5 | 0 to 1 | Slow but correct answers score higher; speed matters less |
| M | Final quiz score ceiling | 100 | Greater than 0 | Rescales the final score only |

## Rules, edge cases and presets

### Anti-spam constraint

One quick wrong guess must never beat a slow first-try correct answer. That requires A(1) ≤ α, which holds for every N whenever:

```math
r \le \alpha
```

Because this does not depend on N, one set of constants works for every question type. Check it in a unit test whenever r or α change.

### Edge cases

- Question locks before a correct answer (timer reaches T, or a test-level rule ends the question) → F.
- I = N − 1 (correct only by elimination) → F.
- t ≤ g with I = 0 → C.
- N = 2: one wrong answer leaves only the correct option, so the score is F.
- Scores are continuous; round only for display.

### Presets

Every preset satisfies r ≤ α, so each passes the anti-spam constraint for any N. Balanced is the default.

| Preset | g (s) | p | r | α | Feel |
| --- | --- | --- | --- | --- | --- |
| Balanced | 1.5 | 2 | 0.5 | 0.5 | Even trade-off between speed and accuracy |
| Forgiving | 2 | 3 | 0.6 | 0.6 | Long flat start; mistakes cost less; slow answers still score well |
| Competitive | 1 | 1.5 | 0.3 | 0.35 | Time pressure starts early; mistakes are costly; speed matters more |

## Visualization

With the Balanced preset and N = 4, a first-try answer scores 1000 inside the grace period and 550 at timeout; each wrong pick drops the whole curve.

![[Question score vs. time for 0–3 wrong answers, Balanced preset, N = 4](https://claude.ai/chat/images/scoring_curves.png)](images/scoring_curves.png)

### Desmos expressions

Paste each line into its own expression row. Set the window to x from 0 to T and y from 0 to about 1.1 × C, and widen the slider ranges to match the parameter table. Try raising N to see the large-N behavior.

```text
C=1000
F=100
T=20
g=1.5
N=4
p=2
r=0.5
\alpha=0.5
u(t)=\max(0,\min(1,\frac{t-g}{T-g}))
A(I)=r^{I}\left(1-\frac{I}{N-1}\right)
S(t,I)=F+(C-F)A(I)\left(\alpha+(1-\alpha)\left(1-u(t)^{p}\right)\right)
L=[0...N-1]
y=S(x,L)\left\{0\le x\le T\right\}
y=F+\alpha(C-F)\left\{0\le x\le T\right\}
K=A(1)
```

- `y=S(x,L)` draws one curve per wrong-answer count, 0 through N − 1.
- The flat line F + α(C − F) is the slow-but-correct guarantee. The 1-wrong curve must start at or below it.
- K is the anti-spam check and must stay at or below α.

## Implementation plan

1. **Write pure functions**, `score(t, I, T, N, config)` and `finalScore(scores, config)`, with no hard-coded constants.
2. **Add property-based unit tests:** question scores stay within [F, C]; they never increase with t or I; an instant first try equals C; all wrong or timeout equals F; A(1) ≤ α for every preset across a wide range of N (for example 2 to 100); the final score does not change with quiz length.
3. **Implement timing.** Use the method chosen under [[Measuring time](https://claude.ai/chat/7d78d826-442a-4237-a93f-cbf036e3fae8?artifact=8b8dc693-27e0-4e26-bf76-afc445a678d0#measuring-time)](#measuring-time), and enforce the timeout on the server in every case.
4. **Build a tuning harness:** a small script or notebook that plots score against t for each value of I and several values of N, so the team can adjust p, r and α visually.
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
    "mistakeRetention": 0.5,
    "accuracyWeight": 0.5,
    "finalScoreCeiling": 100
  }
}
```

### Decisions

- One scoring function and one set of constants for every question type. Rules such as attempt limits or partial credit are set per test, outside the scoring algorithm.
- N varies by question, is passed in with each question, and has no upper limit.
- Questions with more answer choices score slightly higher for the same number of wrong answers, since guessing is harder.
- When the timer runs out, the question scores F and locks.
- The clock runs until the correct answer, including through wrong attempts.
- The grace period is a fixed number of seconds.
- Scores are continuous; round only for display.
- The final quiz score is the sum of question scores scaled to a fixed ceiling M.

### Open questions

- [ ] Which timing method: server-side, client-side or hybrid?