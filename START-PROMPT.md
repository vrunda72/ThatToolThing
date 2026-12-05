# How to start

1. Install Claude Code (see Anthropic's Claude Code docs), then:
   ```
   mkdir thattoolthing && cd thattoolthing
   ```
2. Copy `CLAUDE.md` and `prototype-reference.html` into that folder.
3. Start Claude Code in the folder and paste this:

---
Read CLAUDE.md and prototype-reference.html. Build the ThatToolThing project exactly as described. Work in this order, committing after each step:
1. Scaffold Next.js + TypeScript + Tailwind, config, tool registry, ToolShell and shared components, home, tools directory, about.
2. Port the Image tools and PDF tools with unit tests for the pure logic.
3. Port Text, Everyday and the Citation generator with unit tests.
4. Port the Plagiarism checker (phase 1 only).
5. Add the AI route and the three AI tools. Ask me for ANTHROPIC_API_KEY when you reach this step and do not guess it.
6. Add Playwright smoke tests, run the full build and tests, and give me a list of anything you could not verify.
Ask me before adding any dependency beyond those in CLAUDE.md, and before starting plagiarism phase 2.
---

You will need to provide: an Anthropic API key (for the AI tools), a domain and hosting when you deploy, real contact and legal text, and a decision on whether to add paid web plagiarism matching.
