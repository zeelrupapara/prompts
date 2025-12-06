# Domain Expert Consultation Prompt

## Purpose
Get comprehensive domain knowledge for your platform before writing any code.

## When to Use
- At the very start of your project (Day 1)
- When entering a new domain with limited knowledge
- Before making architectural decisions

## Prompt Template

```
I'm building a [PLATFORM_TYPE] like [EXAMPLE_PLATFORM]. I have limited
domain knowledge. Act as my domain expert consultant.

Give me:
1. Complete list of ALL user types/roles in such a platform
2. For each role, list every panel/dashboard they need
3. For each panel, list every feature
4. Regulatory/compliance requirements by region
5. Security requirements (this is [DOMAIN_TYPE])
6. Industry-standard workflows (e.g., KYC, trading, withdrawals)

Format as a hierarchical breakdown I can use as requirements.
```

## Example Usage

### Crypto Exchange Example
```
I'm building a crypto exchange platform like Binance. I have limited
domain knowledge. Act as my domain expert consultant.

Give me:
1. Complete list of ALL user types/roles in such a platform
2. For each role, list every panel/dashboard they need
3. For each panel, list every feature
4. Regulatory/compliance requirements by region
5. Security requirements (this is financial)
6. Industry-standard workflows (KYC, trading, withdrawals)

Format as a hierarchical breakdown I can use as requirements.
```

### E-commerce Platform Example
```
I'm building an e-commerce marketplace like Amazon. I have limited
domain knowledge. Act as my domain expert consultant.

Give me:
1. Complete list of ALL user types/roles in such a platform
2. For each role, list every panel/dashboard they need
3. For each panel, list every feature
4. Regulatory/compliance requirements by region
5. Security requirements (this is e-commerce with payments)
6. Industry-standard workflows (order fulfillment, returns, disputes)

Format as a hierarchical breakdown I can use as requirements.
```

## Expected Output
- Comprehensive user role matrix
- Panel/dashboard breakdown
- Feature lists per panel
- Compliance requirements
- Security standards
- Workflow diagrams

## What to Do with Results
1. Save output to `docs/research/domain-analysis.md`
2. Review and validate with industry experts if possible
3. Use as foundation for PLATFORM_MAP document
4. Reference throughout development

## Follow-up Prompts
After getting initial response, ask:
- "What features did I not ask about that are critical?"
- "What are the top 5 mistakes new platforms in this domain make?"
- "What scalability challenges should I plan for from day 1?"
