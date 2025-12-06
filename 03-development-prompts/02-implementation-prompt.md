# Feature Implementation Prompt

## Purpose
Get Claude Code to implement a feature autonomously based on specification.

## When to Use
- After feature specification is complete and approved
- When ready to write production code
- During sprint development

## Prompt Template for Claude Code

```
Implement [Feature Name] as specified in docs/features/[feature-name].md

Context:
- Read docs/ARCHITECTURE.md to understand system design
- Read docs/features/[feature-name].md for complete specification
- Follow existing patterns in /internal directory
- Reference docs/database/schema.md for data models

Requirements:
1. Database migrations (if needed)
2. Models/entities with proper validation
3. Repository layer with database operations
4. Service layer with business logic
5. API handlers with proper error handling
6. Unit tests (>80% coverage)
7. Integration tests for API endpoints
8. Updated API documentation (OpenAPI spec)

Standards:
- Follow [Go/TypeScript/Python] style guide
- Handle all errors explicitly
- Use structured logging
- Write table-driven tests
- Add security checks (auth, validation)
- Optimize database queries
- Add monitoring/metrics

Deliverables:
- [ ] All code implemented following spec
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Security review passed (self-review)
- [ ] Performance acceptable
- [ ] Ready for code review

Work autonomously. Ask clarifying questions if specification is ambiguous.
Update TASKS.md as you complete each deliverable.
```

## Example Usage

### Backend Feature Implementation
```
Implement User Registration feature as specified in
docs/features/user-registration.md

Context:
- Read docs/ARCHITECTURE.md (User Service section)
- Read docs/features/user-registration.md (complete spec)
- Follow patterns in /internal/service and /internal/handler
- Reference docs/database/schema.md

This is a critical security feature for a crypto exchange.

Create:
1. Database migrations
   - users table
   - verification_tokens table
   - Proper indexes

2. Domain models
   - internal/domain/user.go
   - Validation tags
   - JSON serialization tags

3. Repository layer
   - internal/repository/user_repository.go
   - Create, GetByEmail, GetByID, UpdateStatus methods
   - Token management methods

4. Service layer
   - internal/service/user_service.go
   - RegisterUser (with email sending)
   - VerifyEmail
   - Business logic and validations

5. API handlers
   - internal/handler/user_handler.go
   - POST /api/v1/users/register
   - GET /api/v1/users/verify
   - Proper error responses

6. Tests
   - Unit tests for service layer
   - Integration tests for API endpoints
   - Test all edge cases from spec
   - Mock external dependencies (email service)

7. Documentation
   - Update docs/api/openapi.yaml
   - Add handler documentation

Security requirements:
- Bcrypt password hashing (cost 12)
- Rate limiting (5 per hour per IP)
- Input validation and sanitization
- SQL injection prevention (parameterized queries)
- CAPTCHA verification
- Audit logging

Performance requirements:
- API response <500ms p95
- Database queries optimized
- Email sending async (don't block API response)

Work through this systematically. Run tests after each component.
Update TASKS.md as you complete each section.
```

### Frontend Feature Implementation
```
Implement User Registration UI as specified in
docs/features/user-registration.md (section 6: UI/UX Requirements)

Context:
- Read docs/design-system.md for components and tokens
- Read docs/API.md for API integration
- Follow patterns in /src/components
- Reference Figma designs: [link]

Create:
1. Components (Atomic Design)
   - src/components/atoms/Input
   - src/components/atoms/Button
   - src/components/molecules/PasswordStrengthMeter
   - src/components/organisms/RegistrationForm
   - src/pages/Register

2. Form handling
   - Use React Hook Form
   - Validation schema (Zod)
   - Client-side validation matching server rules
   - Error display

3. API integration
   - src/api/user.ts (API client)
   - src/hooks/useRegister.ts (React Query hook)
   - Loading states
   - Error handling
   - Success handling (redirect)

4. Responsive design
   - Mobile-first approach
   - Works on 320px to 4K
   - Touch-friendly

5. Accessibility
   - WCAG 2.1 AA compliance
   - Semantic HTML
   - Proper labels and ARIA attributes
   - Keyboard navigation
   - Screen reader friendly

6. Tests
   - Unit tests for all components
   - Integration tests for form submission
   - Accessibility tests (jest-axe)
   - Visual regression tests (Storybook)

7. Storybook stories
   - All component states
   - Interactive controls
   - Documentation

Requirements:
- TypeScript strict mode
- 100% accessible
- <2.5s LCP (Lighthouse)
- No console errors/warnings
- All design tokens used (no hardcoded colors)

Work systematically. Test each component as you build.
Verify accessibility with axe DevTools.
```

## For Complex Features (Multi-Part Implementation)

```
Implement Spot Trading feature (Part 1: Backend) as specified in
docs/features/spot-trading.md

This is a large feature. Implement in this order:

Phase 1: Core Trading Engine
1. Order models and validation
2. Order repository
3. Order matching engine (service layer)
4. Order placement API
5. Tests for matching engine logic

Phase 2: Real-time Updates
1. WebSocket server setup
2. Order book broadcasting
3. Trade notification system
4. Client subscription management

Phase 3: Advanced Order Types
1. Stop-loss orders
2. OCO (One-Cancels-Other)
3. Time-in-force options

Phase 4: Performance Optimization
1. Database query optimization
2. Caching layer (Redis)
3. Load testing and tuning

Start with Phase 1. Complete it fully (including tests) before moving to Phase 2.
Update TASKS.md after each phase.

For this session, focus on Phase 1 only.
```

## Working with Claude Code

### Starting Implementation
1. Ensure all docs are in place
2. Start Claude Code in project directory: `claude`
3. Paste the implementation prompt
4. Let Claude Code work autonomously
5. Review progress periodically

### Monitoring Progress
Claude Code will:
- Read all referenced documentation
- Create files following project structure
- Write tests alongside code
- Run tests to verify implementation
- Update documentation
- Create git commits (if requested)

### When to Intervene
- If specification is ambiguous, provide clarification
- If Claude Code asks questions, answer them
- If you notice deviation from spec, correct it
- If tests fail, help debug

## Quality Gates

Before marking feature complete, verify:

### Code Quality
- [ ] Follows project style guide
- [ ] No linter warnings
- [ ] No hardcoded secrets or credentials
- [ ] Proper error handling everywhere
- [ ] Structured logging in place
- [ ] Comments for complex logic only

### Testing
- [ ] Unit tests >80% coverage
- [ ] Integration tests pass
- [ ] E2E tests pass (if applicable)
- [ ] Performance tests pass
- [ ] Security tests pass
- [ ] All edge cases tested

### Documentation
- [ ] API documentation updated
- [ ] Code documented (public interfaces)
- [ ] README updated (if needed)
- [ ] Migration guide (if breaking changes)

### Security
- [ ] Input validation implemented
- [ ] Authentication checked
- [ ] Authorization enforced
- [ ] SQL injection prevented
- [ ] XSS prevented
- [ ] CSRF protection (if applicable)
- [ ] Rate limiting in place
- [ ] Audit logging added

### Performance
- [ ] Database queries optimized
- [ ] Indexes created
- [ ] Caching implemented (if needed)
- [ ] No N+1 queries
- [ ] Load tested

## Iterative Refinement Prompts

### After Initial Implementation
```
Review the [Feature Name] implementation for:
1. Code quality and style guide compliance
2. Test coverage gaps
3. Security vulnerabilities
4. Performance bottlenecks
5. Missing error handling

Provide a report and fix any issues found.
```

### Performance Optimization
```
Optimize the [Feature Name] implementation for performance:
1. Analyze database queries (use EXPLAIN)
2. Add indexes where needed
3. Implement caching strategy
4. Reduce unnecessary database calls
5. Optimize expensive computations

Run benchmarks before and after. Document improvements.
```

### Security Hardening
```
Perform security review of [Feature Name]:
1. Check all inputs are validated
2. Verify authentication/authorization
3. Test for injection vulnerabilities
4. Review error messages (no info leakage)
5. Verify audit logging
6. Check for race conditions

Fix any issues and provide security report.
```

## What to Do After Implementation

1. **Self-Review**: Review the generated code thoroughly
2. **Run Tests**: Ensure all tests pass locally
3. **Manual Testing**: Test the feature manually in dev environment
4. **Security Scan**: Run automated security tools
5. **Performance Test**: Verify performance requirements met
6. **Code Review**: Submit for team review
7. **Update Docs**: Ensure all documentation is current
8. **Deploy to Staging**: Test in staging environment
9. **QA Testing**: Have QA team verify
10. **Production Deploy**: Deploy when all gates pass
