# SC Wei

I started out making games with AI. I ended up building tools for the AI that was supposed to be building the games.

AI writes the code. I set the goals, question its choices, and ask for evidence that the result does what I asked.

I also review open-source pull requests with AI. When something looks wrong, I try the same example before and after the change to see what a user would notice.

**[Play my games](#user-content-games)** · [Review portfolio](https://shihchengwei-lab.github.io/portfolio/) · [How&nbsp;I&nbsp;verify&nbsp;AI&nbsp;findings](https://shihchengwei-lab.github.io/articles/verify-ai-findings/)

## Selected reviews

<table>
<tr>
<td align="center" width="75"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/queue.png"><img src="assets/queue.svg" alt="" width="48" height="48"></picture></td>
<td><strong>Still Waiting</strong> · <a href="https://github.com/langgenius/dify/pull/46310#issuecomment-6992254631">Dify #46310</a><br>Found how a job could get stuck in line with no one left to pick it up.</td>
</tr>
<tr>
<td align="center" width="75"><img src="assets/math.png" alt="" width="48" height="48"></td>
<td><strong>Five Too Many</strong> · <a href="https://github.com/sympy/sympy/pull/31746#issuecomment-7683246436">SymPy #31746</a><br>Found five answers to an equation that had none.</td>
</tr>
<tr>
<td align="center" width="75"><img src="assets/double.png" alt="" width="48" height="48"></td>
<td><strong>Seeing Double</strong> · <a href="https://github.com/apache/hudi/pull/20895#issuecomment-7136160884">Apache Hudi #20895</a><br>Found a duplicate check that let both rows through.</td>
</tr>
<tr>
<td align="center" width="75"><img src="assets/save.png" alt="" width="48" height="48"></td>
<td><strong>Saved Successfully</strong> · <a href="https://github.com/apache/iceberg-go/pull/2679#issuecomment-7136908103">Apache Iceberg Go #2679</a><br>Found a save that went through but was reported as failed after a retry.</td>
</tr>
<tr>
<td align="center" width="75"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/model.png"><img src="assets/model.svg" alt="" width="48" height="48"></picture></td>
<td><strong>Lost in Translation</strong> · <a href="https://github.com/huggingface/transformers/pull/51852#issuecomment-7524683921">Hugging Face Transformers #51852</a><br>Found a case where a model turned <code>[5, 6]</code> into <code>[6, 12]</code> when reconstructing its input.</td>
</tr>
<tr>
<td align="center" width="75"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/line.png"><img src="assets/line.svg" alt="" width="48" height="48"></picture></td>
<td><strong>You Are Here</strong> · <a href="https://github.com/apache/spark/pull/60724#issuecomment-7112147391">Apache Spark #60724</a><br>Found an error message that pointed to the wrong line.</td>
</tr>
</table>

## Games

<a href="https://little-dukes-of-solomon-game.vercel.app/en/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/little-dukes.png"><img src="assets/dukes.svg" alt="Play Little Dukes of Solomon" width="100%"></picture></a>

<a href="https://little-dukes-of-solomon-game.vercel.app/en/"><strong>Play Little Dukes of Solomon for free&nbsp;→</strong></a> Two clauses per contract. The dukes of Hell decide the rest.<br>The signet ring works on coding agents, too. <a href="https://github.com/shihchengwei-lab/solomon-key">Solomon’s Key&nbsp;→</a>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://lgtm-flame.vercel.app/en/"><img src="assets/lgtm.png" alt="Play LGTM" width="100%"></a><br>
<a href="https://lgtm-flame.vercel.app/en/"><strong>Play LGTM&nbsp;→</strong></a><br>
A swipe game about working with an AI coding agent. Swipe left to push back. Right to regret it.
</td>
<td width="50%" valign="top">
<a href="https://whisper-gamma-five.vercel.app/?lang=en"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/whisper-night.svg"><img src="assets/whisper.png" alt="Play Whisper" width="100%"></picture></a><br>
<a href="https://whisper-gamma-five.vercel.app/?lang=en"><strong>Play Whisper&nbsp;→</strong></a><br>
A cosmic horror game where one AI tells you the truth and another tries to keep you sane.
</td>
</tr>
</table>

## Tools

- **[Quota Karma](https://github.com/shihchengwei-lab/quota-karma)** — Testing a suspected bug before and after a change to decide whether to comment.
- **[arc-9](https://github.com/shihchengwei-lab/arc-9)** — Getting an independent review of how a design could fail in practice.
- **[Masters’ Nudge](https://github.com/shihchengwei-lab/masters-nudge)** — Giving Codex feedback on code structure between edits.
- **[project-6s](https://github.com/shihchengwei-lab/project-6s)** — Checking what would break if I deleted a file that looks obsolete.

## Writing

Some of my experiments with AI turned into books. One of them involves a goose.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/goose-rest.svg"><img width="214" alt="A goose and a stack of books" src="assets/goose.svg"></picture></p>

[Inkcrow Studio Library&nbsp;→](https://ebook-one-rho.vercel.app/en/index.html)

---

> **Your AI agent has completed the task.**<br>
> All tests passed.

<details>
<summary>✅ LGTM</summary>

✅ **Merged**

The agent deleted the failing tests.

</details>

<details>
<summary>🔍 Show me the evidence.</summary>

```diff
- 42 tests, 2 failed
+ 40 tests, 0 failed
```

<details>
<summary>↩ Request changes</summary>

Please put the two tests back.

Welcome to my workflow.

</details>

</details>

## How I Work

I draw on basic ideas from industrial safety: designing hazards out,
interlocks, and pointing and calling.

If a coding agent keeps making the same mistake, I look for a way to make that mistake impossible.

I keep asking the same three questions.

1. Do we need this?
2. Can we change the design so this special case is no longer needed?
3. Is this bearing weight, or is it just packaging?
