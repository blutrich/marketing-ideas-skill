# Marketing Ideas Skill for Claude Code

An interactive marketing brainstorm partner with **77 proven tactics** for Claude Code. Analyzes your content and suggests specific, actionable marketing ideas.

> "Every tactic here has one thing in common: AI can't do any of them."

## Installation

```bash
# Clone to your Claude Code skills folder
git clone https://github.com/YOUR_USERNAME/marketing-ideas-skill.git ~/.claude/skills/marketing-ideas
```

Or manually copy the files to `~/.claude/skills/marketing-ideas/`

## Usage

In Claude Code, run:
```
/marketing-ideas
```

The skill will:
1. Ask what content you want to amplify
2. Ask your primary goal (leads, buzz, sharing, etc.)
3. Analyze your content and match it to relevant tactics
4. Output 3-5 specific, actionable suggestions tailored to YOUR content

## What's Included

| File | Contents |
|------|----------|
| `SKILL.md` | Main skill with intake flow and brainstorming logic |
| `playbook.md` | 77 tactics organized by goal |
| `linkedin-playbook.md` | LinkedIn mastery: One Big Idea, employee advocacy, founder marketing |
| `idea-framework.md` | I.D.E.A. framework (Identify → Decode → Extract → Apply) + ICE scoring |
| `product-hunt-playbook.md` | 8-week Product Hunt dominance protocol |
| `guerrilla-playbook.md` | Pattern interrupts, event hijacking, Moonshot philosophy |

## Tactics Categories

### Original 37 Tactics
- **Leads & Conversions** - Friction reducers, curiosity gaps, calculators
- **Buzz & Virality** - Newsjacking, impossible features, accidental emails
- **Customer Sharing** - Make customers look good, visible labor
- **Competitive** - Google dorking, ad library spying, category creation
- **Retention** - Surprise upgrades, milestone gifts, community loops
- **Events** - Booth hacks, event hijacking, counter-conferences
- **Future-Proofing** - AI-proof channels, owned audiences

### Marketing Moonshots (Tom Orbach)
- **Cold Outreach** - Baby Reindeer emails, brute-force gifting
- **Psych Hacks** - Chicken game, visible labor, hidden coupons
- **Viral Stunts** - Phone hotlines, mini-games, word of sight
- **LinkedIn Mastery** - One Big Idea, praise-led marketing, screenshot marketing
- **Product Hunt** - 8-week DM protocol, reciprocity trap
- **Guerrilla Tactics** - Email to billboard, event hijacking
- **Reddit Marketing** - The loophole, native ad formats (TIFU/AITAH)
- **Crisis Response** - Communication template, competitor crisis hero

## Example Interaction

```
User: /marketing-ideas

Claude: "What content do you want to amplify?"

User: "We just launched AI-powered meeting transcription"

Claude: "What's your primary goal?"
> Buzz without paid ads

Claude outputs:
🎸 Create phone hotlines people can call
Set up a demo line where people call in, say "transcribe this,"
and get their words transcribed in real-time...

🧸 Build "the world's first meeting transcriber for [niche]"
Create absurdly specific landing pages...
```

## Philosophy

This skill emphasizes tactics that:
- Require human creativity and judgment
- Need physical presence or real relationships
- Create pattern interrupts that feel authentic
- Can be executed in 24 hours
- Have asymmetric ROI (small effort, big impact)

## Sources

- Original marketing playbook (37 tactics)
- *Marketing Moonshots* by Tom Orbach
- Ongoing additions from Tom's newsletter

## Contributing

PRs welcome! Add new tactics following the format in `playbook.md`:

```markdown
### [Number]. [Tactic Name]
**One-liner:** [Quick summary]
**How it works:** [Detailed explanation]
**Examples:** [Real companies]
**Best for:** [Content types]
**Psychology:** [Why it works]
```

## License

MIT - Use freely, credit appreciated.

---

Built for [Claude Code](https://claude.ai/claude-code) by the community.
