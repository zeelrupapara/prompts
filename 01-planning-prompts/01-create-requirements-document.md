# Create Software Requirements Specification (SRS)

## Purpose
Convert research findings into a formal, structured requirements document.

## When to Use
- Day 4-5 of research phase
- After completing domain research and competitive analysis
- Before architecture design begins

## Prompt Template

```
Based on this research [paste your research findings], create a formal
Software Requirements Specification (SRS) document covering:

1. Functional Requirements
   - Organized by module/feature
   - Each requirement numbered (FR-001, FR-002, etc.)
   - Clear acceptance criteria for each

2. Non-Functional Requirements
   - Performance requirements
   - Scalability requirements
   - Availability/reliability
   - Maintainability
   - Usability

3. Security Requirements
   - Authentication requirements
   - Authorization requirements
   - Data protection requirements
   - Compliance requirements

4. Performance Requirements
   - Response time requirements
   - Throughput requirements
   - Concurrent user requirements
   - Data volume requirements

5. Compliance Requirements
   - Regulatory compliance
   - Industry standards
   - Audit requirements
   - Data retention requirements

6. Constraints
   - Technical constraints
   - Business constraints
   - Timeline constraints
   - Budget constraints

Format as a structured document I can use throughout development.
Reference industry standards where applicable.
```

## Example Usage

### For Crypto Exchange
```
Based on the research I've conducted on cryptocurrency exchanges,
create a formal Software Requirements Specification (SRS) document:

[Paste your domain research, competitive analysis, and deep research findings]

Structure the SRS with:

1. Functional Requirements by Module
   - User Management (FR-UM-001, FR-UM-002...)
   - Trading (FR-TR-001, FR-TR-002...)
   - Wallet Management (FR-WM-001...)
   - KYC/AML (FR-KYC-001...)
   - Admin Panel (FR-AP-001...)

2. Non-Functional Requirements
   - Performance: 100K concurrent users, <100ms trade execution
   - Scalability: Horizontal scaling to 1M users
   - Availability: 99.99% uptime
   - Security: SOC 2 Type II compliance

3. Security Requirements
   - Multi-factor authentication required
   - Cold storage for 90%+ of funds
   - End-to-end encryption for sensitive data
   - Regular penetration testing

4. Compliance Requirements
   - FinCEN MSB registration (US)
   - Travel Rule compliance
   - KYC/AML procedures
   - Transaction reporting >$10K

Format as a formal SRS document with numbered requirements,
priorities (P0/P1/P2), and clear acceptance criteria.
```

## Expected Output Structure

```markdown
# Software Requirements Specification
## [Platform Name]

### 1. Introduction
#### 1.1 Purpose
#### 1.2 Scope
#### 1.3 Definitions and Acronyms
#### 1.4 References

### 2. Overall Description
#### 2.1 Product Perspective
#### 2.2 Product Functions
#### 2.3 User Classes and Characteristics
#### 2.4 Operating Environment
#### 2.5 Design and Implementation Constraints

### 3. Functional Requirements

#### 3.1 User Management
**FR-UM-001**: User Registration
- Priority: P0
- Description: System shall allow users to register with email and password
- Acceptance Criteria:
  * Email validation performed
  * Password meets complexity requirements (8+ chars, mixed case, number, special char)
  * Verification email sent
  * User account created in pending state
- Dependencies: Email service

**FR-UM-002**: Email Verification
- Priority: P0
- Description: System shall verify user email addresses
- Acceptance Criteria:
  * Verification link expires in 24 hours
  * Account activated upon verification
  * Re-send verification option available
- Dependencies: FR-UM-001

[Continue for all functional requirements...]

### 4. Non-Functional Requirements

#### 4.1 Performance Requirements
**NFR-PERF-001**: API Response Time
- All API endpoints shall respond within 500ms for p95
- Trade execution shall complete within 100ms for p95

**NFR-PERF-002**: Concurrent Users
- System shall support 100,000 concurrent users
- System shall maintain performance under load

#### 4.2 Security Requirements
**NFR-SEC-001**: Authentication
- All users must authenticate before accessing protected resources
- Session timeout after 30 minutes of inactivity
- Support for multi-factor authentication

[Continue for all NFR categories...]

### 5. External Interface Requirements
#### 5.1 User Interfaces
#### 5.2 Hardware Interfaces
#### 5.3 Software Interfaces
#### 5.4 Communication Interfaces

### 6. Appendices
```

## What to Do with Results
1. Save to `docs/REQUIREMENTS.md`
2. Review with stakeholders
3. Create traceability matrix
4. Use as input for architecture design
5. Reference during development
6. Update as requirements evolve

## Follow-up Prompts
- "Create a requirements traceability matrix linking requirements to features"
- "Prioritize requirements into MVP (P0), V1.1 (P1), and Future (P2)"
- "Identify dependencies between requirements"
- "Estimate effort for each requirement category"
