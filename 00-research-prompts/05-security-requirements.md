# Security Requirements Research Prompt

## Purpose
Understand security threats and requirements specific to your platform type.

## When to Use
- Day 4-5 of research phase
- Before architecture design
- When planning security infrastructure

## Prompt Template

```
I'm building a [PLATFORM_TYPE] handling [SENSITIVE_DATA_TYPES].

Provide a comprehensive security requirements guide:

1. Threat Landscape
   - Common attack vectors for this platform type
   - Recent security breaches and lessons learned
   - Attack costs vs. potential losses

2. Security Standards to Follow
   - Industry-specific standards
   - Certification requirements
   - Audit frameworks

3. Technical Security Requirements
   - Authentication/Authorization
   - Data encryption (at rest, in transit)
   - API security
   - Infrastructure security
   - Third-party integration security

4. Security Operations
   - Monitoring and alerting
   - Incident response
   - Penetration testing
   - Security audit schedule

5. Implementation Priorities
   - What MUST be there from day 1
   - What can be added later
   - Quick wins vs. complex implementations

Format as a security roadmap with priorities.
```

## Example Usage

### Financial Platform
```
I'm building a cryptocurrency exchange handling user funds, personal data,
and financial transactions.

Provide a comprehensive security requirements guide:

1. Threat Landscape
   - Common attack vectors (hot wallet attacks, phishing, API exploits)
   - Recent exchange breaches and lessons learned
   - Attack costs vs. potential losses

2. Security Standards to Follow
   - SOC 2 Type II
   - ISO 27001
   - PCI-DSS (if handling cards)
   - Cryptocurrency security standards

3. Technical Security Requirements
   - Authentication (MFA, biometrics, device fingerprinting)
   - Authorization (RBAC, least privilege)
   - Data encryption (AES-256 at rest, TLS 1.3 in transit)
   - API security (rate limiting, API keys, OAuth)
   - Infrastructure (WAF, DDoS protection, IDS/IPS)
   - Wallet security (cold storage, multi-sig, HSM)

4. Security Operations
   - 24/7 monitoring and alerting
   - Incident response playbook
   - Quarterly penetration testing
   - Annual security audit

5. Implementation Priorities
   - Day 1: MFA, encryption, basic monitoring
   - Month 1: WAF, DDoS protection, audit logging
   - Month 3: Penetration testing, SOC 2 prep
   - Month 6: SOC 2 certification

Format as a security roadmap with priorities.
```

## Expected Output
- Threat model for your platform
- Security requirements by priority
- Security architecture requirements
- Compliance/certification roadmap
- Security operations plan

## What to Do with Results
1. Save to `docs/SECURITY.md`
2. Create threat model document
3. Create security checklist
4. Add security features to PLATFORM_MAP
5. Plan security review cycles
6. Budget for security tools/services

## Critical Follow-ups
- "What security features do users expect to see?"
- "What security can be handled by third-party services vs. built in-house?"
- "What are the most cost-effective security measures?"
- "How do top platforms in this space handle [specific security concern]?"
