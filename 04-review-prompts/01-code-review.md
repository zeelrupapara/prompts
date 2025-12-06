# Code Review Prompt

## Purpose
Get thorough code review from AI before human review.

## When to Use
- After feature implementation is complete
- Before creating pull request
- As first-pass review before team review

## Prompt Template

```
Review the [Feature Name] implementation for quality and compliance.

Files to review:
- [List all files involved]

Review for:

1. Code Quality
   - Style guide compliance ([Language] style guide)
   - Code organization and structure
   - Naming conventions
   - Code duplication (DRY principle)
   - Function/method complexity
   - Comments (appropriate, not excessive)

2. Best Practices
   - Design patterns used correctly
   - SOLID principles followed
   - Separation of concerns
   - Dependency injection
   - Error handling patterns
   - Logging practices

3. Performance
   - Database query optimization
   - N+1 query problems
   - Unnecessary loops or operations
   - Caching opportunities
   - Resource cleanup (connections, files)

4. Security
   - Input validation
   - Output sanitization
   - Authentication/authorization
   - SQL injection prevention
   - XSS prevention
   - Secrets handling
   - Error message information leakage

5. Testing
   - Test coverage adequacy (>80%)
   - Test quality (not just coverage)
   - Edge cases covered
   - Error scenarios tested
   - Mock usage appropriate

6. Documentation
   - Public API documented
   - Complex logic explained
   - README updated if needed
   - API spec updated

Provide:
- Issues found by severity (Critical/High/Medium/Low)
- Specific file:line locations
- Code examples showing the issue and fix
- Overall assessment (Ready/Needs Work)
```

## Example Usage

### Backend Code Review
```
@backend-developer

Review the User Registration implementation for quality.

Files to review:
- internal/domain/user.go
- internal/repository/user_repository.go
- internal/service/user_service.go
- internal/handler/user_handler.go
- internal/service/user_service_test.go
- test/integration/user_test.go

This is a security-critical feature for a crypto exchange.

Review for:
1. Code quality and Go style guide compliance
2. Error handling (all errors must be handled)
3. Security (password hashing, input validation)
4. Performance (database queries optimized)
5. Testing (edge cases, security scenarios)
6. Logging (structured, no sensitive data)

Be thorough. Assume this will handle millions of users.
Report any issues that could cause security breaches or downtime.

Provide a detailed review report with:
- Severity ratings
- Exact locations (file:line)
- Issue descriptions
- Remediation suggestions with code examples
- Overall recommendation (approve/request changes)
```

### Frontend Code Review
```
@frontend-developer

Review the Registration Form UI implementation.

Files to review:
- src/components/organisms/RegistrationForm/RegistrationForm.tsx
- src/components/molecules/PasswordStrengthMeter/PasswordStrengthMeter.tsx
- src/hooks/useRegister.ts
- src/api/user.ts
- src/components/organisms/RegistrationForm/RegistrationForm.test.tsx

Review for:
1. TypeScript usage (strict mode compliance)
2. React best practices (hooks, memoization)
3. Accessibility (WCAG 2.1 AA)
4. Performance (unnecessary re-renders, bundle size)
5. Security (XSS prevention, input sanitization)
6. Error handling and user feedback
7. Responsive design
8. Testing (user interactions, error states)

Check:
- All inputs are accessible
- Form is keyboard navigable
- Error messages are clear and helpful
- Loading states handled gracefully
- API errors displayed to user
- No sensitive data in localStorage
- Password strength meter works correctly

Provide detailed feedback with code examples.
```

## Expected Output Format

```markdown
# Code Review Report: [Feature Name]

**Reviewer**: [Agent Name]
**Date**: 2024-01-15
**Status**: ⚠️ Needs Work / ✅ Approved

## Summary
- Files Reviewed: 8
- Issues Found: 12
- Critical: 2
- High: 3
- Medium: 5
- Low: 2

## Critical Issues

### CRIT-001: SQL Injection Vulnerability
**Severity**: Critical
**File**: `internal/repository/user_repository.go:45`

**Issue**:
```go
query := fmt.Sprintf("SELECT * FROM users WHERE email = '%s'", email)
db.Query(query)
```

**Problem**: User input directly concatenated into SQL query, allowing SQL injection.

**Impact**: Attacker can extract entire database, delete data, or escalate privileges.

**Fix**:
```go
query := "SELECT * FROM users WHERE email = $1"
db.Query(query, email)
```

**Priority**: Must fix before deployment

---

### CRIT-002: Password Logged in Plain Text
**Severity**: Critical
**File**: `internal/service/user_service.go:78`

**Issue**:
```go
log.Info().Str("email", email).Str("password", password).Msg("user registering")
```

**Problem**: Plain text password logged, visible in log aggregation systems.

**Impact**: Password compromise, compliance violation.

**Fix**:
```go
log.Info().Str("email", email).Msg("user registering")
// Never log passwords
```

**Priority**: Must fix immediately

## High Issues

### HIGH-001: Missing Rate Limiting
**Severity**: High
**File**: `internal/handler/user_handler.go:30`

**Issue**: No rate limiting on registration endpoint.

**Problem**: Allows brute force attacks and spam registrations.

**Fix**:
```go
// Add rate limiting middleware
router.POST("/register", rateLimiter.Limit("5-H"), handler.Register)
```

---

### HIGH-002: Weak Password Hashing
**Severity**: High
**File**: `internal/service/user_service.go:92`

**Issue**:
```go
hash, _ := bcrypt.GenerateFromPassword([]byte(password), bcrypt.MinCost)
```

**Problem**: MinCost (4) is too weak for modern hardware.

**Fix**:
```go
hash, err := bcrypt.GenerateFromPassword([]byte(password), 12)
if err != nil {
    return fmt.Errorf("hash password: %w", err)
}
```

---

### HIGH-003: Error Information Leakage
**Severity**: High
**File**: `internal/handler/user_handler.go:55`

**Issue**:
```go
c.JSON(500, gin.H{"error": err.Error()})
```

**Problem**: Internal error details exposed to client (database errors, file paths, etc.)

**Fix**:
```go
log.Error().Err(err).Msg("registration failed")
c.JSON(500, gin.H{"error": "Internal server error"})
```

## Medium Issues

### MED-001: Missing Input Validation
**Severity**: Medium
**File**: `internal/service/user_service.go:65`

**Issue**: Email not validated on server side.

**Fix**: Add email validation before processing.

---

### MED-002: Missing Database Indexes
**Severity**: Medium
**File**: `migrations/001_create_users.sql`

**Issue**: No index on `created_at` column frequently used in queries.

**Fix**:
```sql
CREATE INDEX idx_users_created_at ON users(created_at);
```

---

### MED-003: N+1 Query Problem
**Severity**: Medium
**File**: `internal/service/user_service.go:120`

**Issue**: Loading user preferences in a loop.

**Fix**: Use a JOIN or batch query.

---

### MED-004: Missing Test Coverage
**Severity**: Medium
**File**: `internal/service/user_service_test.go`

**Issue**: Edge case not tested - email verification with expired token.

**Fix**: Add test case for expired token scenario.

---

### MED-005: Hardcoded Configuration
**Severity**: Medium
**File**: `internal/service/user_service.go:15`

**Issue**:
```go
const verificationExpiry = 24 * time.Hour
```

**Fix**: Move to configuration file for flexibility.

## Low Issues

### LOW-001: Inconsistent Error Messages
**Severity**: Low
**File**: Various

**Issue**: Some errors use "cannot", others use "unable to".

**Fix**: Standardize on one format.

---

### LOW-002: Unused Import
**Severity**: Low
**File**: `internal/handler/user_handler.go:5`

**Issue**: `fmt` imported but not used.

**Fix**: Remove unused import.

## Positive Observations

✅ Good separation of concerns (handler/service/repository)
✅ Comprehensive unit tests for service layer
✅ Proper use of structured logging
✅ Good error wrapping for context
✅ Database transactions used correctly
✅ Password complexity validation implemented

## Code Quality Metrics

- Cyclomatic Complexity: Avg 3.2 (Good - under 10)
- Test Coverage: 78% (Needs improvement - target 80%+)
- Code Duplication: 2% (Excellent)
- Comment Ratio: 8% (Good)

## Recommendations

1. **Must Fix Before Merge**:
   - CRIT-001: SQL Injection
   - CRIT-002: Password Logging
   - HIGH-001: Rate Limiting
   - HIGH-002: Weak Password Hashing
   - HIGH-003: Error Information Leakage

2. **Should Fix Before Merge**:
   - All Medium issues
   - Increase test coverage to 80%+

3. **Can Fix Later**:
   - Low issues (create tickets)

4. **Next Steps**:
   - Fix critical and high issues
   - Add missing test cases
   - Re-run security scan
   - Request another review

## Overall Assessment

**Status**: ⚠️ Request Changes

**Reasoning**: 2 critical security issues must be fixed before deployment.
Code quality is generally good, but security issues are blockers.

**Estimated Fix Time**: 2-4 hours

**Recommendation**: Fix critical and high issues, then re-submit for review.
```

## Follow-up Prompts

### After Fixes
```
Re-review the User Registration implementation after fixes.

Previous issues identified:
- [List issues]

Verify:
1. All critical issues resolved
2. All high issues resolved
3. Tests still passing
4. No new issues introduced
5. Test coverage improved

Provide updated review report.
```

### Focused Review
```
Perform security-focused review of [Feature Name]:
- Authentication implementation
- Authorization checks
- Input validation
- Output sanitization
- Cryptographic operations
- Session management
- Audit logging

Assume adversarial mindset. Try to find ways to break security.
```

### Performance Review
```
Perform performance review of [Feature Name]:
- Database query analysis (EXPLAIN plans)
- Caching strategy
- Algorithm complexity
- Memory usage
- Connection pooling
- Resource cleanup

Provide optimization recommendations with expected impact.
```

## Integration with Development Workflow

### Pre-Commit
Run quick automated checks:
- Linting
- Unit tests
- Code formatting

### Pre-PR
Use this code review prompt for thorough AI review

### Human Review
Human reviewers focus on:
- Business logic correctness
- Architecture decisions
- UX considerations
- Domain knowledge

AI catches:
- Code quality issues
- Security vulnerabilities
- Performance problems
- Best practice violations
