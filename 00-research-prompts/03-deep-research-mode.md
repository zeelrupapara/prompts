# Deep Research Mode Prompt

## Purpose
Get comprehensive technical and business research report on your domain.

## When to Use
- Use Claude.ai's "Deep Research" feature
- Day 2-3 of research phase
- When you need authoritative, sourced information
- For regulatory/compliance requirements

## Prompt Template

```
Research: Complete technical and business requirements for
building a [PLATFORM_TYPE].

Include:
- Regulatory requirements ([REGIONS])
- Security standards ([STANDARDS])
- Technical architecture patterns used by major platforms
- Common failure points and how to avoid them
- [DOMAIN_SPECIFIC_TOPIC_1]
- [DOMAIN_SPECIFIC_TOPIC_2]
- [DOMAIN_SPECIFIC_TOPIC_3]
```

## Example Usage

### Crypto Exchange
```
Research: Complete technical and business requirements for
building a cryptocurrency exchange platform.

Include:
- Regulatory requirements (US, EU, Asia)
- Security standards (SOC2, ISO27001)
- Technical architecture patterns used by major exchanges
- Common failure points and how to avoid them
- Liquidity management approaches
- Order matching engine requirements
- Wallet management best practices
```

### Healthcare Platform
```
Research: Complete technical and business requirements for
building a telemedicine platform.

Include:
- Regulatory requirements (HIPAA, GDPR, state licenses)
- Security standards (HITRUST, SOC2)
- Technical architecture patterns used by major platforms
- Common failure points and how to avoid them
- Video consultation infrastructure
- EHR integration requirements
- Prescription management workflows
```

### FinTech Lending
```
Research: Complete technical and business requirements for
building a peer-to-peer lending platform.

Include:
- Regulatory requirements (SEC, state lending laws)
- Security standards (PCI-DSS, SOC2)
- Technical architecture patterns used by major platforms
- Common failure points and how to avoid them
- Credit scoring integration
- Payment processing requirements
- Risk assessment models
```

## Expected Output
- Multi-page detailed research report
- Citations and sources
- Regulatory framework overview
- Technical requirements
- Industry best practices
- Risk analysis

## What to Do with Results
1. Save entire report to `docs/research/deep-research-report.md`
2. Extract regulatory requirements to `docs/COMPLIANCE.md`
3. Extract security requirements to `docs/SECURITY.md`
4. Create checklist from compliance requirements
5. Use as reference throughout development

## Follow-up Research Prompts
After reviewing the report:
- "Research: [Specific technical component] implementation patterns"
- "Research: Case studies of [platform type] security breaches and prevention"
- "Research: Scalability architecture for [specific high-load component]"
