# Agent Team

Building Mona's Project Pulse dashboard with a specialized multi-agent team, orchestrated via GitHub Copilot CLI in a Codespace.

## Custom Agents

### Orchestrator
- **Model**: Claude Opus 5.5 (copilot)
- **Responsibility**: Breaks down complex requests into phases and coordinates the work of Planner, Coder, and Designer agents. Manages task sequencing, file ownership, and integration of all components.
- **Definition**: `.github/agents/orchestrator.agent.md`

### Planner
- **Model**: Claude Opus 5.5 (copilot)
- **Responsibility**: Conducts thorough codebase research and creates detailed implementation plans. Identifies dependencies, edge cases, and validates technical feasibility before development begins.
- **Definition**: `.github/agents/planner.agent.md`

### Coder
- **Model**: GPT-5.5 (copilot)
- **Responsibility**: Implements code, fixes bugs, and writes application logic. Creates support configuration (such as `.vscode/launch.json`) and validates changes within the assigned file scope.
- **Definition**: `.github/agents/coder.agent.md`

### Designer
- **Model**: Gemini 3.7 Flash (copilot)
- **Responsibility**: Creates polished UI/UX direction, visual design, and CSS styling. Ensures accessibility, responsive layout, and clear information hierarchy for the Project Pulse dashboard.
- **Definition**: `.github/agents/designer.agent.md`

## Orchestration Model

The Orchestrator coordinates work through phases:
1. Gets a plan from the Planner
2. Parses into phases with file assignments and dependencies
3. Runs tasks in parallel when file scopes do not overlap
4. Runs sequentially when work depends on earlier output or overlaps in scope
5. Verifies integration and reports final outcome

This team structure enables parallel development of independent components while maintaining code quality, consistency, and seamless integration of the final dashboard.
