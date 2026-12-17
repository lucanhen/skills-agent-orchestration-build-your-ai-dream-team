# Agent team

I’m using GitHub Copilot CLI in a Codespace to orchestrate the work on Mona’s Project Pulse dashboard.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Coordinates the specialists, assigns scoped phases, and integrates and verifies their work. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repository and produces an implementation plan, including file assignments, dependencies, risks, and validation expectations. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements assigned code and validates changes; handles runnable-app support when assigned. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Shapes the dashboard’s UI/UX, accessibility, responsive layout, and visual design. | `.github/agents/designer.agent.md` |
