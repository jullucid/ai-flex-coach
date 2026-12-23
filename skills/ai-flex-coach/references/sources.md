# Reading sources

Starting points, checked on 2026-12-23 unless marked. On each run, **search for something newer and better for the exact gap**, open it, and compare it with what's here. Recommend one or two readings per step, and point to a section.

Prefer, in order: current official documentation, engineering posts by people who run the system, courses with exercises, independent research. Avoid vendor listicles and anything without a date.

| Gap | Source | Published | Good for |
|---|---|---|---|
| Agents vs workflows | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), Anthropic | Dec 2024 | Simple patterns first. Its tooling notes are outdated. |
| Context | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents), Anthropic | Sep 2025 | What to load, when, and long tasks |
| Memory | [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), Anthropic | Nov 2026 | How notes let an assistant improve between sessions, and how bad notes get corrected |
| Evals, first read | [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), Anthropic | Jan 2026 | Tasks, trials, graders, starting small |
| Evals, in practice | [AI Evals: Everything You Need to Know](https://hamel.dev/blog/posts/evals-faq/), Hamel Husain | Sep 2026 | Error analysis, pass/fail checks, checking the judge |
| Skills | [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices), Anthropic docs | Living page | Descriptions, structure, testing |
| Skills across tools | [Agent Skills](https://agentskills.io) and [Build skills](https://learn.chatgpt.com/docs/build-skills), OpenAI docs | Living pages | The shared format and Codex specifics |
| Claude Code | [Best practices](https://code.claude.com/docs/en/best-practices) and [features overview](https://code.claude.com/docs/en/features-overview) | Living pages | Choosing between instructions, skills, hooks and subagents |
| Codex and OpenAI API | [Builders training](https://developers.openai.com/training/roles/builders), OpenAI | Living page | Timed modules on Codex, agents and evals |
| Several agents | [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), Anthropic | Jun 2025 | Delegation prompts and token cost |
| Several agents, the counter-case | [Single vs multi-agent at equal budgets](https://arxiv.org/abs/2604.02460), Tran and Kiela | Apr 2026 | Why one agent often suffices. Tested on multi-hop reasoning only. |
| Long-running work | [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), Anthropic | Nov 2025 | Progress notes, testable increments |
| Tools and APIs | [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents), Anthropic | Sep 2025 | Designing and testing tools |
| Hooks | [Claude Code hooks guide](https://code.claude.com/docs/en/hooks-guide) and [Codex hooks](https://learn.chatgpt.com/docs/hooks) | Living pages | What each can and can't enforce |
| Agent security, first read | [The lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), Simon Willison | Jun 2025 | The one risk to understand first |
| Agent security, checklist | [OWASP GenAI Security Project](https://genai.owasp.org/) | Living page | Links to the agentic top 10 |
| Running a business with agents | [Project Vend, phase two](https://www.anthropic.com/research/project-vend-2), Anthropic | Dec 2025 | Why procedures helped more than an AI boss |
| AI content disclosure in the EU | [Guide to Article 50](https://artificialintelligenceact.eu/transparency-rules-article-50/), Future of Life Institute | May 2026 | Plain summary. Not the official text, and written before the final amendments. |
| What AI can really do | [METR](https://metr.org), [Epoch AI](https://epoch.ai/benchmarks), [Remote Labor Index](https://safe.ai/blog/significant-increase-in-digital-labor-automation) | Living, living, Jul 2026 | Evidence against hype, with stated limits |

**Courses.** [Claude Academy](https://academy.claude.com/) includes [AI Fluency for small businesses](https://academy.claude.com/courses/ai-fluency-for-small-businesses) (8 lessons, 3.5 hours, listing opened 2026-12-23), also useful to anyone who teaches business owners. Google and Kaggle offer a self-paced [5-day agents course](https://www.kaggle.com/learn-guide/5-day-agents-vibecoding). The Kaggle course page was not opened on that date, so check contents and length first.
