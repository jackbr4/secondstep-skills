# COO Decision Partner

*A Claude Skill from [The Second Step](https://yoursecondstep.com)*

Most operational decisions don't fail because the answer was hard. They fail because no one took the time to frame them, test the options and turn the choice into a plan someone owns.

**COO Decision Partner** gives you an experienced operator to think with. Bring it a scaling question, an org-design call, a founder handoff, a delivery problem or a full case study. It helps you get to a clear recommendation and a plan your team can actually run.

## What it does

- **Frames the decision.** What exactly are we deciding, and which inputs are facts versus assumptions?
- **Starts with the customer.** Every analysis begins with *"What does the customer need us to get right?"*
- **Diagnoses the real cause.** Typical causes are founder bottlenecks, capacity gaps, missing delivery process, unclear ownership and expectation gaps.
- **Gives you real options.** It sets out 2–3 options with honest trade-offs, then makes a clear recommendation and names its risks.
- **Turns it into a plan.** You get a 30/60/90-day plan with owners, goals in a simple ownership format, and a short scorecard.
- **Pressure-tests the answer.** It ends with the hardest questions your CEO or board is likely to ask.

## Two ways to use it

**Quick decision:** ask a single question and get a recommendation in a few lines.
> *"Should our first non-technical hire be ops or sales? We're 12 people and the founder still does both."*

**Full decision or case study:** paste in the situation and get the full write-up, or a slide deck if you need to present it.
> *"Here's our situation [paste]. I have two hours to prepare a recommendation for the board. Build the analysis and an 8-slide deck."*

## How to install it

**Claude (web, desktop, mobile)**
1. Download `coo-decision-partner.zip` from this repo's [Releases](../../releases), or zip the `skills/coo-decision-partner` folder yourself.
2. In Claude, go to **Settings → Capabilities → Skills** and upload it.
3. Start a new chat and describe your decision. The skill loads automatically.

**Claude Code**
```
/plugin marketplace add jackbr4/secondstep-skills
/plugin install secondstep-coo@secondstep-skills
```

## License

MIT. Free to use, adapt and share.

## How it thinks

The skill makes decisions using a small set of operating principles:
- Start with the customer.
- Plans belong to the people who deliver them.
- Make "great" concrete.
- Run governance as a rhythm, not a pile of meetings.
- Aim to make yourself unnecessary.

Its default values are customer outcomes first, ownership and accountability, and no surprises. You can edit any of this in `SKILL.md` to match how you lead.

## Good to know

- **What it runs:** nothing. This plugin contains a single skill made of written instructions. It runs no code, connects to no servers, and sends no data anywhere.

- **It won't make things up.** Unknowns are marked "to validate", and it only uses your examples when you supply them.
- **You own the decision.** Use it to think faster and more clearly, not to think for you. You should be able to defend every call without it.
- **Keep sensitive details general.** Treat what you share as you would any other AI tool, and leave out confidential names or numbers you aren't comfortable sharing.

---

*Built by Brendan at The Second Step. Questions or want help applying it to your business? Visit [yoursecondstep.com](https://yoursecondstep.com).*
