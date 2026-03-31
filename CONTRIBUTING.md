# Contributing to Copilot Analyst Lab

Thank you for your interest in contributing to the Copilot Analyst Lab! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Making Changes](#making-changes)
- [Submitting Changes](#submitting-changes)
- [Pull Request Process](#pull-request-process)
- [Code Standards](#code-standards)
- [Reporting Issues](#reporting-issues)

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** to your local machine
3. **Create a branch** for your changes: `git checkout -b feature/your-feature-name`

## Development Setup

### Course Website (React/TypeScript)

```bash
cd course-website
npm install
npm run dev  # Start development server
npm run build  # Build for production
```

### Python Accelerator

```bash
cd accelerator
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Making Changes

### What We Welcome

- **Bug fixes**: Fixes for broken code, typos, or incorrect instructions
- **Documentation improvements**: Clearer explanations, additional examples
- **New exercises or labs**: Additional practice materials that align with learning objectives
- **Course website improvements**: UI/UX enhancements, accessibility improvements
- **Code quality improvements**: Refactoring, added type hints, better error handling

### What to Avoid

- Breaking existing functionality
- Removing content without discussion
- Changing core learning objectives without coordination

## Submitting Changes

1. **Test your changes** locally
2. **Update documentation** if needed
3. **Commit with clear messages**: Use conventional commit format

### Commit Message Format

```
type(scope): description

Examples:
- fix(module-1): correct SQLFluff command in prompt scaffold
- docs(module-4): add explanation for COBOL data flow mapping
- feat(course-website): add dark mode toggle to navigation
```

Types: `fix`, `feat`, `docs`, `style`, `refactor`, `test`, `chore`

## Pull Request Process

1. **Fill out the PR template** completely
2. **Link related issues** using keywords (Closes, Fixes, Addresses)
3. **Request reviewers** from the team
4. **Respond to feedback** promptly
5. **Update your branch** if conflicts arise during review

### PR Requirements

- [ ] PR description explains the purpose of changes
- [ ] Changes have been tested locally
- [ ] Related documentation has been updated
- [ ] No merge conflicts with main branch

## Code Standards

### Python

- Follow PEP 8 style guidelines
- Use type hints for function signatures
- Include docstrings for functions and classes
- Write tests for new functionality

### TypeScript/React

- Use TypeScript for all new code
- Follow existing component patterns
- Use functional components with hooks
- Add proper prop types
- Follow accessibility best practices

### Markdown/Documentation

- Use proper heading hierarchy (h2, h3, etc.)
- Include code examples where helpful
- Use consistent formatting for code blocks
- Check spelling before submitting

## Reporting Issues

Use the issue templates when available:

- **Bug Report**: For broken functionality, typos, or incorrect content
- **Feature Request**: For new exercises, improvements, or enhancements

### Good Bug Report Includes

1. Location of the issue (module, file, page)
2. Steps to reproduce
3. Expected vs actual behavior
4. Screenshots if applicable

## Questions?

If you're unsure about something, open an issue to discuss it before making changes. We're happy to help clarify intent and provide guidance.

## License

By contributing, you agree that your contributions will be licensed under the project's existing license terms.