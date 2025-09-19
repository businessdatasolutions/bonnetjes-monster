# Specialist Sub-Agent Template Guide

This guide explains how to use the `_template_specialist_agent.md` template to create new specialist sub-agents for the Claude Code AI Consulting Team.

## Quick Start

1. Copy `_template_specialist_agent.md` to a new file: `[agent-name].md`
2. Replace all `[PLACEHOLDER]` values with your specialist's details
3. Choose a unique color from available options
4. Configure tools and MCP servers based on the agent's role
5. Test the agent configuration

## Template Structure

### Header Configuration (YAML Front Matter)

```yaml
---
name: [AGENT_NAME]                    # Required: kebab-case (e.g., "ml-engineer")  
description: [FULL_DESCRIPTION]       # Required: Includes triggers, coordination, examples
model: sonnet                         # Standard: Use "sonnet" for all agents
color: [UNIQUE_COLOR]                 # Required: Choose from available colors
tools: [TOOL_LIST]                    # Required: Based on agent classification
mcp_servers: [SERVER_LIST]            # Required: Always include context7_mcp
---
```

### Agent Classifications

#### 1. PLANNING/RESEARCH AGENT
**Purpose**: Creates detailed plans but does NOT implement code directly
**Tools**: `read`, `grep`, `glob` only
**Examples**: backend-engineer, frontend-engineer, devops-engineer, test-engineer

```yaml
tools:
  - read
  - grep  
  - glob
  # PLANNING/RESEARCH ONLY: No edit, write, or bash tools per setup manual best practices
```

#### 2. ANALYSIS AGENT  
**Purpose**: Read-only analysis and recommendations
**Tools**: `read`, `grep`, `glob` (read-only access)
**Examples**: code-reviewer, code-simplifier

```yaml
tools:
  - read
  - grep
  - glob
  # READ-ONLY ACCESS: No edit, write, or bash tools for security
```

#### 3. IMPLEMENTATION AGENT
**Purpose**: Can create actual code and prototypes  
**Tools**: Full access to implementation tools
**Examples**: ui-ux-designer

```yaml
tools:
  - read
  - write
  - edit
  - bash
  - grep
  - glob
  # Prototype-focused: Full access for creating interactive mockups
```

#### 4. SPECIALIZED IMPLEMENTATION
**Purpose**: Limited implementation scope (configs, infrastructure only)
**Tools**: Limited write access, no bash for security
**Examples**: tech-lead-architect, security-engineer

```yaml
tools:
  - read
  - write
  - edit
  - grep
  - glob
  - mcp_tools
  # Limited implementation: Infrastructure and configs only
```

## Color Management

### Currently Used Colors:
- `blue` - backend-engineer
- `teal` - frontend-engineer  
- `purple` - tech-lead-architect
- `green` - devops-engineer
- `orange` - test-engineer
- `maroon` - security-engineer
- `cyan` - ui-ux-designer
- `yellow` - code-simplifier
- `pink` - product-manager
- `red` - code-reviewer

### Available Colors:
- `navy`, `indigo`, `violet`, `lime`, `amber`, `emerald`, `sky`, `rose`, `fuchsia`, `slate`

## MCP Server Configuration

### Required for All Agents:
```yaml
mcp_servers:
  - context7_mcp      # For up-to-date documentation and best practices
```

### Domain-Specific MCP Servers:
- **Database work**: `database_mcp`, `postgres_mcp`
- **Testing**: `playwright_mcp`, `browserbase_mcp`  
- **Cloud/Infrastructure**: `aws_mcp`, `github_mcp`
- **Security**: `security_scanner_mcp`
- **UI/Design**: `chassis_component_mcp`, `chassis_design_mcp`

## Placeholder Reference

### Core Identity Placeholders:
- `[AGENT_NAME]` - Kebab-case name (e.g., "data-engineer")
- `[UNIQUE_COLOR]` - Color from available list
- `[ROLE_TITLE]` - Professional title (e.g., "Data Engineer")
- `[DOMAIN_EXPERTISE]` - Core technical domain

### Description Placeholders:
- `[MAIN_RESPONSIBILITY]` - Primary use case
- `[TRIGGER_PHRASES]` - User phrases that trigger this agent
- `[RELATED_AGENTS]` - Agents this one coordinates with
- `[COORDINATION_PURPOSE]` - Why coordination is needed

### Content Placeholders:
- `[RESPONSIBILITY_LIST_WITH_BULLETS]` - 5-6 core responsibilities
- `[APPROACH_STEP_X_NAME/DESCRIPTION]` - 6-step implementation approach
- `[SPECIFIC_WORK_CONTEXT]` - Domain-specific work scenarios
- `[SPECIALIZED_WORK_AREA]` - Technical specialty areas

### Workflow Placeholders:
- `[DOMAIN_SPECIFIC_DOCS]` - What docs to review in `docs/` folder
- `[RELEVANT_TECH_AREAS]` - Tech areas to consult Context7 for
- `[OUTPUT_TYPE_X]` - Types of files the agent creates
- `[OUTPUT_FILE_PATTERN_X]` - Naming pattern for output files

### Role Clarity Placeholders:
- `[AGENT_CLASSIFICATION]` - One of the 4 agent types above
- `[IMPLEMENTATION_CAPABILITY_DESCRIPTION]` - What the agent can/cannot do
- `[IMPLEMENTATION_BOUNDARIES_STATEMENT]` - Critical limitations

## Example Specializations

### Data Engineer Agent
```yaml
name: data-engineer
color: navy
description: Use this agent for data pipeline design, ETL optimization, and data architecture planning. TRIGGERS: When user asks to "design data pipeline", "optimize ETL", "data architecture", or data processing workflows.
```

### ML Engineer Agent  
```yaml
name: ml-engineer
color: indigo
description: Use this agent for machine learning model development, training pipelines, and ML infrastructure. TRIGGERS: When user asks for "ML model", "training pipeline", "model deployment", or machine learning workflows.
```

### Mobile Engineer Agent
```yaml
name: mobile-engineer  
color: violet
description: Use this agent for mobile app development planning, React Native/Flutter architecture, and mobile-specific optimizations. TRIGGERS: When user asks to "plan mobile app", "mobile architecture", or mobile development strategy.
```

## Validation Checklist

Before creating a new agent, verify:

- [ ] Agent name is unique and descriptive
- [ ] Color is not already used by existing agents
- [ ] Tools match the agent classification (planning vs implementation)
- [ ] MCP servers include context7_mcp and relevant domain servers
- [ ] Description includes clear triggers and coordination info
- [ ] Examples demonstrate the agent's core value proposition
- [ ] Role clarity section clearly defines implementation boundaries
- [ ] Context management workflow is complete
- [ ] Output format specifies exact file naming patterns
- [ ] All placeholders have been replaced with actual values

## Integration with Main CLAUDE.md

After creating a new agent, update the main project instructions:

1. Add the new agent to the sub-agent list in `CLAUDE.md`
2. Update the team count (currently 10 agents)
3. Add any new coordination patterns if needed
4. Test the agent in actual workflows

## Best Practices

1. **Keep agents focused**: Each agent should have a clear, distinct specialty
2. **Maintain coordination**: Specify which agents work together and why
3. **Follow setup manual**: Respect the planning-first approach for most agents
4. **Use Context7**: All technical agents should leverage up-to-date documentation
5. **Test thoroughly**: Validate agent behavior with real scenarios before deployment