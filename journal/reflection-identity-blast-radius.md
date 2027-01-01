# Reflection: one sign-in, many doors

**Jan 1, 2027.**

## What I noticed

Setting up AWS, I realized how many services I log into with my Google account. Convenient, but it means my Google login is a single key to a lot of doors. If someone got onto one of my devices while I was signed in, or got my Google password, they wouldn't reach one service, they'd reach all of them at once, including my AWS account.

## The concept

This is **blast radius**: how much an attacker can reach from a single point of compromise. Social sign-in (signing in with Google/Apple everywhere) concentrates the blast radius into one identity. That is a real trade-off, not just a convenience:

- **Upside:** one strong, well-protected login instead of dozens of weak, reused passwords.
- **Downside:** that one login becomes a single point of failure. Compromise it, and everything downstream falls.

## What actually reduces the risk

- **MFA / 2-Step on the identity itself.** A stolen password alone then isn't enough. This is why I confirmed Google 2-Step before building anything in AWS.
- **Device security.** An unlocked, signed-in device is its own skeleton key, because the attacker skips the password entirely. Screen lock, disk encryption, and not staying signed in on shared machines all shrink that.
- **Separating the crown jewels.** The reason AWS tells you not to use the root login daily is the same idea: keep the most powerful identity out of everyday reach so a routine compromise can't touch it.

## Why it matters for the project

This is the human-scale version of the exact lesson in Project 1. Capital One fell because one compromised server had credentials that reached far more than it should have. My Google login is the same shape of risk at personal scale: one identity, too wide a reach. The fix is the same in both cases, shrink what a single compromise can touch.
