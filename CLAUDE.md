# Claude Code AI Consulting Team Instructions

## Project Overview
This is a professional Claude Code setup implementing a specialized AI consulting team. Sub-agents create detailed plans while the main agent handles all implementation, following setup manual Section 5 best practices.

## Sub-Agent Team (Planning & Research Focus)
We have 10 specialized sub-agents located in `.claude/agents/` following setup manual best practices:

### Planning/Research Agents (Create detailed plans, do NOT implement code)
- **Product Manager** - Strategic planning and PRD creation
- **Frontend Engineer** - Frontend architecture planning and UI strategy
- **Backend Engineer** - Backend architecture planning and API design
- **DevOps Engineer** - Infrastructure planning and deployment strategy
- **Test Engineer** - Testing strategy and quality assurance planning
- **Code Simplifier** - Code analysis and refactoring planning

### Analysis Agents (Read-only analysis and recommendations)
- **Code Reviewer** - Quality assurance and code review (read-only)
- **Security Engineer** - Security analysis and threat modeling (limited implementation)

### Implementation Agents (Can create actual code/prototypes)
- **Tech Lead Architect** - Senior planning with selective implementation (infrastructure only)
- **UI/UX Designer** - Interactive prototypes and design systems

## Workflow Templates
**Located in `.claude/rules/`** - Use these for structured development:
- **create-prd.md** - Product Requirements Document workflow
- **create-tdd.md** - Technical Design Document workflow  
- **generate-tasks.md** - Task breakdown from requirements
- **process-task-list.md** - Task execution methodology

## Essential Workflow Rules
1. **Start with Product Manager** for new features (create PRD)
2. **Use Tech Lead Architect** for technical design and architecture
3. **Get specialist plans** before main implementation (frontend, backend, devops, test)
4. **Main agent implements** all code based on expert plans
5. **Quality review** with code reviewer and security engineer before deployment
6. **Always update `docs/context_session.md`** for multi-agent coordination

## Team Best Practices (Planning-First Approach)
- **Planning-First Workflow**: Sub-agents create detailed plans → Main agent implements based on plans
- **No Direct Implementation**: Most sub-agents do NOT write code directly (per setup manual best practices)
- **Context Management**: Always use the central context files in `docs/` for project coordination
- **Structured Workflow**: PRD → Technical Design → Specialist Planning → Main Implementation → Review
- **Implementation Coordination**: Main agent coordinates implementation based on multiple expert plans
- **Better Debugging**: Main agent maintains full context for troubleshooting and bug fixes

## Architecture Notes
- **Setup Manual Compliance**: Follows Section 5 best practice that sub-agents should NOT implement code directly
- **Planning Focus**: Most agents create comprehensive plans for main agent implementation
- **Better Context Management**: Main agent retains full context for debugging and coordination
- **MCP Integration**: Research agents have access to Context 7, Playwright, and database tools for analysis
- **Color-coded agents** for easy identification in conversations
- **Tool Restrictions**: Planning agents have read-only tools, preventing direct implementation

## Known Gotchas
- **CRITICAL**: Sub-agents do NOT implement code directly - they create detailed plans for main agent
- Main agent implements all code based on specialist agent plans to maintain full context
- Always check agent color conflicts when adding new agents
- Ensure central context files are created before starting multi-agent workflows
- Code reviewer agent must remain read-only to prevent unauthorized modifications
- Planning agents should coordinate through shared documentation in `docs/` folder