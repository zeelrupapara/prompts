# AI-Assisted Development - Quick Reference

## 🚀 Quick Start (5 Minutes)

### First Time Setup
```bash
# 1. Install Claude Code
npm install -g @anthropic-ai/claude-code

# 2. Create project directory
mkdir my-project && cd my-project
mkdir -p docs/{research,features,architecture,api}

# 3. Start research
# Open https://claude.ai and use research prompts
```

### Starting a New Feature
```bash
# 1. Write specification
# Use: 03-development-prompts/01-specification-writing.md

# 2. Implement with Claude Code
claude
# Paste implementation prompt

# 3. Review
# Use: 04-review-prompts/01-code-review.md
```

---

## 📁 Folder Structure at a Glance

```
ai-prompts-workflow/
├── 00-research-prompts/          # Week 1-2: Domain research
│   ├── 01-domain-expert-consultation.md
│   ├── 02-competitive-analysis.md
│   ├── 03-deep-research-mode.md
│   ├── 04-regulatory-compliance.md
│   └── 05-security-requirements.md
│
├── 01-planning-prompts/          # Week 2-3: Requirements & planning
│   ├── 01-create-requirements-document.md
│   └── 02-create-platform-map.md
│
├── 02-agent-prompts/             # Specialized AI agents
│   ├── architect-agent.md
│   ├── backend-developer-agent.md
│   ├── frontend-developer-agent.md
│   ├── security-auditor-agent.md
│   └── qa-testing-agent.md
│
├── 03-development-prompts/       # Week 5+: Feature development
│   ├── 01-specification-writing.md
│   └── 02-implementation-prompt.md
│
├── 04-review-prompts/            # Continuous: Quality assurance
│   ├── 01-code-review.md
│   └── 02-documentation-review.md
│
└── workflows/                    # Comprehensive guides
    └── COMPLETE-WORKFLOW-GUIDE.md
```

---

## 🔄 Development Workflow (One Page)

### Phase 0: Research (Week 1-2)
```
Day 1-2  → Domain Expert         (00-research-prompts/01)
Day 2-3  → Competitive Analysis  (00-research-prompts/02)
Day 3-4  → Deep Research         (00-research-prompts/03)
Day 4    → Regulatory Research   (00-research-prompts/04)
Day 5    → Security Research     (00-research-prompts/05)
```

### Phase 1: Planning (Week 2-3)
```
Day 6-7   → Requirements Doc     (01-planning-prompts/01)
Day 8-10  → Platform Map         (01-planning-prompts/02)
```

### Phase 2: Architecture (Week 3-4)
```
Day 11-14 → Architecture Design  (02-agent-prompts/architect)
Day 14-15 → Project Setup        (Claude Code)
```

### Phase 3: Feature Development (Week 5+)
**For each feature** (5-11 days):
```
Day 1-2   → Specification        (03-development-prompts/01)
Day 2-5   → Implementation       (03-development-prompts/02)
Day 1     → Code Review          (04-review-prompts/01)
Day 1     → Security Audit       (02-agent-prompts/security-auditor)
Day 1-2   → Testing              (02-agent-prompts/qa-testing)
Day 0.5-1 → Documentation        (04-review-prompts/02)
```

---

## 🎯 Prompts by Use Case

### Starting a New Project
1. `00-research-prompts/01-domain-expert-consultation.md` - Understand domain
2. `00-research-prompts/02-competitive-analysis.md` - Learn from competitors
3. `00-research-prompts/03-deep-research-mode.md` - Deep technical research
4. `01-planning-prompts/02-create-platform-map.md` - Map ALL features
5. `02-agent-prompts/architect-agent.md` - Design architecture

### Implementing a Feature
1. `03-development-prompts/01-specification-writing.md` - Write detailed spec
2. `03-development-prompts/02-implementation-prompt.md` - Implement with Claude Code
3. `04-review-prompts/01-code-review.md` - Review code quality
4. `02-agent-prompts/security-auditor-agent.md` - Security audit
5. `04-review-prompts/02-documentation-review.md` - Update docs

### Ensuring Quality
1. `04-review-prompts/01-code-review.md` - Comprehensive code review
2. `02-agent-prompts/security-auditor-agent.md` - Security vulnerabilities
3. `02-agent-prompts/qa-testing-agent.md` - Testing strategy
4. `04-review-prompts/02-documentation-review.md` - Documentation accuracy

### Understanding Compliance
1. `00-research-prompts/04-regulatory-compliance.md` - Legal requirements
2. `00-research-prompts/05-security-requirements.md` - Security standards

---

## 💡 Most Common Prompts

### #1: Create Platform Map
**File**: `01-planning-prompts/02-create-platform-map.md`
**When**: After initial research
**Output**: Exhaustive list of ALL features
**Critical**: Don't skip this - prevents missing features

### #2: Implement Feature
**File**: `03-development-prompts/02-implementation-prompt.md`
**When**: After feature spec is written
**Tool**: Claude Code
**Output**: Complete feature implementation with tests

### #3: Code Review
**File**: `04-review-prompts/01-code-review.md`
**When**: Before creating PR
**Output**: Detailed review report with fixes

### #4: Security Audit
**File**: `02-agent-prompts/security-auditor-agent.md`
**When**: After implementation, before deployment
**Output**: Security vulnerabilities report

### #5: Architecture Design
**File**: `02-agent-prompts/architect-agent.md`
**When**: After requirements, before coding
**Output**: Complete architecture with diagrams

---

## 🛠️ Tools Quick Reference

### Claude.ai (Research & Planning)
**Use for**:
- Domain research
- Requirements creation
- Platform mapping
- Code review
- Security audits

**Access**: https://claude.ai

### Claude Code (Implementation)
**Use for**:
- Feature implementation
- Project setup
- Refactoring
- Test writing

**Start**: `claude` in project directory

**Basic Commands**:
```bash
# Start Claude Code
claude

# With specific instructions
claude --prompt "Implement user registration"

# Check running shells
/bashes

# Clear conversation
/clear
```

---

## 📋 Essential Checklists

### Before Starting Development
- [ ] Domain research complete
- [ ] PLATFORM_MAP created (all features listed)
- [ ] REQUIREMENTS.md written
- [ ] ARCHITECTURE.md designed
- [ ] SECURITY.md documented
- [ ] COMPLIANCE.md reviewed
- [ ] Project structure set up

### Before Deploying a Feature
- [ ] Specification written and approved
- [ ] Implementation complete
- [ ] Tests passing (>80% coverage)
- [ ] Code review passed
- [ ] Security audit passed
- [ ] Documentation updated
- [ ] Performance tested
- [ ] Acceptance criteria met

### Before Production Deployment
- [ ] All tests passing (unit, integration, E2E)
- [ ] Security audit passed
- [ ] Performance benchmarks met
- [ ] Documentation complete
- [ ] Database migrations tested
- [ ] Rollback plan prepared
- [ ] Monitoring configured
- [ ] Disaster recovery tested
- [ ] Staging validated
- [ ] Compliance requirements met

---

## 🎨 Agent Roles Quick Reference

| Agent | File | Use When | Output |
|-------|------|----------|--------|
| **Architect** | `02-agent-prompts/architect-agent.md` | Designing system | Architecture diagrams, ADRs, schemas |
| **Backend Dev** | `02-agent-prompts/backend-developer-agent.md` | Implementing backend | Code, tests, migrations |
| **Frontend Dev** | `02-agent-prompts/frontend-developer-agent.md` | Implementing UI | Components, tests, styles |
| **Security** | `02-agent-prompts/security-auditor-agent.md` | Auditing security | Vulnerability report |
| **QA Testing** | `02-agent-prompts/qa-testing-agent.md` | Testing strategy | Test plan, test cases |

---

## ⚡ Power Tips

### Tip 1: Always Start with Research
Don't code first. Use research prompts to understand domain thoroughly.
**Time saved**: Weeks of rework

### Tip 2: Platform Map is Critical
List EVERY feature from competitors before building.
**Prevents**: Missing critical functionality

### Tip 3: Write Specs Before Code
Use specification prompts to think through implementation.
**Benefits**: Clear requirements, better estimates

### Tip 4: Security from Day 1
Use security auditor agent regularly, not just before launch.
**Prevents**: Costly security breaches

### Tip 5: Documentation is Code
Update docs as you code, not after.
**Tool**: Documentation review prompt after each feature

### Tip 6: Test Everything
Use QA agent to create comprehensive test strategies.
**Target**: >80% code coverage, all edge cases

### Tip 7: Automate Quality Checks
Set up pre-commit hooks and CI/CD with quality gates.
**Result**: Consistent quality

### Tip 8: Iterate on Reviews
Run code review prompt multiple times, fixing issues each iteration.
**Result**: Production-ready code

---

## 📊 Time Estimates

| Task | Time | Prompt |
|------|------|--------|
| Domain research | 3-5 days | `00-research-prompts/*` |
| Platform mapping | 2-3 days | `01-planning-prompts/02` |
| Architecture design | 3-5 days | `02-agent-prompts/architect` |
| Feature specification | 1-2 days | `03-development-prompts/01` |
| Feature implementation | 2-5 days | `03-development-prompts/02` |
| Code review | 0.5-1 day | `04-review-prompts/01` |
| Security audit | 0.5-1 day | `02-agent-prompts/security-auditor` |
| Testing | 1-2 days | `02-agent-prompts/qa-testing` |
| Documentation | 0.5-1 day | `04-review-prompts/02` |

**Total per feature**: 5-11 days

**MVP (10-20 features)**: 3-6 months

---

## 🚨 Common Mistakes to Avoid

❌ **Skipping research** → Missing critical features
✅ Use all research prompts systematically

❌ **Incomplete Platform Map** → Gaps in functionality
✅ Compare against 3+ competitors exhaustively

❌ **Coding without specs** → Rework and confusion
✅ Write detailed specs first

❌ **No security audit** → Vulnerabilities
✅ Use security agent before each deployment

❌ **Poor documentation** → Maintenance nightmare
✅ Use documentation review after each feature

❌ **Insufficient testing** → Bugs in production
✅ Use QA agent, aim for >80% coverage

❌ **Ignoring compliance** → Legal issues
✅ Research compliance requirements early

---

## 🔗 Quick Links

| Resource | Location |
|----------|----------|
| **Complete Workflow** | `workflows/COMPLETE-WORKFLOW-GUIDE.md` |
| **Research Prompts** | `00-research-prompts/` |
| **Planning Prompts** | `01-planning-prompts/` |
| **Agent Prompts** | `02-agent-prompts/` |
| **Dev Prompts** | `03-development-prompts/` |
| **Review Prompts** | `04-review-prompts/` |
| **Claude.ai** | https://claude.ai |
| **Claude Code Docs** | https://docs.claude.com/claude-code |

---

## 📞 Need More Detail?

- **Complete workflow**: See `workflows/COMPLETE-WORKFLOW-GUIDE.md`
- **Specific prompt**: Open the prompt file for detailed instructions
- **Examples**: Each prompt file includes usage examples
- **Troubleshooting**: See COMPLETE-WORKFLOW-GUIDE.md → Common Pitfalls

---

## 🎯 Your First Day Workflow

```
Hour 1: Read this quick reference
Hour 2: Read COMPLETE-WORKFLOW-GUIDE.md
Hour 3-4: Domain research (00-research-prompts/01)
Hour 5-6: Competitive analysis (00-research-prompts/02)
Hour 7-8: Start deep research (00-research-prompts/03)

Save everything to docs/research/
```

**Tomorrow**: Continue research, start planning phase.

---

**Remember**: Quality comes from process, not just tools. Follow the workflow systematically.
