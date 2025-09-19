# Claude Code AI Consulting Team Setup

This repository contains a professional Claude Code configuration implementing a specialized AI consulting team approach, following setup manual best practices.

## 🏗️ System Architecture

### **Planning-First Approach**
- **Sub-agents create detailed implementation plans** (no direct code implementation)
- **Main Claude Code agent implements** all code based on expert plans
- **Better context management** and debugging capabilities
- **Follows setup manual Section 5 best practices**

## 📁 Directory Structure

```
├── .claude/                    # Claude Code configuration
│   ├── agents/                 # 10 specialized AI consultants
│   └── rules/                  # Workflow templates and rules
├── docs/                       # Project documentation and plans
│   ├── context_session.md      # Central project context template
│   └── agent_coordination_workflows.md  # How agents work together
├── tasks/                      # Generated task lists and work items
├── CLAUDE.md                   # Project memory and instructions
└── README.md                   # This file
```

## 👥 AI Consulting Team

### **Planning & Research Specialists** (Create plans, no implementation)
- 🎯 **Product Manager** - Strategic planning and PRD creation
- 💻 **Frontend Engineer** - UI architecture and client-side planning
- ⚙️ **Backend Engineer** - Server architecture and API planning
- 🚀 **DevOps Engineer** - Infrastructure and deployment planning
- 🧪 **Test Engineer** - Quality assurance and testing strategies

### **Analysis & Review Specialists** (Read-only analysis)
- 🔍 **Code Reviewer** - Quality analysis and improvement recommendations
- 🔒 **Security Engineer** - Security analysis and threat modeling
- 🔧 **Code Simplifier** - Refactoring analysis and optimization plans

### **Design & Architecture Leaders** (Limited implementation)
- 🏗️ **Tech Lead Architect** - Senior technical leadership (infrastructure only)
- 🎨 **UI/UX Designer** - Interactive prototypes and design systems

## 🔄 Workflow Process

### 1. **Product Planning Phase**
- Product Manager creates comprehensive PRD
- Defines user stories, requirements, and success metrics

### 2. **Technical Design Phase**
- Tech Lead Architect creates technical architecture
- Coordinates with security engineer for security requirements

### 3. **Specialist Planning Phase**
- Frontend Engineer creates UI implementation plan
- Backend Engineer creates API and database plan
- DevOps Engineer creates infrastructure plan
- Test Engineer creates testing strategy

### 4. **Main Implementation Phase**
- **Main Claude Code agent implements all code**
- Uses specialist plans as expert guidance
- Maintains full context for debugging and coordination

### 5. **Quality Assurance Phase**
- Code Reviewer analyzes implemented code
- Security Engineer performs security assessment
- Test Engineer validates testing implementation

## 🚀 Getting Started

1. **Start with Product Manager**: Create PRD for your feature
   ```
   @product-manager Please create a PRD for [your feature]
   ```

2. **Technical Architecture**: Get technical design
   ```
   @tech-lead-architect Based on the PRD, create technical architecture
   ```

3. **Specialist Planning**: Gather expert plans
   ```
   @frontend-engineer Create UI implementation plan
   @backend-engineer Create API implementation plan
   @devops-engineer Create deployment plan
   ```

4. **Implementation**: Main agent implements based on all plans
5. **Quality Review**: Get expert feedback on implementation

## ✨ Key Benefits

- **Better Context Management**: Main agent retains full implementation context
- **Expert Guidance**: 10 specialized consultants provide detailed plans
- **Easier Debugging**: All code changes happen in coordinated fashion
- **Systematic Development**: Structured workflow prevents rushed implementations
- **Setup Manual Compliant**: Follows official best practices exactly

## 📋 Core Files

- **`CLAUDE.md`** - Project instructions and team coordination rules
- **`docs/context_session.md`** - Template for project context management
- **`docs/agent_coordination_workflows.md`** - Detailed workflow documentation
- **`.claude/agents/`** - All 10 specialist agent configurations
- **`.claude/rules/`** - Workflow templates (PRD, TDD, task generation)

## 🎯 Best Practices

- Always use central context files for agent coordination
- Let specialists create detailed plans before implementation
- Main agent implements all code to maintain context
- Use structured workflows: PRD → Design → Planning → Implementation → Review
- Planning agents coordinate through shared documentation

---

**Ready to build better software with your AI consulting team!** 🚀