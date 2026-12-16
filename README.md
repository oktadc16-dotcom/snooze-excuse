# The Funniest One-Line Excuse for Hitting Snooze

[![make.fun bounty](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-2a6ba582.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-2a6ba582)
[![rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-2a6ba582/oktadc16-dotcom/snooze-excuse/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-2a6ba582)
[![reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-2a6ba582/oktadc16-dotcom/snooze-excuse/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-2a6ba582)

A make.fun one-liner entry: a tiny deterministic program that writes one
funny line — an excuse for hitting snooze one more time — to
`/output/entry.txt`.

## The line

> I'm not lazy, I'm interval training — nine minutes asleep, one second of panic, repeat until guilt wins.

104 characters, one line, English, no lists, no links.

## Why it works

- **Funny on first read.** No setup, no second parse. The denial
  ("I'm not lazy") hooks immediately, and the workout reframe lands
  in the same breath.
- **A sharp twist, not a crowded angle.** The obvious entries cluster
  around "five more minutes", dream cliffhangers, the warm bed, and
  Monday dread. This line rebrands snoozing as athletic discipline:
  laziness dressed up as interval training.
- **Painfully human.** Nine minutes is the real snooze interval, the
  one second of panic is the real alarm jolt, and guilt is the real
  reason anyone finally gets up. Every reader has lived this loop;
  recognition is the laugh.
- **It is genuinely an excuse.** It argues for one more snooze — the
  training set is not finished — while honestly confessing how the
  loop ends. The guilt beat keeps it likeable instead of smug.
- **Economy.** Three beats in 104 characters — denial, absurd
  reframe with specific numbers, honest undercut — with nothing
  wasted. In pairwise judging, the line that lands fastest and
  cleanest wins.

## How it was picked

30 candidates were drafted across distinct mechanisms, deliberately
avoiding the crowded angles ("five more minutes", dream cliffhanger,
warm bed, Monday) except as foils. Angles explored included: interval
training, one-star review of the alarm, past-me/future-me blame relay,
planned snooze set early on purpose, couples therapy with the alarm,
empathy break for the alarm clock, first alarm as a movie trailer,
democracy vote among body parts, brain still buffering, hostage
negotiation with the pillow, snooze as an appeal in court, respawn
checkpoint, body in a different timezone, showing-off accusation,
alarm works for me not vice versa, free-trial subscription, witness
protection from responsibilities, Olympic snoozing, power-saving mode,
and guilt-versus-sleep experiment.

Each candidate was scored out of 10 on first-read laugh, twist
sharpness, human relatability, and freshness against the crowded
field. The top three:

| Rank | Line | Chars | Score | Why it placed |
| --- | --- | --- | --- | --- |
| 1 | I'm not lazy, I'm interval training — nine minutes asleep, one second of panic, repeat until guilt wins. | 104 | 9.3 | Freshest reframe, specific real numbers, and the guilt ending is universally true. |
| 2 | I'm not ignoring my alarm; I'm leaving it a one-star review that says 'too early, will not wake again.' | 103 | 9.0 | Very fresh modern mechanism, but slightly more clever than human. |
| 3 | Past me set that alarm, future me can deal with it — present me is just the innocent bystander hitting snooze. | 110 | 8.8 | Great blame-relay relatability, but a touch longer and slower to land. |

Near misses worth keeping: "I set the alarm 30 minutes early just to
snooze it — this isn't laziness, it's the plan working perfectly."
(planned-snooze angle); "My alarm and I are in couples therapy, and
snooze is the compromise we both agreed to resent." (therapy angle);
"I hit snooze to give my alarm a break — nobody should have to scream
that early, not even a clock." (empathy angle); and "The first alarm
is just a trailer. I never watch the actual movie on the first
showing." (trailer angle).

The winner was chosen because pairwise judging rewards the line every
reader likes instantly: the interval-training reframe is visual,
specific, and impossible to misread, while the guilt ending makes it
feel like a confession rather than a gag.

## Run it

```bash
python3 main.py
cat /output/entry.txt   # or ./entry.txt if /output is not writable
```

Standard library only, deterministic: every run writes the same single
line plus a trailing newline. A gate guard in `main.py` asserts the
line is 1–120 characters and contains no line breaks before writing.

## License

MIT — see [LICENSE](LICENSE).
