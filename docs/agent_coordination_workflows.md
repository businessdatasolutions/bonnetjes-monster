# Agent Coordination Workflows

This document outlines the structured workflows for coordinating between specialized sub-agents in our Claude Code professional setup.

## Primary Development Workflow

### Phase 1: Product Planning
1. **Product Manager** - Creates PRD based on user requirements
   - Triggers: User requests new feature or enhancement
   - Outputs: `tasks/prd-[feature-name].md`
   - Coordinates with: ui-ux-designer for UX requirements

### Phase 2: Technical Design
2. **Tech Lead Architect** - Creates technical implementation plan
   - Triggers: PRD is completed and approved
   - Inputs: PRD document from product-manager
   - Outputs: `docs/technical_design_[feature-name].md`
   - Coordinates with: security-engineer, devops-engineer, backend-engineer, frontend-engineer

### Phase 3: Task Generation
3. **Tech Lead Architect** - Breaks down technical design into tasks
   - Inputs: Technical design document
   - Outputs: `tasks/tasks-[feature-name].md`
   - Process: Uses `generate-tasks.md` rule from tasks folder

### Phase 4: Specialist Planning
4. **Planning Agents** (backend-engineer, frontend-engineer, devops-engineer, test-engineer)
   - Create detailed implementation plans based on technical design
   - Each agent saves comprehensive plans to `docs/` folder
   - Coordinates through shared context and documentation
   - **DO NOT implement code directly** - create plans only

### Phase 5: Main Agent Implementation
5. **Main Claude Code Agent**
   - Reviews all specialist plans and technical design
   - Implements all code based on expert recommendations
   - Maintains full context for debugging and coordination
   - Handles integration between different components

### Phase 6: Quality Assurance
6. **Test Engineer** - Analyzes implemented code and creates test strategies
7. **Code Reviewer** - Performs comprehensive code review (read-only)
8. **Security Engineer** - Conducts security analysis and threat assessment
   - All provide feedback and recommendations for main agent to address

## Specialized Workflows

### UI/UX Development Workflow
1. **UI/UX Designer** - Creates interactive prototypes
2. **Frontend Engineer** - Implements production UI components
3. **Test Engineer** - Creates UI/UX automated tests

### Infrastructure Workflow
1. **DevOps Engineer** - Sets up infrastructure and deployment
2. **Security Engineer** - Reviews infrastructure security
3. **Backend Engineer** - Integrates with infrastructure APIs

### Code Quality Improvement Workflow
1. **Code Reviewer** - Identifies areas for improvement
2. **Code Simplifier** - Implements refactoring and optimizations
3. **Test Engineer** - Updates tests for refactored code

## Agent Role Matrix

| Agent Type | Role | Tools | Primary Output | Coordinates With |
|------------|------|-------|----------------|------------------|
| Product Manager | Planning Only | read, write, grep | PRDs, Strategy docs | ui-ux-designer, tech-lead-architect |
| Tech Lead Architect | Senior Planning + Infrastructure | All tools | Technical designs, Architecture | All agents |
| Frontend Engineer | **Planning Only** | read, grep, glob | Frontend plans, UI architecture | ui-ux-designer, backend-engineer |
| Backend Engineer | **Planning Only** | read, grep, glob | Backend plans, API designs | frontend-engineer, security-engineer |
| DevOps Engineer | **Planning Only** | read, grep, glob | Infrastructure plans, CI/CD strategy | All planning agents |
| Security Engineer | Analysis + Limited Config | Limited access | Security reports, Threat models | All agents |
| Test Engineer | **Planning Only** | read, grep, glob | Test plans, QA strategies | All planning agents |
| Code Reviewer | Analysis Only | Read-only tools | Review reports, Quality feedback | All agents |
| UI/UX Designer | Prototyping Only | All tools + Chassis MCP | Interactive prototypes | frontend-engineer, product-manager |
| Code Simplifier | **Analysis Only** | read, grep, glob | Refactoring plans, Quality analysis | code-reviewer, main agent |

## Context Management Rules

### Central Context File (`docs/context_session.md`)
- **Purpose**: Single source of truth for current project state
- **Updated by**: All agents after completing their work
- **Read by**: All agents before starting any work

### Agent-Specific Documentation
- Each agent saves detailed work products to `docs/[agent-type]_[work-type].md`
- Examples: `docs/frontend_implementation_plan.md`, `docs/security_assessment_auth.md`

### Task Execution Tracking
- Use `tasks/tasks-[feature-name].md` for step-by-step tracking
- Mark tasks complete as they're finished
- Update context file with overall progress

## Orchestration Best Practices

1. **Always start with product-manager** for new features
2. **Use tech-lead-architect** for complex technical decisions
3. **Coordinate security-engineer early** in the planning phase
4. **Run code-reviewer as final quality gate** before deployment
5. **Update central context file** after every significant change
6. **Use specific trigger words** in descriptions for proper agent selection
7. **Follow the read-first principle** - all agents check context before starting

This structured approach ensures systematic development while maintaining the benefits of specialized AI expertise at each stage.