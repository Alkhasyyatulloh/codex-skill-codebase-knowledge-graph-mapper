# Codebase Knowledge Graph Mapper Skill for ChatGPT/Codex

A codebase knowledge graph mapper skill for ChatGPT/Codex that maps modules, dependencies, and docs into a queryable graph plan.

This codebase knowledge graph is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: Nobody can answer 'what breaks if I change this' because codebase knowledge lives in heads.

**Platform:** for ChatGPT/Codex  
**Tier:** Overpower (Overpower)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A graph plan: node/edge types, extraction sources, key queries, and a maintenance routine tied to commits.

## Install

To install this codebase knowledge graph: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (repo structure and languages; docs and tickets available; questions the graph must answer), then ask it to run the codebase knowledge graph workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Monorepo impact questions.

Output (shortened):

> Node/edge schema, impact query examples.

See `examples.md` for three worked examples.

## Guardrails

- Graph shows structure, not truth: verify impact before refactoring.
- Exclude secrets and generated/vendored code from the graph.

## FAQ

**Is this codebase knowledge graph official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Multimodal Demo Storyboard Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-multimodal-demo-storyboard)
- [Sandbox Safety for AI Agent Code (AI Agent Skill)](https://github.com/Alkhasyyatulloh/ai-agent-skill-sandbox-agent-code-safety)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
