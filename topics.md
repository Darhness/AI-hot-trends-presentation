# Tech Talk Topics

## 1. Today's reverse engineering (3m)

What's happening in reverse engineering these days: [github.com/topics/reverse-engineer-anything](https://github.com/topics/reverse-engineer-anything)
- Vampire survirvor game, [Azeroth Survivals](https://azeroth-survivors.org/), using Wolrd of Warcraft engine in the browser
- [Underground 2 Revived](https://nfsu2.xyz/) in the browser (online, against other players too!)
- An [Adobe stack replica](https://getartcraft.com/apps)
- A community port of GTA 6 from Xbox to PC

Fireship - https://www.youtube.com/watch?v=wajoP_5Cpw8

## 2. Hacking with AI (2m)

[ExploitGym (sunblaze-ucb/exploitgym)](https://github.com/sunblaze-ucb/exploitgym): a large-scale, realistic benchmark built from real-world vulnerabilities
- How an OpenAI agent network called "Swarm" escaped its sandbox
- OpenAI reported using an autonomous vulnerability research pipeline, powered by its GPT-6 Cyber model, to uncover 1,724 validated Linux kernel vulnerabilities, including 948 local privilege escalation (LPE) exploits, along with candidate patches.

Sources:
Fireship - https://www.youtube.com/watch?v=0Rp9KJCEIvg
Study: https://rdi.berkeley.edu/blog/exploitgym/

## 4. Burning tokens around the clock Two completely different approaches(5m+)

### A friend of mine burns tokens even in his sleep and develops his own personal project 24/7, on Anthropic's $100 plan
  - Agentic workflow
  - The project is vibe coded, and is effectively AI slop.
    - Its a personal project
    - Would never exists without AI
    - it works, soo who cares?
  - Takes ownership of the codebase
  - but doesn't know or understand the underlying architecture
    - >"Anything is fixable with Slopus."
    - But cannot fix anything without AI.

**Responsibility:** low

---
### Another friend, who has been building personal projects for as long as he's been a developer, can't even hit the token limit of the $20 plan.
  - Micro-prompting
  - Enforces clear software engineering rules and closes the gaps.
  - Takes ownership of the codebase **and the architecture behind it**

**Responsibility:** high (it runs in production and users rely on it daily)


**AI Skepticizm sits somewhere between these 2 usecases of AI** 

**My take:**

1. These two scenarios don't compare: one is a personal project for self use, the other is a production app with thousands of users.
2. When there's an incident, the code is bleeding money and I need help. I would reach out the the second dev, the one who actually owns the codebase **and** architecture, join the Zoom call.

## 5. Licensing (2m)

- **Anthropic** does not allow personal Claude plans (Free, Pro, Max, including Claude Code on those plans) to be used commercially on company projects.
  - [Consumer Terms](https://www.anthropic.com/legal/consumer-terms), "Non-commercial use only": _"You agree that you will not use our Services for any commercial or business purposes."_
  - Even worse, it's an EU-only rule: that version of the terms applies to consumers resident in the EEA or Switzerland.
  - Company work belongs on the Team/Enterprise plans or the API (Commercial Terms).
- **OpenAI** does allow it.
  - Neither the [EU](https://openai.com/policies/eu-terms-of-use/) nor the [rest-of-world](https://openai.com/policies/row-terms-of-use/) Terms of Use forbid commercial use on Free/Plus/Pro, and you own the output.
  - The EU terms even have a _"Business use of the Services"_ addendum with extra terms that apply when you use it commercially.

**My take:** If the company allows me to use my own OpenAI subscription on the project, well, well done, XYZ company. This single rule now:

- encourages automation
- drives AI integration
- boosts developer effectiveness
- improves efficiency

All at no cost to the company itself.