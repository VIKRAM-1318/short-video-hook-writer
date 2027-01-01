# Short Video Hook Writer

## What it does

Paste one short-video idea, and get back exactly 20 hooks for the
first 3 seconds of a YouTube Short, TikTok or Instagram Reel - each
scored out of 100 and ranked, with platform variants of the winner
(what to say, on-screen text, first frame) and a 100-hook swipe file
to reuse. Hooks only: no titles, no full script. Works in any AI
tool (ChatGPT, Claude, Gemini or any other) - paste text in, get
finished hooks back.

## Who it's for

Short-form creators and small businesses who lose viewers in the
first 3 seconds. Nothing to install, no account.

- Agensi ($5): https://agensi.io/skills/short-video-hook-writer
- GitHub showcase: https://github.com/VIKRAM-1318/short-video-hook-writer
- Creator: Vikram R — https://www.agensi.io/creators/agensi-io-creators-vikram-r
- Need titles too? YouTube Title and Hook Pack. Need the full script
  after the hook? Short Video Script from One Idea.

## Before / after (real verified sample)

Before (fictional sample): topic "phone video", idea "fix blurry
phone videos with two free settings", audience "beginner creators",
proof "locking focus", payoff "sharper videos".
After (verified dry run, `sample_data/expected_output.md`): 20 hooks, winner "3 mistakes ruining your phone video." at 85/100 (SHIP), 1 SHIP / 3 STRONG TEST / 15 REWRITE / 1 DROP, 0 flags, 0 lines skipped, 0 fill-ins.
The honest finding: the plain mistake hook beat every clever line -
specificity and brevity outscored curiosity alone, and the proof
hooks ranked last because the pasted proof was short. A minimal
topic-only input still returned exactly 20 hooks with 4 fill-ins
instead of invented details. An independent validator recomputes
every hook and sub-score: 0 errors on both runs.

## What you get

The skill instructions (10-family formula taxonomy, fixed 100-point
rubric, platform rules, banned-pattern list), the 100-hook swipe
file (`templates/hook-bank.csv` - 100 templates with filled examples,
best platform, retention trigger and blank tracking columns for
views and 3-second retention), demo scripts and validator.

## How to run the demo

```bash
python3 scripts/main_pipeline.py --input sample_data/sample_input.txt --json /tmp/hooks.json
python3 scripts/validate_output.py --input sample_data/sample_input.txt --json /tmp/hooks.json
```

Python 3, standard library only. No dependencies.

## Limits

It writes and scores opening lines; it does not film, edit or post,
and a score is a filming order, not a views promise. Sample data is
fictional and labelled. Commercial-Restricted license: use it for
your own accounts, do not redistribute the package.
