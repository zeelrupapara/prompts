# Documentation Review and Update Prompt

## Purpose
Ensure documentation stays synchronized with code implementation.

## When to Use
- After feature implementation
- Before creating pull request
- During documentation sprints
- When onboarding new developers

## Prompt Template

```
Review and update documentation for [Feature Name] implementation.

Context:
- Feature specification: docs/features/[feature-name].md
- Implementation files: [list files]
- Current documentation: [list docs to review]

Tasks:

1. Verify Documentation Accuracy
   - Compare docs with actual implementation
   - Identify discrepancies
   - Flag outdated information

2. Update API Documentation
   - Update OpenAPI specification
   - Add request/response examples
   - Document error responses
   - Update authentication requirements

3. Update Code Documentation
   - Add/update function docstrings
   - Document complex algorithms
   - Add usage examples
   - Document edge cases

4. Update Architecture Documentation
   - Update architecture diagrams if structure changed
   - Document new dependencies
   - Update data flow diagrams

5. Update User Documentation
   - Update user guides
   - Add new feature documentation
   - Update screenshots/examples
   - Update FAQs

6. Create/Update README
   - Update feature list
   - Update setup instructions
   - Update configuration options
   - Update troubleshooting section

Provide:
- List of documentation updates needed
- Updated documentation content
- Identification of missing documentation
```

## Example Usage

### After Feature Implementation
```
Review and update all documentation for User Registration feature.

Implementation files:
- internal/domain/user.go
- internal/service/user_service.go
- internal/handler/user_handler.go

Current documentation:
- docs/API.md
- docs/api/openapi.yaml
- docs/features/user-registration.md
- README.md

Tasks:

1. Update OpenAPI Specification
   - Add POST /api/v1/users/register endpoint
   - Add GET /api/v1/users/verify endpoint
   - Include all request/response schemas
   - Document all error codes
   - Add code examples

2. Update API Documentation
   - Add registration flow diagram
   - Document email verification process
   - Add troubleshooting section

3. Update Code Comments
   - Document UserService.RegisterUser method
   - Document password hashing logic
   - Document token generation
   - Add examples to public functions

4. Update README
   - Add "User Registration" to features list
   - Update environment variables (EMAIL_SERVICE_URL, etc.)
   - Add setup instructions for email service
   - Update development setup

5. Create Migration Guide
   - Document database migrations
   - Document environment variable changes
   - Document API changes (if any)

6. Update Architecture Docs
   - Add User Service to architecture diagram
   - Document email service integration
   - Update data flow diagrams

Produce complete, accurate documentation ready for users and developers.
```

## Expected Output

### Updated OpenAPI Spec
```yaml
paths:
  /api/v1/users/register:
    post:
      summary: Register a new user account
      description: |
        Creates a new user account with email and password.
        Sends a verification email to the provided email address.
        User must verify email before they can log in.

      tags:
        - Users
        - Authentication

      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required:
                - email
                - password
                - agreedToTerms
              properties:
                email:
                  type: string
                  format: email
                  maxLength: 255
                  example: "user@example.com"
                password:
                  type: string
                  format: password
                  minLength: 8
                  maxLength: 128
                  example: "SecurePass123!"
                agreedToTerms:
                  type: boolean
                  example: true
                captchaToken:
                  type: string
                  description: CAPTCHA verification token

            examples:
              validRegistration:
                summary: Valid registration request
                value:
                  email: "user@example.com"
                  password: "SecurePass123!"
                  agreedToTerms: true
                  captchaToken: "03AGdBq24..."

      responses:
        '201':
          description: User created successfully
          content:
            application/json:
              schema:
                type: object
                properties:
                  userId:
                    type: string
                    format: uuid
                  email:
                    type: string
                  status:
                    type: string
                    enum: [pending_verification]
                  message:
                    type: string
              example:
                userId: "550e8400-e29b-41d4-a716-446655440000"
                email: "user@example.com"
                status: "pending_verification"
                message: "Verification email sent to user@example.com"

        '400':
          description: Invalid request
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              examples:
                invalidEmail:
                  summary: Invalid email format
                  value:
                    error:
                      code: "INVALID_EMAIL"
                      message: "Please enter a valid email address"
                weakPassword:
                  summary: Weak password
                  value:
                    error:
                      code: "WEAK_PASSWORD"
                      message: "Password must meet complexity requirements"
                      details:
                        - "At least 8 characters"
                        - "At least one uppercase letter"
                        - "At least one number"
                        - "At least one special character"

        '409':
          description: Email already registered
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                error:
                  code: "USER_EXISTS"
                  message: "An account with this email already exists"

        '429':
          description: Rate limit exceeded
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              example:
                error:
                  code: "RATE_LIMIT"
                  message: "Too many registration attempts"
                  retryAfter: 3600

      security: []  # Public endpoint

      x-code-samples:
        - lang: 'cURL'
          source: |
            curl -X POST https://api.example.com/api/v1/users/register \
              -H "Content-Type: application/json" \
              -d '{
                "email": "user@example.com",
                "password": "SecurePass123!",
                "agreedToTerms": true
              }'

        - lang: 'JavaScript'
          source: |
            const response = await fetch('https://api.example.com/api/v1/users/register', {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify({
                email: 'user@example.com',
                password: 'SecurePass123!',
                agreedToTerms: true
              })
            });
            const data = await response.json();

        - lang: 'Python'
          source: |
            import requests

            response = requests.post(
                'https://api.example.com/api/v1/users/register',
                json={
                    'email': 'user@example.com',
                    'password': 'SecurePass123!',
                    'agreedToTerms': True
                }
            )
            data = response.json()
```

### Updated README Section
```markdown
## User Registration

### Overview
The platform supports email-based user registration with email verification.

### Registration Flow
1. User submits email and password
2. System validates inputs and creates account (status: pending)
3. Verification email sent
4. User clicks verification link
5. Account activated (status: active)
6. User can log in

### Environment Variables

Add these to your `.env` file:

```bash
# Email Service
EMAIL_SERVICE_URL=https://api.sendgrid.com/v3
EMAIL_API_KEY=your_sendgrid_api_key
EMAIL_FROM=noreply@example.com
EMAIL_FROM_NAME=Example Platform

# User Service
USER_VERIFICATION_EXPIRY=24h  # Token expiry (default: 24 hours)
PASSWORD_BCRYPT_COST=12       # Bcrypt cost factor (default: 12)
REGISTRATION_RATE_LIMIT=5     # Per hour per IP (default: 5)
```

### Development Setup

1. Start dependencies:
```bash
docker-compose up -d postgres redis
```

2. Run migrations:
```bash
make migrate-up
```

3. Start email service (development only):
```bash
# Uses Mailhog for local email testing
docker-compose up -d mailhog
# View emails at http://localhost:8025
```

4. Start server:
```bash
make run
```

### API Usage

#### Register a User
```bash
curl -X POST http://localhost:8080/api/v1/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "SecurePass123!",
    "agreedToTerms": true
  }'
```

**Response** (201 Created):
```json
{
  "userId": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "status": "pending_verification",
  "message": "Verification email sent to user@example.com"
}
```

#### Verify Email
Check Mailhog (http://localhost:8025) for verification link, then:
```bash
curl "http://localhost:8080/api/v1/users/verify?token=YOUR_TOKEN"
```

### Password Requirements
- Minimum 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character (!@#$%^&*)

### Troubleshooting

**Verification email not received?**
- Check spam folder
- Verify EMAIL_SERVICE_URL and EMAIL_API_KEY are set
- In development, check Mailhog at http://localhost:8025
- Check application logs for email sending errors

**"Email already exists" error?**
- Email is already registered
- Try password reset instead
- Contact support if you don't have access to the email

**Rate limit exceeded?**
- Maximum 5 registration attempts per hour per IP
- Wait 1 hour or try from different network
- Contact support if legitimate issue

### Testing

Run tests:
```bash
# Unit tests
make test

# Integration tests
make test-integration

# With coverage
make test-coverage
```
```

### Code Documentation Example
```go
// Package service provides business logic for user management.
package service

// UserService handles user-related operations including registration,
// authentication, and profile management.
type UserService interface {
    // RegisterUser creates a new user account and sends a verification email.
    //
    // The password is hashed using bcrypt with cost factor 12 before storage.
    // A verification token is generated and emailed to the user.
    // The user account is created in 'pending' status until email is verified.
    //
    // Returns the created user and nil error on success.
    // Returns nil and error if:
    //   - Email already exists (ErrUserExists)
    //   - Email is invalid (ErrInvalidEmail)
    //   - Password is weak (ErrWeakPassword)
    //   - Email service fails (error wrapped with context)
    //
    // Example:
    //   user, err := svc.RegisterUser(ctx, CreateUserRequest{
    //       Email: "user@example.com",
    //       Password: "SecurePass123!",
    //   })
    //   if errors.Is(err, service.ErrUserExists) {
    //       // Handle duplicate email
    //   }
    RegisterUser(ctx context.Context, req CreateUserRequest) (*domain.User, error)

    // VerifyEmail activates a user account using the verification token.
    //
    // The token must be valid and not expired (24 hour expiry).
    // Upon successful verification:
    //   - User status changed to 'active'
    //   - Token marked as used
    //   - User can now log in
    //
    // Returns nil on success.
    // Returns error if:
    //   - Token is invalid or expired (ErrInvalidToken)
    //   - Token already used (ErrTokenUsed)
    //   - User not found (ErrUserNotFound)
    VerifyEmail(ctx context.Context, token string) error
}
```

## Documentation Checklist

### API Documentation
- [ ] OpenAPI spec updated
- [ ] All endpoints documented
- [ ] Request schemas defined
- [ ] Response schemas defined
- [ ] Error responses documented
- [ ] Authentication requirements specified
- [ ] Rate limits documented
- [ ] Code examples provided (cURL, JavaScript, Python)

### Code Documentation
- [ ] Public packages have package docs
- [ ] Public types have doc comments
- [ ] Public functions have doc comments
- [ ] Complex algorithms explained
- [ ] Edge cases documented
- [ ] Examples provided where helpful
- [ ] Return values and errors documented

### User Documentation
- [ ] Feature overview written
- [ ] User guides updated
- [ ] Configuration documented
- [ ] Environment variables listed
- [ ] Setup instructions updated
- [ ] Troubleshooting section added
- [ ] Examples provided

### Architecture Documentation
- [ ] Architecture diagrams updated
- [ ] New components added to diagrams
- [ ] Data flow diagrams updated
- [ ] Integration points documented
- [ ] Dependencies documented
- [ ] ADRs created for decisions

### Developer Documentation
- [ ] README updated
- [ ] Development setup instructions current
- [ ] Testing instructions provided
- [ ] Deployment guide updated
- [ ] Migration guide (if needed)
- [ ] Contribution guidelines updated

## Follow-up Prompts

### Generate Missing Documentation
```
The [Feature Name] implementation is missing user documentation.

Create comprehensive user documentation including:
1. Feature overview and benefits
2. Step-by-step usage guide with screenshots
3. Configuration options explained
4. Common use cases and examples
5. Troubleshooting section
6. FAQ

Format for non-technical users. Use clear language and examples.
```

### Create Architecture Diagrams
```
Create architecture diagrams for the [Feature Name] implementation.

Generate Mermaid diagrams for:
1. High-level component diagram
2. Data flow diagram
3. Sequence diagram for main user flow
4. Database schema diagram

Based on files: [list files]
```

### Generate API Examples
```
Generate comprehensive API usage examples for [Endpoint].

Create examples in:
- cURL
- JavaScript (fetch and axios)
- Python (requests)
- Go
- Java

Include:
- Basic usage
- With authentication
- Error handling
- Pagination (if applicable)
```
