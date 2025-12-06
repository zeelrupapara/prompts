# Complete AI-Assisted Development Workflow

## Overview

This guide provides a complete, step-by-step workflow for building complex platforms using AI assistance. Follow this workflow to ensure comprehensive planning, implementation, and quality assurance without missing critical features.

## Workflow Phases

```
Phase 0: Research (Week 1-2)
    ↓
Phase 1: Planning (Week 2-3)
    ↓
Phase 2: Architecture (Week 3-4)
    ↓
Phase 3: Implementation (Week 5+)
    ↓
Phase 4: Review & Quality (Continuous)
    ↓
Phase 5: Documentation (Continuous)
    ↓
Phase 6: Deployment
```

---

## PHASE 0: Domain Research (Week 1-2)

### Goal
Understand the domain thoroughly before writing any code.

### Days 1-2: Domain Expert Consultation

**Tool**: Claude.ai (Chat)

**Prompt**: `00-research-prompts/01-domain-expert-consultation.md`

**Steps**:
1. Open Claude.ai
2. Use the domain expert consultation prompt
3. Customize for your platform type
4. Ask follow-up questions for clarity
5. Save responses to `docs/research/domain-analysis.md`

**Deliverables**:
- Complete user role breakdown
- All panels/dashboards identified
- Feature lists per role
- Compliance requirements overview
- Security requirements overview
- Industry workflows documented

---

### Days 2-3: Competitive Analysis

**Tool**: Claude.ai (Chat)

**Prompt**: `00-research-prompts/02-competitive-analysis.md`

**Steps**:
1. List 3-5 major competitors
2. Use competitive analysis prompt
3. Research each competitor thoroughly
4. Compare features across platforms
5. Save to `docs/research/competitive-analysis.md`

**Deliverables**:
- Feature comparison matrix
- Unique features per competitor
- Common patterns identified
- Must-have features list
- Nice-to-have features list

---

### Days 3-4: Deep Research

**Tool**: Claude.ai (Deep Research mode)

**Prompt**: `00-research-prompts/03-deep-research-mode.md`

**Steps**:
1. Use Deep Research feature in Claude.ai
2. Customize prompt for your domain
3. Wait for comprehensive report (can take 5-10 minutes)
4. Review report thoroughly
5. Save to `docs/research/deep-research-report.md`

**Deliverables**:
- Regulatory requirements by region
- Security standards applicable
- Technical architecture patterns
- Common failure points
- Industry best practices

---

### Day 4: Regulatory & Compliance Research

**Tool**: Claude.ai (Chat)

**Prompt**: `00-research-prompts/04-regulatory-compliance.md`

**Steps**:
1. Identify target regions
2. Use regulatory compliance prompt
3. Deep dive into specific regulations
4. Create compliance checklist
5. Save to `docs/COMPLIANCE.md`

**Deliverables**:
- Licenses required by region
- Compliance requirements
- Technical requirements for compliance
- Audit requirements
- Data retention requirements

---

### Day 5: Security Requirements Research

**Tool**: Claude.ai (Chat)

**Prompt**: `00-research-prompts/05-security-requirements.md`

**Steps**:
1. Use security requirements prompt
2. Research domain-specific threats
3. Identify security standards
4. Create security roadmap
5. Save to `docs/SECURITY.md`

**Deliverables**:
- Threat model
- Security requirements by priority
- Security standards to follow
- Security operations plan
- Security roadmap (Day 1, Month 1, Month 3, etc.)

---

## PHASE 1: Planning & Documentation (Week 2-3)

### Days 6-7: Requirements Documentation

**Tool**: Claude.ai (Chat)

**Prompt**: `01-planning-prompts/01-create-requirements-document.md`

**Steps**:
1. Gather all research documents
2. Use requirements document prompt
3. Include all research findings
4. Review and refine
5. Save to `docs/REQUIREMENTS.md`

**Deliverables**:
- Formal Software Requirements Specification (SRS)
- Functional requirements (numbered)
- Non-functional requirements
- Security requirements
- Performance requirements
- Compliance requirements

---

### Days 8-10: Platform Map Creation

**Tool**: Claude.ai (Chat)

**Prompt**: `01-planning-prompts/02-create-platform-map.md`

**Steps**:
1. Review all research and requirements
2. Use platform map prompt
3. Be exhaustive - list EVERY feature
4. Organize hierarchically
5. Prioritize (MVP vs Future)
6. Save to `docs/PLATFORM_MAP.md`

**Deliverables**:
- Complete user roles matrix
- All panels/sections listed
- Every feature enumerated
- User journeys mapped
- Feature dependencies identified
- MVP features marked

**Validation**:
- [ ] Compared against 3+ competitors
- [ ] Every user role has panels defined
- [ ] Every panel has exhaustive features
- [ ] Critical paths mapped
- [ ] Nothing missed

---

## PHASE 2: Architecture Design (Week 3-4)

### Days 11-14: System Architecture

**Tool**: Claude.ai (Chat) or Claude Code

**Agent**: `02-agent-prompts/architect-agent.md`

**Steps**:
1. Review PLATFORM_MAP and REQUIREMENTS
2. Use architect agent prompt
3. Request complete architecture design
4. Review architecture decisions
5. Iterate on feedback
6. Save to `docs/ARCHITECTURE.md`

**Deliverables**:
- High-level architecture diagram (Mermaid)
- Microservices breakdown
- Database schema (all services)
- API contracts (OpenAPI)
- Infrastructure diagram
- Event flows for critical operations
- Architecture Decision Records (ADRs)
- Technology stack justification

**Architecture Checklist**:
- [ ] Security requirements met
- [ ] Performance requirements met
- [ ] Scalability requirements met
- [ ] Compliance requirements met
- [ ] Disaster recovery planned
- [ ] Monitoring/observability designed
- [ ] Cost estimate provided

---

### Days 14-15: Project Foundation Setup

**Tool**: Claude Code

**Steps**:
1. Start Claude Code: `claude`
2. Provide context:
   ```
   Read all documentation in /docs directory:
   - REQUIREMENTS.md
   - PLATFORM_MAP.md
   - ARCHITECTURE.md
   - SECURITY.md
   - COMPLIANCE.md

   Set up the complete project foundation following best practices
   for a [platform type] platform.

   Create:
   1. Project structure (Go modules, directory layout)
   2. Docker Compose for local development
   3. Database migrations (initial schema)
   4. CI/CD pipeline (GitHub Actions)
   5. Makefile with standard commands
   6. Configuration management
   7. Logging setup
   8. Testing framework
   9. API documentation structure
   10. Development documentation

   Work autonomously. Create everything needed to start development.
   ```

**Deliverables**:
- Project initialized
- Development environment ready
- CI/CD pipeline configured
- Database migrations created
- Testing framework set up
- Documentation structure in place

---

## PHASE 3: Feature Development (Week 5+)

### For Each Feature (Iterative)

#### Step 1: Feature Specification (1-2 days)

**Tool**: Claude.ai (Chat)

**Prompt**: `03-development-prompts/01-specification-writing.md`

**Steps**:
1. Select feature from PLATFORM_MAP
2. Use specification writing prompt
3. Provide complete, detailed spec
4. Review with team/stakeholders
5. Save to `docs/features/[feature-name].md`

**Deliverables**:
- Feature overview
- User stories with acceptance criteria
- Functional specification
- API endpoints (if applicable)
- Database changes
- UI/UX requirements
- Business rules
- Security considerations
- Performance requirements
- Test cases
- Dependencies
- Risks and mitigations

---

#### Step 2: Implementation (2-5 days)

**Tool**: Claude Code

**Agent**: `02-agent-prompts/backend-developer-agent.md` or `02-agent-prompts/frontend-developer-agent.md`

**Prompt**: `03-development-prompts/02-implementation-prompt.md`

**Steps**:
1. Start Claude Code in project directory
2. Use implementation prompt
3. Provide feature specification path
4. Let Claude Code work autonomously
5. Monitor progress
6. Answer any clarifying questions
7. Review implementation

**Deliverables**:
- Database migrations
- Models/entities
- Repository layer
- Service layer
- API handlers
- Unit tests (>80% coverage)
- Integration tests
- API documentation updated

**Quality Gates**:
- [ ] Code follows style guide
- [ ] All errors handled
- [ ] Security checks implemented
- [ ] Tests passing
- [ ] Documentation updated

---

#### Step 3: Code Review (1 day)

**Tool**: Claude.ai (Chat)

**Prompt**: `04-review-prompts/01-code-review.md`

**Steps**:
1. Use code review prompt
2. List files to review
3. Get comprehensive review report
4. Fix identified issues
5. Re-review after fixes

**Review Areas**:
- Code quality
- Best practices
- Performance
- Security
- Testing
- Documentation

**Deliverables**:
- Code review report
- Issues fixed
- Quality improved

---

#### Step 4: Security Audit (1 day)

**Tool**: Claude.ai (Chat)

**Agent**: `02-agent-prompts/security-auditor-agent.md`

**Steps**:
1. Use security auditor agent
2. Provide files for audit
3. Review security report
4. Fix critical/high issues immediately
5. Plan fixes for medium/low issues
6. Re-audit after fixes

**Deliverables**:
- Security audit report
- Vulnerabilities fixed
- Security checklist completed

---

#### Step 5: Testing (1-2 days)

**Tool**: Claude.ai (Chat) / Claude Code

**Agent**: `02-agent-prompts/qa-testing-agent.md`

**Steps**:
1. Use QA testing agent
2. Generate comprehensive test plan
3. Implement automated tests
4. Perform manual exploratory testing
5. Verify all acceptance criteria
6. Test edge cases
7. Performance testing

**Deliverables**:
- Test plan document
- Automated tests (unit, integration, E2E)
- Manual test results
- Performance test results
- Bug reports (if any)

---

#### Step 6: Documentation (0.5-1 day)

**Tool**: Claude.ai (Chat)

**Prompt**: `04-review-prompts/02-documentation-review.md`

**Steps**:
1. Use documentation review prompt
2. Update all relevant documentation
3. Create user guides if needed
4. Update API documentation
5. Update architecture docs
6. Create examples

**Deliverables**:
- Updated API documentation
- Updated user documentation
- Updated architecture diagrams
- Code documentation complete
- Examples provided

---

## PHASE 4: Quality Assurance (Continuous)

### Automated Quality Checks

**Setup**: Create quality check scripts

```bash
# scripts/quality_check.sh
#!/bin/bash

echo "Running Quality Checks..."

# Linting
golangci-lint run ./...

# Tests
go test -race -coverprofile=coverage.out ./...

# Coverage check (fail if <80%)
coverage=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
if (( $(echo "$coverage < 80" | bc -l) )); then
    echo "Coverage $coverage% is below 80%"
    exit 1
fi

# Security scan
gosec ./...

# Dependency check
go list -json -m all | nancy sleuth

echo "✅ All quality checks passed!"
```

**Run**:
- Locally before commit
- In pre-commit hook
- In CI/CD pipeline

---

### Manual Quality Reviews

**Weekly**:
- Architecture review (alignment with design)
- Security review (new vulnerabilities)
- Performance review (bottlenecks)
- Code quality review (tech debt)
- Documentation review (accuracy)

**Monthly**:
- Full security audit
- Performance benchmarking
- Compliance review
- User testing
- Accessibility audit

---

## PHASE 5: Deployment

### Pre-Deployment Checklist

- [ ] All tests passing (unit, integration, E2E)
- [ ] Security audit passed
- [ ] Performance benchmarks met
- [ ] Documentation complete
- [ ] Database migrations tested
- [ ] Rollback plan prepared
- [ ] Monitoring and alerting configured
- [ ] Disaster recovery tested
- [ ] Load testing completed
- [ ] Staging environment validated

### Deployment Process

1. **Deploy to Staging**
   ```bash
   make deploy-staging
   ```

2. **Smoke Tests on Staging**
   - Test critical user journeys
   - Verify integrations
   - Check monitoring/alerting
   - Performance testing

3. **Blue-Green Deployment to Production**
   ```bash
   make deploy-production-blue-green
   ```

4. **Post-Deployment Verification**
   - Health checks passing
   - Metrics normal
   - Error rates acceptable
   - User testing

5. **Monitoring Period**
   - 24-hour intensive monitoring
   - On-call engineer available
   - Rollback ready if needed

---

## Tools & Setup

### Required Tools

| Tool | Purpose | Installation |
|------|---------|--------------|
| **Claude.ai** | Research, planning, review | claude.ai (subscription) |
| **Claude Code** | Autonomous coding | `npm install -g @anthropic-ai/claude-code` |
| **Git** | Version control | Standard installation |
| **Docker** | Containerization | docker.com |
| **Make** | Build automation | Standard on Unix, installable on Windows |

### Optional Tools

| Tool | Purpose |
|------|---------|
| **Cursor IDE** | AI-assisted coding with codebase context |
| **GitHub Copilot** | Inline code completion |
| **Postman** | API testing |
| **k6** | Load testing |

### MCP Servers (Model Context Protocol)

Extend Claude Code capabilities:

```bash
# GitHub integration
npx @anthropic-ai/claude-code mcp add github

# Database integration
npx @anthropic-ai/claude-code mcp add postgres

# Enhanced file operations
npx @anthropic-ai/claude-code mcp add filesystem

# Persistent context
npx @anthropic-ai/claude-code mcp add memory
```

Configure in `~/.claude/mcp_settings.json`:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "postgresql://user:pass@localhost/db"
      }
    }
  }
}
```

---

## Project Structure

```
your-project/
├── docs/
│   ├── research/
│   │   ├── domain-analysis.md
│   │   ├── competitive-analysis.md
│   │   └── deep-research-report.md
│   ├── features/
│   │   ├── user-registration.md
│   │   ├── spot-trading.md
│   │   └── ...
│   ├── architecture/
│   │   └── adrs/
│   ├── api/
│   │   └── openapi.yaml
│   ├── PLATFORM_MAP.md
│   ├── REQUIREMENTS.md
│   ├── ARCHITECTURE.md
│   ├── SECURITY.md
│   └── COMPLIANCE.md
├── internal/           # Private application code
│   ├── domain/
│   ├── repository/
│   ├── service/
│   └── handler/
├── pkg/               # Public libraries
├── cmd/               # Application entry points
├── migrations/        # Database migrations
├── scripts/           # Build and utility scripts
├── test/             # Integration and E2E tests
├── docker-compose.yml
├── Makefile
└── README.md
```

---

## Time Estimates

### By Platform Complexity

**Simple Platform** (e.g., Blog, CMS):
- Research: 3-5 days
- Planning: 3-5 days
- Architecture: 2-3 days
- MVP Development: 4-8 weeks
- Total: 2-3 months

**Medium Platform** (e.g., E-commerce, SaaS):
- Research: 1-2 weeks
- Planning: 1 week
- Architecture: 1 week
- MVP Development: 8-12 weeks
- Total: 4-6 months

**Complex Platform** (e.g., Crypto Exchange, Healthcare):
- Research: 2-3 weeks
- Planning: 2 weeks
- Architecture: 2 weeks
- MVP Development: 12-24 weeks
- Total: 6-12 months

### Per Feature (Average)

- Specification: 1-2 days
- Implementation: 2-5 days
- Review & Testing: 2-3 days
- Documentation: 0.5-1 day
- **Total per feature**: 5-11 days

---

## Success Metrics

### Quality Metrics

- **Test Coverage**: >80% for all modules
- **Bug Density**: <5 bugs per 1000 lines of code
- **Code Review**: All code reviewed before merge
- **Security**: 0 critical vulnerabilities
- **Performance**: All requirements met
- **Documentation**: 100% API coverage

### Process Metrics

- **Feature Completion**: On schedule
- **Technical Debt**: Tracked and managed
- **CI/CD**: <10 min build time
- **Deployment**: <30 min to production
- **Incident Response**: <1 hour to mitigation

---

## Common Pitfalls to Avoid

1. **Skipping Research** → Missing critical features
2. **Incomplete Platform Map** → Gaps in functionality
3. **No Security Audit** → Vulnerabilities in production
4. **Poor Documentation** → Difficult to maintain
5. **Insufficient Testing** → Bugs in production
6. **No Performance Testing** → Scalability issues
7. **Ignoring Compliance** → Legal/regulatory issues

---

## Quick Start Checklist

- [ ] Install required tools (Claude.ai, Claude Code, Docker, Git)
- [ ] Create project structure
- [ ] Start research phase (use prompts in `00-research-prompts/`)
- [ ] Create PLATFORM_MAP (use `01-planning-prompts/02-create-platform-map.md`)
- [ ] Create REQUIREMENTS (use `01-planning-prompts/01-create-requirements-document.md`)
- [ ] Design architecture (use `02-agent-prompts/architect-agent.md`)
- [ ] Set up project foundation (use Claude Code)
- [ ] Begin feature development cycle
- [ ] Set up quality automation
- [ ] Plan deployment strategy

---

## Support & Resources

- **Claude.ai**: https://claude.ai
- **Claude Code**: https://github.com/anthropics/claude-code
- **Documentation**: See individual prompt files for detailed instructions
- **Community**: (Add your project-specific links)

---

**Remember**: The key to success is thorough planning before coding. Use this workflow systematically and don't skip steps. The research and planning phases prevent costly mistakes later.
