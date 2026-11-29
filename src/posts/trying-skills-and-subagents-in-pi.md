---
title: "Trying Skills and Subagents in Pi"
subtitle: "Reviewing my saved chats and trying a subagent"
date: 2026-11-29
language: English
tags: [pi, skills, agents]
---

I’m shifting from collecting Pi skills to keeping a small toolkit I use deliberately. I keep the skills I’m still trying out in a separate folder.

I’d already been starting subagents by hand in tmux or opening a separate chat for a task. With Mario Zechner’s project, I can now launch and manage them from my main Pi session.

I spent a few hours playing with Pi. I started with one question: which of my skills do I actually use? Instead of guessing, I checked my saved chats.

I removed the skills I wasn’t using and made the rest manual-only. I wanted to be the one deciding when to use a skill.

I also tested pointing Pi at a whole skills folder. I thought I had to add the skills one by one, but `pi --skill` takes a folder too.

Then I started a subagent with GPT-5.6 Sol and medium thinking. I first asked it to just say hello, then left it running so I could give it another task.

## Links

- [Mario Zechner’s write-up on Pi](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)
- [Mario Zechner’s Pi Subagent repository](https://github.com/badlogic/pi-subagent)
- [Pi CLI reference for `--skill`](https://docs.pi.dev/latest/cli)
