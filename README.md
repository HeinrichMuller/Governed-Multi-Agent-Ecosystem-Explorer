# Governed, Collaborative Multi Agent Ecosystem Explorer

Companion to the LinkedIn article "The Future of Agentic AI: Governed, Collaborative Multi Agent Ecosystems" and to the earlier [Agentic AI Architecture Explainer](https://heinrichmuller.github.io/Agentic-AI-Architecture-Explainer/).

**Open the interactive explorer: [heinrichmuller.github.io/Governed-Multi-Agent-Ecosystem-Explorer](https://heinrichmuller.github.io/Governed-Multi-Agent-Ecosystem-Explorer/)**

## What it is
One self-contained static page, `index.html`, with inline CSS, inline JS and inline SVG. It has no external CDNs or assets, so it works on GitHub Pages as is and is published at the link above.

## Views (hash routes)
- `#/` Overview: the network diagram (layout and wording match ecosystem-diagram-v2.png). Every block is clickable and keyboard accessible.
- `#/block/<id>` for 1, 2, 3A, 3B, 3C, 4, 5, 6, 7 and L (feedback loop). Each page has its own diagram, explanation, design rules, a risks table and previous / next links.
- `#/example` Play the example: 10 animated steps from one question to an approved brief shared with a colleague's agent.
- `#/collab` Three levels of collaboration, each with a diagram.
- `#/history` How we got here: nine stages and the loops each one uses.
- `#/standards` Open standards: MCP, A2A, Agent Skills.

## Sources
All figures come from the research briefing "The evolution of AI agents" (Nov 2026) and the sources it names. Each figure carries a yellow Source tag.

## Look
Dark navy glass theme matching the approved v2 diagram (ecosystem-diagram-v2.png). The overview is that network view rebuilt as interactive inline SVG: numbered elements, each person, the learning loop and the governance ring open pages; the handoff opens Collaboration, the MCP/A2A chips open Open standards, and the outcome strip opens the example. Pulses move along the connectors and the hub glows; both stop under prefers-reduced-motion.

## Editing
Rebuild with `python3 src/build.py`. It runs `src/build_ov.py` (reuses the helpers and icons from the v2 diagram's `v2/build_v2.py`, read only) and joins `src/part1.html`, `src/part2.js`, `src/part3.js` and `src/part4.js` into `index.html`.
QA: `python3 src/qa_run.py` (Playwright with /usr/bin/google-chrome) writes screenshots to `qa/` and prints the click test results.
