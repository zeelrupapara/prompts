# Regulatory & Compliance Research Prompt

## Purpose
Get specific, actionable regulatory requirements for your domain and regions.

## When to Use
- Day 3-4 of research phase
- Before architecture design
- When planning for multi-region deployment

## Prompt Template

```
I'm building a [PLATFORM_TYPE] that will operate in [REGIONS].

Provide a comprehensive regulatory compliance guide including:

1. Licenses Required
   - By region
   - Application process
   - Costs and timelines
   - Ongoing requirements

2. Data Protection Laws
   - GDPR (EU)
   - CCPA (California)
   - Other regional laws
   - Technical implementation requirements

3. Financial Regulations (if applicable)
   - KYC/AML requirements
   - Transaction reporting
   - Audit requirements
   - Record retention

4. Industry-Specific Regulations
   - [DOMAIN_SPECIFIC_1]
   - [DOMAIN_SPECIFIC_2]

5. Implementation Checklist
   - What to build into the platform
   - What processes to establish
   - What documentation to maintain

Format as an actionable compliance roadmap.
```

## Example Usage

### Crypto Exchange
```
I'm building a cryptocurrency exchange that will operate in United States,
European Union, and Singapore.

Provide a comprehensive regulatory compliance guide including:

1. Licenses Required
   - By region (FinCEN MSB, MAS license, etc.)
   - Application process
   - Costs and timelines
   - Ongoing requirements

2. Data Protection Laws
   - GDPR (EU)
   - CCPA (California)
   - PDPA (Singapore)
   - Technical implementation requirements

3. Financial Regulations
   - KYC/AML requirements
   - Transaction reporting (>$10K, suspicious activity)
   - Audit requirements
   - Record retention (5-7 years)

4. Crypto-Specific Regulations
   - Travel Rule compliance
   - Stablecoin regulations
   - DeFi interaction rules
   - Tax reporting (1099-B, etc.)

5. Implementation Checklist
   - What to build into the platform
   - What processes to establish
   - What documentation to maintain

Format as an actionable compliance roadmap.
```

## Expected Output
- Region-specific compliance requirements
- Technical requirements for compliance
- Process requirements
- Documentation requirements
- Timeline for compliance

## What to Do with Results
1. Save to `docs/COMPLIANCE.md`
2. Create `docs/compliance-checklist.md`
3. Add compliance features to PLATFORM_MAP
4. Add compliance audit logs to architecture
5. Plan compliance review cycles

## Critical Follow-ups
- "What are the penalties for non-compliance in each region?"
- "What compliance can be delegated to third-party services?"
- "What compliance must be built into the platform from day 1?"
- "How do I prove compliance during an audit?"
