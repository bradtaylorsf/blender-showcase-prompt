# One prompt, ten Blender films

This is the prompt from the video. You hand it to Claude Code and go to bed. A crew of AI agents builds ten short films in Blender by writing code, and a second set of agents reviews every film and sends it back until it passes or the night runs out.

The whole thing is one file: [PROMPT.md](PROMPT.md).

## What you need

- **Blender.** It's free: https://www.blender.org/download/ (on a Mac the prompt installs it for you if it's missing).
- **Claude Code.** That's Claude running in your terminal: https://claude.com/claude-code
- **A computer you can leave running overnight.** I've only run it on one laptop, a MacBook Pro with the M5 Max chip.

## Run it

1. Make an empty folder and save `PROMPT.md` in it.
2. Open a terminal in that folder and start Claude Code:

   ```
   claude --effort ultracode
   ```

3. Then type:

   ```
   ultracode: read PROMPT.md and run it exactly as written
   ```

The prompt assumes you're asleep. It tells Claude not to stop and ask questions. When it has to choose, it decides, writes one line in a file called `DECISIONS.md`, and keeps going.

## Before you press enter

Look at the block called **Settings** near the top of the file. That's where the hours (`WALL_CLOCK_CAP_HOURS`, 12), the render minutes per film (`PREVIEW_MIN_PER_VIDEO` and `FINAL_MIN_PER_VIDEO`, 30 and 60) and the number of agents are set. You can change every one of them.

It is a big run. I ran this on a Claude Ultra plan and it used about a quarter of my weekly usage.

## What you'll get

Ten films, 12 to 20 seconds each, at 1080p with no sound, plus a `REPORT.md` with every film's scores.

This is the first night's prompt, so the first night is what you'll get. On my first night the reviewers failed all ten films, and each one shipped with the label "best effort". The films in the video also had a second night, with my notes on how the crew should work.

## Make your own films

The ten films are ten descriptions in plain English at the bottom of the file, sections V01 to V10. Swap in your own.
