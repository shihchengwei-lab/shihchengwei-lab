# shihchengwei-lab

I make games and tools with coding agents.
AI writes the code. I set the goals, question its choices, and ask for evidence that the result does what I asked.

In open source, I share findings and questions from AI-assisted pull request reviews.

## Skills

- Proficient in prompt engineering

## Achievements (With AI)

- Found how a job could get stuck in line with no one left to pick it up. [Dify #46310](https://github.com/langgenius/dify/pull/46310#issuecomment-6992254631)
- Found five answers to an equation that had none. [SymPy #31746](https://github.com/sympy/sympy/pull/31746#issuecomment-7683246436)
- Found a duplicate check that let both rows through. [Apache Hudi #20895](https://github.com/apache/hudi/pull/20895#issuecomment-7136160884)
- Found a save that went through but was reported as failed after a retry. [Apache Iceberg Go #2679](https://github.com/apache/iceberg-go/pull/2679#issuecomment-7136908103)
- Found a case where a model turned `[5, 6]` into `[6, 12]` when reconstructing its input. [Hugging Face Transformers #51852](https://github.com/huggingface/transformers/pull/51852#issuecomment-7524683921)
- Found an error message that pointed to the wrong line. [Apache Spark #60724](https://github.com/apache/spark/pull/60724#issuecomment-7112147391)

[Full review portfolio](https://shihchengwei-lab.github.io/portfolio/)

## Games

- [LGTM](https://lgtm-flame.vercel.app/en/) — A swipe game about working with an AI coding agent. Swipe left to push back. Right to regret it.
- [Whisper](https://whisper-gamma-five.vercel.app/?lang=en) — A cosmic horror game where one AI tells you the truth and another tries to keep you sane.

## Tools

| Repo | What It Is For |
|---|---|
| [arc-9](https://github.com/shihchengwei-lab/arc-9) | A manually invoked Codex review skill that traces causes and proposes concrete changes from requirements and evidence. |
| [Masters’ Nudge](https://github.com/shihchengwei-lab/masters-nudge) | Short structural feedback while a coding agent works, with published comparisons of results and costs. |
| [project-6s](https://github.com/shihchengwei-lab/project-6s) | A Codex skill for cleaning up outdated docs, duplicate artifacts, and stale tests. |

## Current Shape

Games are where this started. The tools grew out of problems I kept running
into while working with coding agents.

Sometimes I end up building a tool for the agent that was supposed to be
building the game.

The thing can exist and still need to be smaller, clearer, and better.

## How I Work

I draw on basic ideas from industrial safety: designing hazards out,
interlocks, and pointing and calling. They shape the questions I ask
when working with coding agents.

The questions I keep coming back to:

1. Do we need this?
2. Can we change the design so this special case is no longer needed?
3. Is this bearing weight, or is it just packaging?
