# Reflection: what AI changes about offensive skill, and what it doesn't

**Dec 31, 2026.**

## The shift

Learning SSRF, I noticed how the skill set has moved. The older model rewarded recall: you memorized the specific payloads, the exact filter bypasses, the encodings that slip past a blacklist, and you kept them in a notebook. Breadth of memorized technique was the edge.

With AI as a working partner, the bottleneck moves up a level. If I understand a vulnerability class well enough to reason about it, how it works, what trust it abuses, where the defense is weak, I can direct the generation of specific attacks instead of recalling them. The value shifts from "I remember the payload" to "I understand the system well enough to know which attack to aim and why."

## The role that rewards

This points at being the architect of an attack rather than its encyclopedia: picking the approach, judging whether an exploit actually fits the target, and reading the result. That is closer to how senior security work already operates.

## The honest caveat

Two things keep this from being a shortcut past the fundamentals:

1. **You cannot direct what you do not understand.** Asking for "a blacklist bypass" only works if I can tell a real bypass from a plausible-looking dead end, judge whether the result proves anything, and adapt when it fails. That judgment is the fundamentals, not a replacement for them.
2. **Interviews and real incidents test understanding directly.** No tool answers "why did this work" for me under questioning or at 2am during a breach. The high-level grasp has to be mine.

So the takeaway is not "memorization is dead." It is that the fundamentals are now the whole job, because the recall layer is handled. Understanding is the leverage, and it is the part worth investing in.
