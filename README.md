# AI Builders Starter Kit

**Build one useful AI workflow. Check what it produces. Share what you learn.**

Three small exercises from AI Builders Hub, with copyable prompts, fictional inputs, hand-written targets and concrete checks. Start with a chat model you already use; these exercises do not require an API, MCP server or paid subscription to this community.

## Choose a first build

| Exercise | What you will make | The check that matters |
|---|---|---|
| [Meeting notes → next actions](prompts/meeting-notes.md) | Decisions, actions and open questions | Keep missing owners and dates unknown; preserve approval conditions |
| [A FAQ grounded in a source](prompts/grounded-faq.md) | Answers linked to supplied facts | Identify information the source does not provide |
| [Structured product data](prompts/structured-output.md) | A small JSON object | Check both the structure and the source of every value |

## Try it

1. Open an exercise and copy the complete prompt, including its fictional input.
2. Run it in your chosen model. Record the model/version shown by your client and the date.
3. Compare the response against the exercise's checks. A differently worded answer can still pass.
4. Change one input fact and try again. Record what changed and what failed.
5. Share your prompt, output and one check in our [Discord community](https://discord.gg/k5VyrJ5yHj). Use `#weekly-challenge` for an attempt or `#showcase` for a finished example.

You can also complete the exercise by hand. Label that result as a hand-written target.

**Validation status:** the examples here are teaching material. Their target answers were written by hand, not captured from model runs. This repository does not claim that a particular model passes these checks or that the prompts are production-ready. Treat an actual output as something to inspect.

## When your workflow needs tools

Choose a tool for a specific task. Read its current setup instructions and review the access it will receive before connecting it.

| Official resource | What to explore | A small first exercise |
|---|---|---|
| [Context7 — Upstash](https://github.com/upstash/context7) | Retrieve documentation relevant to a library and question | Look up one API for the library/version you use, then check the source documentation |
| [Playwright MCP — Microsoft](https://github.com/microsoft/playwright-mcp) | Browser automation using structured page snapshots | Inspect a local demo page and report one visible element; define the permitted actions first |
| [GitHub MCP Server — GitHub](https://github.com/github/github-mcp-server) | GitHub repository, issue and pull-request workflows | Start with read-only access and summarize a README you can verify |
| [Agent Skills standard](https://agentskills.io/home) | Package task instructions and supporting resources around a `SKILL.md` file | Inspect a skill's instructions and requirements before trying it on fictional data |

Official references checked on **1 December 2026**. Setup details and supported clients can change; follow the linked maintainers' documentation. AI Builders Hub is an independent community and is not affiliated with these projects.

## Bring one useful observation

An effective submission is small enough for someone else to reproduce:

```text
Goal:
Input (fictional or safe to share):
Prompt:
Model/version and date, or "hand-written target":
Output:
One check and its result:
One thing I would change:
```

Questions, counterexamples and improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## AI Builders Hub

Practical AI, built together. Prompts, agents, MCPs, skills and automation through small projects.

[Join Discord](https://discord.gg/k5VyrJ5yHj) · [Instagram](https://www.instagram.com/ai_builders_hub_2.0/) · [YouTube](https://www.youtube.com/@ai_builders_hub_2.0)
