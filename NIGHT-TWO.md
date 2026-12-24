# Night two: what the crew was told

`PROMPT.md` is the first night's prompt, unchanged. On that first night all ten films shipped and none of them passed. I sent the same project back in for a second night with the notes below. After that second night one film passed (the day at the lake) and nine were still labelled best effort.

These are the notes as the crew got them. I cut only the lines that made sense on my machine that night: file paths, clock times and the order of the render queue.

## The six notes to every director

**Why the films failed:** hero objects that still look computer-made, and camera or animation moves nobody could judge from stills. So:

1. **Materials before movement.** The hero object of each shot must pass as real (or, in a stylised film, as a finished animated feature) in a 1080p close-up still before you render a final. Put it next to your honest memory of a photograph of that thing, name what gives it away, fix that, look again. If two tries at the same approach fail, change approach.
2. **Moves are approved as short clips.** Render the changed move as a low-res clip, every frame, and look at it as motion: every-frame sheets, slit-scans (a smooth move is a clean streak, a stutter is a step, a wobble is a wave, strobing is dots) and speed curves. Fix it there, where a frame costs a second.
3. **Reviewers describe problems, you choose the cure.** Old verdict files contain exact numbers and code lines as "suggested_fix": in five films, following them to the letter caused new defects. Treat them as guesses. Find the cause yourself and test.
4. **Do no harm.** A new version ships only if it beats the shipping one side by side, judged blind. Change what is wrong, leave what works, and compare your test with the shipping frame of the same number before you render.
5. **Fresh budgets.** 50 preview and 85 final minutes per film, raised from 30 and 60. One GPU is shared by ten teams, so still re-render only the frames your change touches.
6. **Bigger changes are allowed** where your task names them. The brief's beats and length stay.

## The new rule for reviewers

The first night's prompt asks reviewers to write every defect as `{id, severity, frames, region, what, likely_cause, suggested_fix}`. That was the mistake behind note 3. On the second night a defect became `{id, severity, frames, region, what, evidence}`, with this instruction:

> Describe the problem as a viewer sees it and stop there: no causes, no fixes, no numbers for the director to copy. In the first run, prescribed fixes caused new defects in five films; the director owns the cure. "evidence" = which image shows it and what to look at there.

If you run `PROMPT.md` yourself and want to skip that mistake, make that change in section 7, under **Defects**, before you start.

## Two tools the showrunner added

- A motion tool. Reviewers cannot play a film, so it turns a clip into every-frame sheets, slit-scans and speed curves they can read.
- A blind comparison tool. A judge sees the new version and the shipping version of the same frames side by side, labelled X and Y, without knowing which is which. The new one ships only if it wins.

Neither is in `PROMPT.md`. The showrunner wrote both at the start of the second night.

## The ruling on the photo test

The lake film's brief says "photoreal", and its last verdict failed it because the fresh viewer did not call its stills photographs. The showrunner overruled that and logged why:

> Only V01's brief also has a photo test, and it is met by "photo" or "not sure" on at least two of its three stills. Do not fail any other film on the photo question; report the answer in your notes.

So every photoreal film is asked "photo or CG?", but the answer is a pass condition only for the desk (V01).
