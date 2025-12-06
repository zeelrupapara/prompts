# AI-Assisted Development Workflow

> **Complete prompt collection and workflow guide for building complex platforms using AI assistance**

Build production-ready platforms systematically without missing critical features. This workflow has been designed for developers building complex systems (e-commerce, fintech, healthcare, crypto, SaaS) with AI assistance from Claude.

## 🎯 What This Is

A comprehensive, battle-tested workflow and prompt library for:
- **Researching** domains you're unfamiliar with
- **Planning** complete platforms without gaps
- **Architecting** scalable, secure systems
- **Implementing** features with AI assistance
- **Ensuring** quality through systematic review
- **Documenting** everything properly

## 🚀 Quick Start

### 1. Choose Your Path

**👤 I want the quick version**
→ Read [`QUICK-REFERENCE.md`](./QUICK-REFERENCE.md) (10 minutes)

**📚 I want the complete guide**
→ Read [`workflows/COMPLETE-WORKFLOW-GUIDE.md`](./workflows/COMPLETE-WORKFLOW-GUIDE.md) (30 minutes)

**🎓 I want to start immediately**
→ Jump to [Your First Day](#your-first-day) below

### 2. Install Tools

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# You'll also need Claude.ai access
# Sign up at https://claude.ai
```

### 3. Start Building

```bash
# Create your project
mkdir my-project && cd my-project
mkdir -p docs/{research,features,architecture,api}

# Start with research prompts
# Open Claude.ai and use prompts from 00-research-prompts/
```

## 📁 What's Inside

### Research Prompts (`00-research-prompts/`)
Get complete domain knowledge before coding:
- **Domain Expert Consultation** - Understand your domain
- **Competitive Analysis** - Learn from competitors
- **Deep Research** - Technical and regulatory deep dive
- **Regulatory Compliance** - Legal requirements
- **Security Requirements** - Security standards

### Planning Prompts (`01-planning-prompts/`)
Create comprehensive plans:
- **Requirements Document** - Formal SRS creation
- **Platform Map** - Exhaustive feature mapping

### Agent Prompts (`02-agent-prompts/`)
Specialized AI agents for different roles:
- **Architect Agent** - System design
- **Backend Developer Agent** - Server-side implementation
- **Frontend Developer Agent** - UI implementation
- **Security Auditor Agent** - Security review
- **QA Testing Agent** - Testing strategy

### Development Prompts (`03-development-prompts/`)
Feature development workflow:
- **Specification Writing** - Detailed feature specs
- **Implementation** - Autonomous implementation

### Review Prompts (`04-review-prompts/`)
Quality assurance:
- **Code Review** - Comprehensive code review
- **Documentation Review** - Documentation sync

### Workflows
- **Complete Workflow Guide** - End-to-end process
- **Quick Reference** - One-page cheatsheet

## 🎓 How To Use This

### Your First Day

**Morning (4 hours): Domain Research**
1. Open Claude.ai
2. Use `00-research-prompts/01-domain-expert-consultation.md`
3. Customize for your platform type (e.g., "crypto exchange")
4. Save output to `docs/research/domain-analysis.md`
5. Use `00-research-prompts/02-competitive-analysis.md`
6. Save output to `docs/research/competitive-analysis.md`

**Afternoon (4 hours): Deep Research**
1. Use Claude.ai's Deep Research mode
2. Use `00-research-prompts/03-deep-research-mode.md`
3. Wait for comprehensive report
4. Save to `docs/research/deep-research-report.md`
5. Review regulatory and security requirements

### Your First Week

**Days 1-2**: Complete all research prompts
**Days 3-4**: Create requirements document and platform map
**Day 5**: Review and validate with stakeholders

### Your First Month

**Week 1-2**: Research and Planning (prompts 00-01)
**Week 3**: Architecture Design (agent prompts)
**Week 4**: Project setup and first feature

## 📖 Documentation Structure

Each prompt file includes:
- **Purpose** - What it's for
- **When to Use** - Timing in workflow
- **Prompt Template** - Copy-paste ready
- **Example Usage** - Real examples
- **Expected Output** - What you'll get
- **Follow-up Prompts** - Next steps

## 🏗️ Workflow Overview

```
┌─────────────────────────────────────────────────────────┐
│                    COMPLETE WORKFLOW                     │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Phase 0: Research (Week 1-2)                           │
│  └─ Use: 00-research-prompts/*                          │
│                                                          │
│  Phase 1: Planning (Week 2-3)                           │
│  └─ Use: 01-planning-prompts/*                          │
│                                                          │
│  Phase 2: Architecture (Week 3-4)                       │
│  └─ Use: 02-agent-prompts/architect-agent               │
│                                                          │
│  Phase 3: Implementation (Week 5+)                      │
│  └─ For each feature:                                   │
│     1. Specification (03-development-prompts/01)        │
│     2. Implementation (03-development-prompts/02)       │
│     3. Code Review (04-review-prompts/01)               │
│     4. Security Audit (02-agent-prompts/security)       │
│     5. Testing (02-agent-prompts/qa-testing)            │
│     6. Documentation (04-review-prompts/02)             │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

## 💡 Key Principles

1. **Research Before Coding** - Understand domain thoroughly
2. **Map Everything** - List ALL features before building
3. **Specify First** - Write detailed specs before implementation
4. **Security from Day 1** - Build security in, not bolt it on
5. **Test Everything** - >80% coverage minimum
6. **Document Always** - Keep docs synchronized with code
7. **Review Systematically** - Use AI for comprehensive reviews

## 🎯 Use Cases

### Perfect For

- **New to a domain** - Fintech developer building healthcare platform
- **Large projects** - 100+ features, multiple user types
- **Solo developers** - Building without a large team
- **Startups** - Moving fast but need quality
- **High-stakes projects** - Finance, healthcare, security-critical

### Example Projects

- Cryptocurrency exchange (original use case)
- E-commerce marketplace
- Healthcare/telemedicine platform
- SaaS products
- Social media platforms
- Fintech applications
- Enterprise systems

## 📊 Results You Can Expect

### Without This Workflow
❌ Missing 20-30% of features
❌ 3-6 months of rework
❌ Security vulnerabilities discovered late
❌ Compliance issues at launch
❌ Poor documentation

### With This Workflow
✅ Complete feature coverage
✅ Security built-in from day 1
✅ Compliance requirements understood early
✅ Comprehensive documentation
✅ Systematic quality assurance
✅ Clear roadmap and estimates

## 🔧 Tools Required

**Essential**:
- [Claude.ai](https://claude.ai) - For research, planning, review
- [Claude Code](https://github.com/anthropics/claude-code) - For implementation
- Git - Version control
- Docker - Containerization

**Optional**:
- Cursor IDE - AI-assisted coding
- GitHub Copilot - Code completion
- Your preferred IDE

## 📚 Resources

- [`QUICK-REFERENCE.md`](./QUICK-REFERENCE.md) - One-page cheatsheet
- [`workflows/COMPLETE-WORKFLOW-GUIDE.md`](./workflows/COMPLETE-WORKFLOW-GUIDE.md) - Detailed guide
- Individual prompt files - Specific instructions
- [Claude.ai](https://claude.ai) - AI assistant
- [Claude Code Docs](https://docs.claude.com/claude-code) - CLI documentation

## 🤝 Contributing

This workflow is based on real-world experience building complex platforms. If you have improvements or additional prompts, contributions are welcome!

## 📜 License

MIT License - Use freely for personal or commercial projects.

## ⭐ Credits

Created for developers who need to build production-ready platforms systematically using AI assistance.

---

## Quick Navigation

| I want to... | Go to... |
|--------------|----------|
| Understand the workflow | [`QUICK-REFERENCE.md`](./QUICK-REFERENCE.md) |
| See detailed guide | [`workflows/COMPLETE-WORKFLOW-GUIDE.md`](./workflows/COMPLETE-WORKFLOW-GUIDE.md) |
| Start research | [`00-research-prompts/`](./00-research-prompts/) |
| Plan my platform | [`01-planning-prompts/`](./01-planning-prompts/) |
| Design architecture | [`02-agent-prompts/architect-agent.md`](./02-agent-prompts/architect-agent.md) |
| Implement features | [`03-development-prompts/`](./03-development-prompts/) |
| Review code | [`04-review-prompts/`](./04-review-prompts/) |
| See all agents | [`02-agent-prompts/`](./02-agent-prompts/) |

---

**Start here**: Read [`QUICK-REFERENCE.md`](./QUICK-REFERENCE.md) → Then [`workflows/COMPLETE-WORKFLOW-GUIDE.md`](./workflows/COMPLETE-WORKFLOW-GUIDE.md) → Begin with [`00-research-prompts/01-domain-expert-consultation.md`](./00-research-prompts/01-domain-expert-consultation.md)

**Questions?** All prompts include detailed usage examples and expected outputs.

**Remember**: Quality software comes from systematic process, not just powerful tools. Follow the workflow step by step.
