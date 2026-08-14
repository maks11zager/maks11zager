## Maks

I build internal tools and automation for a small marketing agency, and I ship them to production
rather than to a demo folder. Most of my work is the unglamorous half of AI products: getting real
business data in, keeping it correct, and making the result something a non technical colleague
opens every morning without asking me for help.

**What that looks like in practice**

- Around a dozen live applications on two Hetzner servers, deployed through Dokploy
- Next.js and Node on the front, Python for data pipelines, Postgres with real migrations
- Claude Agent SDK apps, plus integrations with accounting, project management and ads APIs
- Background workers, scheduled jobs, and validated golden tests where correctness actually matters

**How I work**

I care more about verification than about output volume. Most of the repositories here exist because
a tool told me something was fine and it was not: a deploy that reported success but never went
live, a string that was in the HTML but invisible to visitors, a video shot that looked cinematic and
turned out to be the most static frame in the film. Each of those cost me an hour, so each of them
became a script that measures instead of assuming.

That is also why the tools below are small. They do one check, they print a number, and the number
is either good enough to act on or it is not.

### Tools here

| Repo | What it does |
|---|---|
| [visible-check](https://github.com/maks11zager/visible-check) | Answers whether a string is genuinely visible to a visitor, via CDP and computed styles, instead of trusting a grep over HTML |
| [video-shot-picker](https://github.com/maks11zager/video-shot-picker) | Ranks a video's shots by measured motion, so a background clip is chosen with a number rather than by eye |
| [audit-claude](https://github.com/maks11zager/audit-claude) | Mines my own Claude Code session transcripts to find where my setup repeatedly wastes time, then reports it with evidence |
| [claude-verifier](https://github.com/maks11zager/claude-verifier) | A read only subagent whose only job is to try to disprove the claim that a change is live |

### Currently learning

Moving my day to day further toward engineering: better test discipline on data pipelines, and
getting more comfortable reading other people's systems before changing them.


