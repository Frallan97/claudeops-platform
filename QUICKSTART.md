# ClaudeOps Multi-Agent Development - Quick Start

## 🚀 Getting Started

This guide will walk you through using Claude agent teams to build the ClaudeOps platform.

## 📋 Prerequisites

1. **Anthropic API Access**: You need Claude API access (Sonnet or Opus recommended)
2. **Claude Code or API**: Use either:
   - [Claude Code CLI](https://claude.com/code)
   - Anthropic API directly
   - Claude.ai with multiple chats

3. **Read the Documentation**:
   - [README.md](./README.md) - Project overview
   - [docs/AGENT_WORKFLOW.md](./docs/AGENT_WORKFLOW.md) - Complete workflow guide
   - [docs/.agents/](./docs/.agents/) - Individual agent definitions

## 🎯 How It Works

### Multi-Agent Approach

Instead of building everything yourself, you'll orchestrate specialized Claude agents:

```
You (Coordinator)
    ↓
Architect Agent → Designs system
    ↓
Backend Agent → Implements Go API
    ↓
Frontend Agent → Builds React UI
    ↓
DevOps Agent → Creates deployment configs
    ↓
QA Agent → Tests everything
    ↓
Documentation Agent → Documents it all
```

Each agent:
- Has specific expertise and responsibilities
- Receives context from previous agents
- Produces deliverables for next agents
- Works autonomously with clear goals

## 📝 Step-by-Step Guide

### Step 1: Start with Architect Agent

Open a new Claude chat and provide the system prompt:

```
I want you to act as the Architect Agent for the ClaudeOps platform.

Read your role definition here: [paste content of docs/.agents/architect-agent.md]

Context:
- Project requirements: [paste relevant parts of README.md]
- Existing infrastructure: [paste CLAUDE.md from parent directory]

Your task: Create the initial system architecture following Phase 1, Step 1.1
from the AGENT_WORKFLOW.md file.
```

**Wait for completion** and review:
- docs/ARCHITECTURE.md
- docs/ADRs/*.md
- docs/API_SPEC.md
- docs/DATABASE_SCHEMA.md

**Approve or request revisions** before proceeding.

### Step 2: Backend Agent - Setup

Once architecture is approved, start Backend Agent:

```
I want you to act as the Backend Agent for the ClaudeOps platform.

Read your role definition here: [paste content of docs/.agents/backend-agent.md]

Context:
- Architecture: [paste docs/ARCHITECTURE.md]
- API Spec: [paste docs/API_SPEC.md]
- Database Schema: [paste docs/DATABASE_SCHEMA.md]

Your task: Complete Phase 2, Step 2.1 from AGENT_WORKFLOW.md
(Project Setup)
```

Continue with Step 2.2, 2.3, 2.4, 2.5 sequentially.

### Step 3: Frontend Agent

After backend is complete:

```
I want you to act as the Frontend Agent for the ClaudeOps platform.

Read your role definition here: [paste content of docs/.agents/frontend-agent.md]

Context:
- API Spec: [paste docs/API_SPEC.md]
- Backend API is running at: http://localhost:8080
- Available endpoints: [list from backend handoff]

Your task: Complete Phase 3, Step 3.1 from AGENT_WORKFLOW.md
(Project Setup)
```

Continue through all frontend steps.

### Step 4: DevOps Agent

With backend and frontend ready:

```
I want you to act as the DevOps Agent for the ClaudeOps platform.

Read your role definition here: [paste content of docs/.agents/devops-agent.md]

Context:
- Backend code is in: ./backend/
- Frontend code is in: ./frontend/
- Target cluster: k3s (see ../k3s-infra/)

Your task: Complete Phase 4, Step 4.1 from AGENT_WORKFLOW.md
(Containerization)
```

### Step 5: QA Agent

When code is complete:

```
I want you to act as the QA Agent for the ClaudeOps platform.

Read your role definition here: [paste content of docs/.agents/qa-agent.md]

Context:
- Backend code: ./backend/
- Frontend code: ./frontend/
- Must achieve >70% test coverage

Your task: Complete Phase 5, Step 5.1 from AGENT_WORKFLOW.md
(Backend Tests)
```

### Step 6: Documentation Agent

Finally:

```
I want you to act as the Documentation Agent for the ClaudeOps platform.

Read your role definition here: [paste content of docs/.agents/documentation-agent.md]

Context:
- All code is complete
- Tests are written
- Deployment configs are ready

Your task: Complete Phase 6 from AGENT_WORKFLOW.md
(Complete documentation)
```

## 💡 Tips for Success

### 1. One Agent at a Time
Don't try to run multiple agents in parallel initially. Let each complete their work before starting the next.

### 2. Review Each Output
- Check that deliverables match expectations
- Test code as it's produced
- Request revisions if needed

### 3. Provide Context
Each agent needs context from previous agents:
- Architecture documents
- API specifications
- Implementation details
- Known issues

### 4. Use Handoff Documents
Create handoff docs between agents (see examples in AGENT_WORKFLOW.md)

### 5. Iterate
If something isn't right, it's OK to go back and revise. The workflow is flexible.

## 🔄 Alternative Approaches

### Approach A: Sequential (Recommended for First Time)
Complete each agent's work fully before moving to the next.

**Pros**: Clear progression, easier to manage
**Cons**: Takes more time

### Approach B: Parallel Workstreams
Run Backend Agent and Frontend Agent in parallel (in separate chats).

**Pros**: Faster overall
**Cons**: Requires coordination, risk of misalignment

### Approach C: Hybrid
1. Architect Agent (solo)
2. Backend + Frontend Agents (parallel)
3. DevOps Agent (solo)
4. QA + Documentation Agents (parallel)

## 📊 Track Your Progress

Use the [PROGRESS.md](./PROGRESS.md) file to track completion.

Update it as you complete each phase:
```markdown
- [x] Phase 1: Architecture - COMPLETE
- [x] Phase 2: Backend - COMPLETE
- [ ] Phase 3: Frontend - IN PROGRESS
  - [x] Project setup
  - [x] Core components
  - [ ] Dashboard page
  - [ ] Chat interface
  - [ ] Navigation
```

## 🎓 Learning Objectives

By following this multi-agent workflow, you'll demonstrate:

✅ **Advanced AI Orchestration**: Coordinating multiple specialized agents
✅ **Clear Communication**: Providing context and requirements
✅ **Project Management**: Breaking complex project into manageable tasks
✅ **Quality Assurance**: Reviewing and iterating on outputs
✅ **Documentation Skills**: Maintaining clear documentation throughout

## 🆘 Troubleshooting

### Agent Not Following Instructions
- Provide more context from role definition
- Reference specific sections of AGENT_WORKFLOW.md
- Break task into smaller subtasks

### Output Quality Issues
- Request revisions with specific feedback
- Provide examples of what you want
- Reference similar code in existing projects (../auth-service/)

### Agent Loses Context
- Re-paste relevant architecture documents
- Provide summary of decisions made so far
- Reference previous agent outputs

### Conflicting Outputs
- Have Architect Agent resolve conflicts
- Update architecture docs
- Inform affected agents of changes

## 🎯 Success Metrics

Your project is complete when:

1. ✅ All code is implemented and working
2. ✅ Tests pass with >70% coverage
3. ✅ Application deploys to Kubernetes
4. ✅ Documentation is comprehensive
5. ✅ ClaudeOps successfully monitors your cluster
6. ✅ Claude provides intelligent analysis

## 📧 For Anthropic Application

This multi-agent workflow demonstrates:

- **Claude API Expertise**: Deep integration with Claude
- **AI-Augmented Development**: Modern AI-assisted workflows
- **Team Collaboration**: Even with AI agents!
- **Production Quality**: Not just a demo, but deployable software
- **Documentation Excellence**: Clear communication throughout

## 🚀 Next Steps

1. Set up your environment (Go, Bun, Docker)
2. Create a GitHub repository for version control
3. Start with Architect Agent (Phase 1)
4. Follow the workflow step-by-step
5. Deploy to your k3s cluster
6. Add to your Anthropic application portfolio!

## 📚 Additional Resources

- [Claude API Documentation](https://docs.anthropic.com/)
- [Agent Workflow Guide](./docs/AGENT_WORKFLOW.md)
- [Architecture Patterns](./docs/ARCHITECTURE.md) (created by Architect Agent)

---

**Ready to start? Begin with the Architect Agent!** 🎨
