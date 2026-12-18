# second-read-humanizer

A second read for your writing, the way a radiologist's second read checks a scan. A Claude skill that finds the signs of AI-generated writing in a draft and removes them. It can also review text you already have and score how machine-written it reads.

It has three modes:

- **Review**: flags each tell with a category, a severity and a suggested fix, then scores density per 100 words.
- **Rewrite**: fixes the draft, then re-checks its own rewrite.
- **Draft**: writes new text with the rules applied from the start.

It flags patterns, never authorship. People and detectors are both poor at telling AI text from human text, and second-language writers trip these markers most often.

## Install

In Claude Code:

```
/plugin marketplace add alaa-ragabhani/second-read-humanizer
```

Or download this repository and copy `skills/second-read-humanizer/` into `~/.claude/skills/`.

## Source

The catalogue follows Wikipedia's advice page [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) by WikiProject AI Cleanup, last checked against its revision of 17 December 2026. That page changes often; the dated word lists here will go stale.

Wikipedia text is licensed under CC BY-SA 4.0. This skill paraphrases and adapts it, so share it under the same licence.
