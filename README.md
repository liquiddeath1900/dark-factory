# Dark Factory

Three people. Zero handwritten code. Unlimited output.

## What Is This?

This is our team's project hub for building an autonomous software development pipeline — a "dark factory" where AI agents write ALL the code, and we only write specifications and evaluate outcomes.

## Quick Start

1. Open `index.html` in your browser — that's the dashboard
2. Read `01-what-is-dark-factory.html` first to understand the concept
3. Follow `02-our-playbook.html` for what to do and when
4. Check `03-tools-and-costs.html` for setup and budget info
5. Study `04-spec-writing-guide.html` — this is the #1 skill you need
6. Review `05-revenue-opportunities.html` for how we make money

## Day 1 Setup

Each team member needs:
- A MacBook (you have this)
- Claude Code Max 5x plan ($100/mo) — sign up at claude.ai
- GitHub account (free) — github.com

Install Claude Code:
```bash
# Install Homebrew (if you don't have it)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Node.js
brew install node

# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Start your first session
claude
```

## Templates

- `templates/spec-template.md` — Use this to write your first specification
- `templates/scenario-template.md` — Use this to write behavioral test scenarios

## Team Roles

| Role | Focus | Best Fit |
|------|-------|----------|
| Spec Architect | Write what software should do | Understands customers best |
| Scenario Designer | Write tests that verify quality | Detail-oriented, QA mindset |
| Pipeline Engineer | Set up tools and automation | Most technical person |

## Key Links

- [StrongDM Attractor](https://github.com/strongdm/attractor) — The open-source dark factory blueprint
- [Dan Shapiro's Five Levels](https://www.danshapiro.com/blog/2026/01/the-five-levels-from-spicy-autocomplete-to-the-software-factory/) — The framework
- [Simon Willison on StrongDM](https://simonwillison.net/2026/Feb/7/software-factory/) — Best writeup of how it works

---

Built Feb 2026
