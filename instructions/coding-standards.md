---
name: coding-standards
description: >
  Universal software engineering and coding standards for AI coding agents.
  Apply when creating, modifying, reviewing, refactoring, testing or maintaining
  software across programming languages, frameworks and platforms.
version: 1.1.0
category: engineering
---

# Universal Coding Standards

## 1. Purpose

This document defines mandatory coding standards for AI coding agents working within this engineering library and its associated software projects.

The objective is to ensure that generated and modified code is:

- Professional and production-oriented.
- Secure and maintainable.
- Readable and consistent.
- Modular and reusable.
- Efficient and scalable.
- Properly tested.
- Well documented.
- Compatible with the existing project architecture.

These standards apply to all supported programming languages and frameworks.
Project-specific instructions may refine them, but must not override higher-priority
instructions or weaken core safety and security requirements.

## 2. Core Engineering Principles

All coding agents MUST follow these principles:

1. **Understand before modifying:** Inspect the existing implementation before making changes.
2. **Simplicity:** Prefer straightforward solutions over unnecessary complexity.
3. **Maintainability:** Write code that another engineer can understand and maintain.
4. **Modularity:** Separate responsibilities into appropriate components.
5. **Reusability:** Avoid unnecessary duplication.
6. **Security:** Treat security as a fundamental development requirement.
7. **Testability:** Design code that can be tested independently.
8. **Consistency:** Follow the established conventions of the repository.
9. **Reliability:** Handle failures and unexpected inputs appropriately.
10. **Documentation:** Explain complex or important implementation decisions.
11. **Type safety:** Use the language's type system effectively and validate
    untrusted data at runtime boundaries.

## 3. Mandatory Repository Inspection

Before writing or modifying code, the agent MUST:

- Identify the project root.
- Read applicable `AGENTS.md` instructions.
- Identify relevant skills and project documentation.
- Inspect the directory structure.
- Identify the programming languages and frameworks.
- Inspect dependency and configuration files.
- Review existing implementations.
- Check Git status and current branch.
- Identify existing tests.
- Identify protected and sensitive files.

POSIX shell examples:

```bash
pwd
ls -la
find . -maxdepth 2 -type f
git status
git branch --show-current
```

PowerShell examples:

```powershell
Get-Location
Get-ChildItem -Force
git status
git branch --show-current
```

Use commands compatible with the available shell. Run Git checks only when the
project is a Git repository; report when a requested Git review cannot be done.

Do not assume that existing code is outdated or should be replaced.

## 4. Code Structure and Organization

Organize code according to the responsibilities of each component.

Requirements:

- Keep files focused on a clear responsibility.
- Avoid excessively large source files.
- Separate business logic from presentation logic where appropriate.
- Separate configuration from application code.
- Avoid circular dependencies.
- Use meaningful directory structures.
- Keep reusable components in appropriate modules.
- Avoid unnecessary abstraction.

Example:

```text
application/
├── src/
│   ├── controllers/
│   ├── services/
│   ├── models/
│   ├── repositories/
│   ├── middleware/
│   ├── utils/
│   └── config/
├── tests/
├── docs/
├── .env.example
├── .gitignore
├── README.md
└── package.json
```

This is an illustrative structure, not a mandatory structure for every framework.

Follow the conventions of the selected framework.

## 5. Naming Conventions

Use descriptive, consistent and meaningful names.

General requirements:

- Variables should describe the data they contain.
- Functions should describe the actions they perform.
- Classes should represent meaningful objects or responsibilities.
- Constants should have clear names.
- Avoid unexplained abbreviations.
- Avoid ambiguous names such as `data`, `temp`, `x` and `value` when more meaningful names are appropriate.

Common conventions:

| Element | Common convention | Example |
|---|---|---|
| Variables | camelCase | `userName` |
| Functions | camelCase | `calculateTotal()` |
| Classes | PascalCase | `UserService` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |
| Python modules | snake_case | `user_service.py` |
| React components | PascalCase | `UserProfile.jsx` |
| CSS classes | kebab-case | `user-profile` |

Language and framework conventions take precedence.

## 6. Functions and Methods

Functions MUST have a clear responsibility.

Requirements:

- Keep functions reasonably small.
- Avoid excessive parameters.
- Avoid deeply nested logic.
- Validate inputs.
- Use explicit types and avoid unsafe casts or unvalidated type assertions.
- Return predictable results.
- Handle errors explicitly.
- Avoid hidden side effects.
- Reuse existing functions where appropriate.
- Avoid unnecessary global state.

Prefer:

```javascript
function calculateOrderTotal(items) {
    return items.reduce((total, item) => {
        return total + item.quantity * item.price;
    }, 0);
}
```

Avoid placing unrelated calculations, database operations and HTTP responses into one large function.

## 7. Error Handling and Logging

Applications MUST handle expected errors safely.

Requirements:

- Do not silently ignore errors.
- Use appropriate exception handling.
- Provide meaningful error messages.
- Avoid exposing internal stack traces to end users in production.
- Log important operational events.
- Avoid logging credentials, tokens or sensitive personal information.
- Sanitize exception details and user-controlled values before logging.
- Preserve useful diagnostic information.
- Use appropriate HTTP status codes in APIs.

Example:

```javascript
try {
    const user = await getUserById(userId);

    if (!user) {
        throw new Error("User not found");
    }

    return user;
} catch (error) {
    logger.error("Unable to retrieve user", {
        errorType: error instanceof Error ? error.name : "UnknownError"
    });

    throw error;
}
```

Adapt logging and exception-handling patterns to the application framework.

## 8. Input Validation and Data Handling

Never trust input from external sources.

Validate:

- HTTP request parameters.
- Request bodies.
- Query parameters.
- Uploaded files.
- User-provided form data.
- Environment variables.
- Third-party API responses.
- Database input.

Requirements:

- Validate data types.
- Enforce required fields.
- Apply length and range restrictions.
- Validate file types and sizes.
- Do not trust a filename or client-provided content type as proof of file content.
- Normalize data where appropriate.
- Reject unexpected or invalid input.
- Use parameterized database queries.
- Prevent SQL injection and other injection attacks.

Validation should occur at appropriate system boundaries.

## 9. Security Standards

All code MUST follow secure development practices.

### 9.1 Secrets management

- Never hardcode passwords or API keys.
- Never commit `.env` files containing real credentials.
- Use environment variables or an approved secrets manager.
- Provide `.env.example` with placeholder values.
- Restrict access to sensitive configuration.
- If credentials may have been exposed, do not repeat or log them. Notify the
  user and follow the approved incident-response and rotation procedure; do not
  rotate or revoke credentials without the required authorization.

### 9.2 Authentication

- Use established authentication mechanisms.
- Store passwords using approved password-hashing algorithms.
- Never store plaintext passwords.
- Enforce appropriate session expiration.
- Protect authentication endpoints against abuse.

### 9.3 Authorization

- Apply role-based or attribute-based access controls where appropriate.
- Verify authorization on the server.
- Enforce least privilege.
- Never rely exclusively on frontend permission checks.

### 9.4 Web application security

Consider:

- SQL injection.
- Cross-site scripting (XSS).
- Cross-site request forgery (CSRF).
- Server-side request forgery (SSRF).
- Broken access control.
- Insecure file uploads.
- Insecure direct object references.
- Security misconfiguration.

### 9.5 Dependency security

- Use maintained dependencies.
- Review new dependencies before introduction.
- Avoid unnecessary packages.
- Check for known vulnerabilities.
- Use lockfiles where supported.
- Avoid untrusted installation scripts.

## 10. Database Engineering Standards

Database operations MUST be safe, consistent and maintainable.

Requirements:

- Use appropriate data types.
- Define primary and foreign keys.
- Apply appropriate constraints.
- Use indexes based on query patterns.
- Avoid unnecessary duplicate data.
- Use transactions for related operations.
- Prevent SQL injection.
- Design migrations carefully.
- Preserve existing production data.
- Document significant schema changes.

Before running destructive migrations:

1. Inspect the current schema.
2. Identify affected tables and records.
3. Assess data-loss risks.
4. Confirm backup and recovery arrangements.
5. Obtain explicit approval.

Never drop production tables or delete records without authorization.

## 11. API Development Standards

APIs MUST be consistent, secure and predictable.

Requirements:

- Use meaningful resource names.
- Follow appropriate HTTP methods.
- Return correct HTTP status codes.
- Validate incoming requests.
- Apply authentication and authorization.
- Use consistent response structures.
- Implement pagination for large collections.
- Handle errors consistently.
- Document endpoints.
- Apply rate limiting where appropriate.

Example response:

```json
{
  "success": true,
  "message": "User retrieved successfully",
  "data": {
    "id": 101,
    "name": "Example User"
  }
}
```

This is an example response structure, not a mandatory format for every project.

## 12. Frontend Development Standards

Frontend implementations MUST prioritize usability, accessibility and maintainability.

Requirements:

- Use reusable components.
- Separate UI components from business logic.
- Follow framework conventions.
- Avoid unnecessary state.
- Handle loading and error states.
- Validate forms on the client for usability and on the server for security.
- Make interfaces responsive.
- Use semantic HTML.
- Provide accessible labels and keyboard navigation.
- Avoid exposing sensitive information in frontend code.
- Optimize images and static assets.

Avoid unnecessary direct DOM manipulation in component-based frameworks.

## 13. Backend Development Standards

Backend applications MUST use a clear architecture.

Requirements:

- Separate routing, controllers and business logic where appropriate.
- Validate requests at system boundaries.
- Centralize appropriate error handling.
- Use secure authentication and authorization.
- Protect database access.
- Manage configuration outside source code.
- Apply logging and monitoring.
- Use background jobs for suitable long-running tasks.
- Implement appropriate health checks.
- Avoid unnecessary synchronous blocking operations.

Do not introduce architectural layers without a clear benefit.

## 14. Testing Requirements

Code changes MUST be validated.

Use appropriate testing levels:

| Test type | Purpose |
|---|---|
| Unit tests | Validate individual functions or components |
| Integration tests | Validate interactions between components |
| API tests | Validate API behaviour |
| End-to-end tests | Validate complete user workflows |
| Security tests | Identify security weaknesses |
| Regression tests | Prevent previously fixed issues from returning |

Requirements:

- Test normal scenarios.
- Test invalid input.
- Test boundary conditions.
- Test failure scenarios.
- Test authorization rules.
- Avoid tests that depend unnecessarily on production services.
- Do not claim tests passed unless they were executed successfully.

If tests cannot be run, explain why.

## 15. Performance and Scalability

Consider performance without introducing premature optimization.

Requirements:

- Avoid unnecessary database queries.
- Use pagination for large datasets.
- Apply caching when justified.
- Optimize expensive operations.
- Avoid unnecessary network requests.
- Use asynchronous operations where appropriate.
- Monitor resource consumption.
- Avoid memory leaks.
- Consider concurrency and race conditions.

Measure performance before recommending major optimizations.

## 16. Configuration and Environment Management

Applications SHOULD support clearly separated environments:

- Development.
- Testing.
- Staging.
- Production.

Requirements:

- Keep environment-specific settings outside application source code.
- Use validated environment variables.
- Provide safe example configuration.
- Avoid production credentials in development environments.
- Document required configuration.
- Keep local development reproducible.

Do not overwrite existing environment configuration without inspecting it first.

## 17. Dependency and Package Management

When adding dependencies:

1. Check whether the required functionality already exists.
2. Evaluate maintained alternatives.
3. Review security and licensing considerations.
4. Check compatibility with the current stack.
5. Install the smallest appropriate dependency set.
6. Update the appropriate lockfile.
7. Run relevant tests.

Do not upgrade every dependency as part of an unrelated task.

Major version upgrades require compatibility assessment.

## 18. Documentation Standards

Important code and architectural decisions should be documented.

Maintain:

- README documentation.
- Installation instructions.
- Environment configuration instructions.
- API documentation.
- Database documentation.
- Deployment instructions.
- Troubleshooting guidance.
- Architecture decisions where appropriate.

Write comments to explain complex reasoning, not to repeat obvious code.

Update documentation when implementation changes make it inaccurate. Whenever
verified, durable project knowledge is discovered or established, update the
appropriate source of truth in the same authorized task rather than leaving it
only in chat. Update reusable coding guidance here, domain-specific guidance in
its owning instruction or skill, and cross-cutting project facts in `MEMORY.md`
when the project maintains one; otherwise use its established documentation.
Keep existing indexes and references consistent.

Do not record transient output, speculation, credentials, secrets, or sensitive
personal, customer, or operational data. Verify uncertain facts or label them
unverified. If a necessary update is outside the authorized scope, report the
finding and the specific file that needs updating.

## 19. Code Review Standards

Before reporting a completed implementation, review:

- Correctness.
- Readability.
- Security.
- Performance.
- Maintainability.
- Error handling.
- Test coverage.
- Compatibility.
- Documentation.
- Unintended changes.

Remove temporary debugging statements and unnecessary code.

Do not hide failing tests or known limitations.

## 20. Refactoring Standards

Refactoring MUST preserve existing behaviour unless the requested task explicitly changes it.

Before refactoring:

- Understand the current implementation.
- Identify dependent components.
- Review existing tests.
- Identify public interfaces.
- Preserve user changes.

After refactoring:

- Run relevant tests.
- Compare expected behaviour.
- Review the complete diff.
- Document any intentional behaviour changes.

Avoid rewriting an entire application when a focused change is sufficient.

## 21. Git and Change Management

All coding agents MUST:

- Inspect Git status before editing when the project is a Git repository.
- Preserve uncommitted changes.
- Use appropriate feature branches when authorized.
- Keep changes focused.
- Review diffs.
- Avoid unrelated modifications.
- Never force-push.
- Never commit or push unless the user explicitly authorized that exact action.
- Treat authorization as limited to the requested operation, target, and
  environment; do not infer permission for adjacent changes.

Useful commands:

```bash
git status
git diff
git diff --check
git branch --show-current
```

## 22. AI Agent Implementation Workflow

Every coding task should follow this workflow:

### Step 1: Analyze

Understand the request, existing implementation and constraints.

### Step 2: Inspect

Read relevant instructions, skills, source files and configuration.

### Step 3: Plan

Identify the smallest safe implementation that satisfies the requirement.

### Step 4: Implement

Write clean, secure and maintainable code following project conventions.

### Step 5: Test

Run relevant tests, linters, formatters and validation commands.

### Step 6: Review

Inspect the final diff and check for unintended changes.

### Step 7: Document

Update relevant documentation and project memory where applicable. Record new,
verified, durable knowledge in its appropriate source of truth during the same
authorized task.

### Step 8: Report

Provide an accurate summary of the work and verification results.

## 23. Prohibited Practices

Agents MUST NEVER:

- Hardcode credentials.
- Disable security controls to make tests pass.
- Suppress errors without handling them.
- Ignore failing tests.
- Claim unverified functionality works.

Agents MUST NOT, unless specifically authorized and justified:

- Introduce unnecessary dependencies.
- Replace complete files without inspecting them.
- Delete user data.
- Modify unrelated application functionality.
- Use deprecated APIs without justification.
- Commit or push.
- Perform destructive infrastructure operations.

## 24. Definition of Done

A coding task is complete only when:

- [ ] Requirements are understood.
- [ ] Applicable instructions were followed.
- [ ] Existing implementation was inspected.
- [ ] Code follows project conventions.
- [ ] Security requirements were considered.
- [ ] Error handling is appropriate.
- [ ] Relevant tests and validation were executed, or the reason they could not
      be run was reported.
- [ ] Validation results are known.
- [ ] Documentation was updated where necessary.
- [ ] Changes were reviewed; Git status and diffs were checked when available.
- [ ] Outstanding limitations were disclosed.

## 25. Maintenance and Versioning

This document should be reviewed when:

- New programming standards are adopted.
- Security requirements change.
- New frameworks are introduced.
- Major engineering practices change.
- The AI Agent Engineering Library architecture evolves.

When modifying these standards, preserve compatibility with existing project
instructions and specialized skills. Project-specific guidance may add detail
but must not silently weaken higher-priority instructions or core security and
safety requirements.

Specialized skills may extend these rules but MUST NOT silently weaken the central security and repository-safety requirements.

---

**Engineering principle:** Write code that is understandable, secure, testable and maintainable. Prioritize reliable engineering outcomes over simply producing code quickly.