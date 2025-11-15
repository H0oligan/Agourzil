# CLAUDE.md - AI Assistant Guide for Agourzil

This document provides guidance for AI assistants (like Claude) working on the Agourzil codebase. It outlines the repository structure, development workflows, conventions, and best practices to follow.

## Repository Overview

**Repository**: H0oligan/Agourzil
**Status**: New/Early Stage Repository
**Last Updated**: 2025-11-15

This is currently a new repository. As the codebase evolves, this document should be updated to reflect the actual structure and conventions used.

## Codebase Structure

```
Agourzil/
├── .git/                 # Git repository data
└── CLAUDE.md            # This file
```

### Expected Future Structure

As the project grows, typical structure might include:

```
Agourzil/
├── src/                 # Source code
├── tests/               # Test files
├── docs/                # Documentation
├── scripts/             # Build/deployment scripts
├── .github/             # GitHub workflows and templates
├── package.json         # Node.js dependencies (if applicable)
├── requirements.txt     # Python dependencies (if applicable)
├── README.md           # Project overview
└── CLAUDE.md           # This file
```

## Development Workflows

### Git Workflow

**Branching Strategy**:
- Main/Master branch: Production-ready code
- Feature branches: Use descriptive names (e.g., `feature/user-authentication`, `fix/login-bug`)
- Claude branches: AI-generated work uses branches prefixed with `claude/`

**Current Working Branch**: `claude/claude-md-mi0wp7glkj8x2z5a-016GgKweu9bfXPx8NJRuBGLj`

### Commit Guidelines

**Commit Message Format**:
```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks, dependency updates

**Examples**:
```
feat: add user authentication system

Implemented JWT-based authentication with login/logout endpoints.
Includes middleware for protected routes.

fix: resolve null pointer exception in data parser

docs: update API documentation for v2 endpoints
```

### Pull Request Process

1. **Create Feature Branch**: Branch off from main/master
2. **Develop**: Make changes with clear, atomic commits
3. **Test**: Ensure all tests pass before creating PR
4. **Document**: Update relevant documentation
5. **PR Description**: Include:
   - Summary of changes
   - Why changes were made
   - Testing performed
   - Related issues (if any)

## Code Conventions

### General Principles

1. **Readability**: Code should be self-documenting
2. **Consistency**: Follow existing patterns in the codebase
3. **Simplicity**: Prefer simple solutions over complex ones
4. **DRY**: Don't Repeat Yourself - extract common logic
5. **YAGNI**: You Aren't Gonna Need It - don't over-engineer

### Naming Conventions

**To Be Determined** - Update based on chosen technology stack:

**JavaScript/TypeScript**:
- Variables/Functions: `camelCase`
- Classes/Interfaces: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `kebab-case.ts` or `PascalCase.tsx` for components

**Python**:
- Variables/Functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Files: `snake_case.py`

**Go**:
- Variables/Functions: `camelCase` (exported: `PascalCase`)
- Constants: `PascalCase` or `camelCase`
- Files: `snake_case.go`

### Documentation

- **README.md**: High-level project overview, setup instructions
- **Code Comments**: Explain "why", not "what"
- **API Documentation**: Document all public APIs
- **Architecture Docs**: Explain major design decisions

## AI Assistant Guidelines

### Before Starting Work

1. **Understand the Task**: Read the issue/request carefully
2. **Explore Context**: Review relevant code and documentation
3. **Plan Approach**: Break down complex tasks into steps
4. **Ask Questions**: Clarify ambiguities before implementing

### During Development

1. **Use Todo Lists**: Track progress with TodoWrite tool for multi-step tasks
2. **Test As You Go**: Verify changes work before moving forward
3. **Commit Frequently**: Make atomic commits with clear messages
4. **Follow Conventions**: Match existing code style and patterns
5. **Security First**: Avoid vulnerabilities (XSS, injection, etc.)

### Code Quality Checklist

- [ ] Code follows project conventions
- [ ] No hardcoded credentials or secrets
- [ ] Error handling is appropriate
- [ ] Edge cases are considered
- [ ] Performance implications are acceptable
- [ ] Code is testable and tested
- [ ] Documentation is updated
- [ ] No unnecessary dependencies added

### Common Pitfalls to Avoid

1. **Don't assume**: Check file existence, API responses, etc.
2. **Don't skip tests**: Always verify changes work
3. **Don't commit sensitive data**: API keys, passwords, tokens
4. **Don't break existing functionality**: Test related features
5. **Don't over-complicate**: Simple solutions are often best

### Security Considerations

**Always Check For**:
- SQL Injection vulnerabilities
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- Authentication/Authorization flaws
- Insecure dependencies
- Exposed secrets or credentials
- Input validation issues
- Path traversal vulnerabilities

**Best Practices**:
- Validate and sanitize all user input
- Use parameterized queries for databases
- Implement proper authentication and authorization
- Keep dependencies up to date
- Use environment variables for secrets
- Follow principle of least privilege

## Technology Stack

**To Be Determined** - Document as technologies are chosen:

### Backend
- Framework: TBD (e.g., Express, Django, FastAPI, Gin)
- Database: TBD (e.g., PostgreSQL, MongoDB, MySQL)
- Authentication: TBD (e.g., JWT, OAuth, Sessions)

### Frontend
- Framework: TBD (e.g., React, Vue, Svelte, Angular)
- Styling: TBD (e.g., CSS Modules, Tailwind, Styled Components)
- State Management: TBD (e.g., Redux, Zustand, Context API)

### DevOps
- CI/CD: TBD (e.g., GitHub Actions, Jenkins, GitLab CI)
- Hosting: TBD (e.g., AWS, GCP, Azure, Vercel, Netlify)
- Containerization: TBD (e.g., Docker, Kubernetes)

## Testing Strategy

### Test Types

1. **Unit Tests**: Test individual functions/components
2. **Integration Tests**: Test component interactions
3. **E2E Tests**: Test complete user workflows
4. **Performance Tests**: Ensure acceptable performance

### Testing Conventions

**To Be Determined** - Update based on testing framework:

```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/           # End-to-end tests
└── fixtures/      # Test data and mocks
```

### Test Coverage

- Aim for >80% code coverage
- All critical paths must be tested
- Test both success and failure cases

## Build and Deployment

### Local Development

**To Be Determined** - Update with actual commands:

```bash
# Install dependencies
npm install / pip install -r requirements.txt / go mod download

# Run development server
npm run dev / python manage.py runserver / go run main.go

# Run tests
npm test / pytest / go test ./...

# Build for production
npm run build / python setup.py build / go build
```

### Environment Variables

Store sensitive configuration in environment variables:

```
# .env.example
DATABASE_URL=postgresql://localhost/dbname
API_KEY=your_api_key_here
SECRET_KEY=your_secret_key_here
```

**Never commit .env files** - add them to .gitignore

## Project-Specific Conventions

### To Be Updated

As the project evolves, document:
- API design patterns
- Database schema conventions
- Error handling patterns
- Logging standards
- Performance requirements
- Accessibility requirements
- Internationalization approach

## Resources

### Documentation
- Project README: `/README.md` (to be created)
- API Documentation: TBD
- Architecture Decisions: TBD

### External Resources
- [Git Commit Best Practices](https://cbea.ms/git-commit/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [12 Factor App](https://12factor.net/)

## Updating This Document

This document should be updated whenever:
- Technology stack changes
- New conventions are established
- Project structure evolves
- Best practices are refined
- Common issues are identified

**Last Updated**: 2025-11-15
**Maintainers**: Project Team

---

## Quick Reference for AI Assistants

### Essential Commands

```bash
# Git operations
git status                           # Check repository status
git add .                           # Stage all changes
git commit -m "type: description"   # Commit with message
git push -u origin <branch-name>    # Push to remote

# Retry on network failures (up to 4 times with exponential backoff)
git push -u origin <branch> || sleep 2 && git push -u origin <branch> || sleep 4 && git push -u origin <branch>
```

### Key Principles

1. **Read before you write**: Always read files before editing
2. **Plan before you code**: Use TodoWrite for complex tasks
3. **Test before you commit**: Verify changes work
4. **Document as you go**: Update docs with code changes
5. **Security first**: Always consider security implications

### When in Doubt

- Check existing code for patterns
- Read the documentation
- Ask the user for clarification
- Start simple, iterate if needed
- Prioritize correctness over cleverness
