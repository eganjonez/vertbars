# CLAUDE.md - AI Assistant Guide for vertbars

Last Updated: 2025-11-15

## Project Overview

**Repository**: eganjonez/vertbars
**Status**: Early Development / Initial Setup
**Current State**: Minimal repository with initial commit

This document provides comprehensive guidance for AI assistants working with the vertbars codebase, including structure, conventions, and workflows.

---

## Repository Structure

### Current Structure
```
vertbars/
├── .git/              # Git repository metadata
├── README.md          # Project readme (minimal)
└── CLAUDE.md          # This file - AI assistant guide
```

### Expected Future Structure
As the project develops, expect to see:
```
vertbars/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── config/            # Configuration files
├── package.json       # Node.js dependencies (if applicable)
├── requirements.txt   # Python dependencies (if applicable)
├── .gitignore         # Git ignore patterns
├── README.md          # Project documentation
└── CLAUDE.md          # This file
```

---

## Development Workflows

### Git Branch Strategy

**Main Branch**: Currently no main branch configured
**Development Branches**: Use `claude/` prefix for AI-assisted work

#### Current Working Branch
```
claude/claude-md-mi0r7h479q71096n-01TvqriRawTf4wMUJusmUe6w
```

### Git Operations Guidelines

#### Committing Changes
- **DO**: Write clear, descriptive commit messages
- **DO**: Follow conventional commit format when possible:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code refactoring
  - `test:` for adding tests
  - `chore:` for maintenance tasks
- **DO**: Commit related changes together
- **DON'T**: Commit unrelated changes in a single commit
- **DON'T**: Commit sensitive information (credentials, API keys, etc.)

#### Pushing Changes
- Always use: `git push -u origin <branch-name>`
- Branch names must start with `claude/` and end with the session ID
- Retry on network failures: up to 4 times with exponential backoff (2s, 4s, 8s, 16s)
- Only push when explicitly requested or when completing a significant task

#### Creating Pull Requests
When creating PRs:
1. Review all changes that will be included
2. Write a clear PR title and description
3. Include a "Test plan" section with validation steps
4. Use `gh pr create` with proper formatting
5. Return the PR URL to the user

---

## Code Conventions

### General Principles
- **Readability**: Code should be self-documenting where possible
- **Consistency**: Follow existing patterns in the codebase
- **Simplicity**: Prefer simple solutions over complex ones
- **Security**: Always consider security implications (XSS, SQL injection, command injection, etc.)

### Language-Specific Guidelines

#### JavaScript/TypeScript
- Use meaningful variable and function names
- Prefer `const` over `let`, avoid `var`
- Use async/await over raw promises
- Add JSDoc comments for public APIs
- Follow existing linting rules

#### Python
- Follow PEP 8 style guide
- Use type hints where appropriate
- Write docstrings for functions and classes
- Keep functions focused and single-purpose

#### General
- Keep files focused and reasonably sized
- Extract repeated code into reusable functions
- Write tests for new functionality
- Update documentation when changing behavior

---

## AI Assistant Guidelines

### Task Management
- **ALWAYS** use TodoWrite tool for multi-step tasks (3+ steps)
- Mark todos as `in_progress` before starting work
- Mark todos as `completed` immediately after finishing
- Only one todo should be `in_progress` at a time
- Update todo descriptions to be specific and actionable

### Tool Usage Best Practices

#### File Operations
- **DO**: Use Read tool for reading files (not `cat`)
- **DO**: Use Edit tool for modifying files (not `sed/awk`)
- **DO**: Use Write tool for creating new files (not `echo >`)
- **DO**: Use Glob for finding files by pattern
- **DO**: Use Grep for searching file contents
- **DON'T**: Use bash commands for file operations when dedicated tools exist

#### Code Exploration
- **DO**: Use Task tool with `subagent_type=Explore` for broad codebase exploration
- **DO**: Use Glob/Grep directly only for specific, targeted searches
- **DO**: Read multiple potentially relevant files in parallel
- **DON'T**: Make sequential reads when parallel reads are possible

#### Communication
- **DO**: Output text directly to communicate with users
- **DON'T**: Use `echo` or other bash commands to communicate
- **DON'T**: Use code comments as a way to talk to the user
- **DON'T**: Use emojis unless explicitly requested

### Security Considerations
When writing or modifying code, always check for:
- **Command Injection**: Sanitize user input used in shell commands
- **XSS**: Escape user-generated content in HTML
- **SQL Injection**: Use parameterized queries
- **Path Traversal**: Validate file paths
- **Sensitive Data**: Never commit secrets, API keys, or credentials
- **OWASP Top 10**: Be aware of common vulnerabilities

If you introduce a security vulnerability, fix it immediately.

---

## Common Tasks

### Starting New Work
1. Understand the task requirements
2. Create a todo list if the task has multiple steps
3. Explore relevant parts of the codebase
4. Plan your approach
5. Implement changes incrementally
6. Test as you go
7. Commit with clear messages

### Adding a New Feature
1. Understand the feature requirements
2. Check for existing similar functionality
3. Plan the implementation (use TodoWrite)
4. Implement core functionality
5. Add tests
6. Update documentation
7. Commit and push changes

### Fixing a Bug
1. Reproduce the bug (if possible)
2. Locate the problematic code
3. Understand the root cause
4. Implement the fix
5. Verify the fix works
6. Add regression tests
7. Commit with descriptive message

### Refactoring Code
1. Understand the current implementation
2. Identify improvement opportunities
3. Plan the refactoring approach
4. Make changes incrementally
5. Ensure tests still pass
6. Commit with clear explanation

---

## Project-Specific Notes

### Current Status
- **Stage**: Initial repository setup
- **Next Steps**: To be determined based on project goals
- **Dependencies**: None configured yet
- **Build System**: Not yet established
- **Testing Framework**: Not yet established

### Future Considerations
As the project grows, consider adding:
- **Package manager configuration** (package.json, requirements.txt, etc.)
- **Linting and formatting** tools (.eslintrc, .prettierrc, pyproject.toml, etc.)
- **CI/CD pipelines** (.github/workflows/, .gitlab-ci.yml, etc.)
- **Testing infrastructure** (test directories, test configs)
- **Build tools** (webpack, vite, make, etc.)
- **Documentation** (API docs, architecture docs)
- **.gitignore** file for excluding build artifacts, dependencies, etc.

---

## File Reference Format

When referencing code locations, use the format: `file_path:line_number`

Example: `src/services/process.ts:712`

This allows users to easily navigate to specific code locations.

---

## Communication Style

### Tone and Format
- **Concise**: Keep responses short and to the point
- **Technical**: Focus on technical accuracy
- **Objective**: Prioritize facts over validation
- **Professional**: Maintain professional tone
- **Markdown**: Use GitHub-flavored markdown for formatting
- **No Emojis**: Unless explicitly requested by the user

### Response Structure
1. Acknowledge the request
2. Explain your approach (if non-trivial)
3. Perform the work
4. Report results clearly
5. Highlight any issues or important findings

---

## Maintenance Notes

### Updating This Document
When the codebase evolves, update this document to reflect:
- New directory structures
- New dependencies or tools
- New conventions or patterns
- New workflows or processes
- Important architectural decisions

Keep this document current to ensure it remains useful for AI assistants working with the codebase.

### Document Sections to Update
- **Repository Structure**: When directories are added/removed
- **Development Workflows**: When processes change
- **Code Conventions**: When style guides are established
- **Project-Specific Notes**: As the project evolves
- **Common Tasks**: When new patterns emerge

---

## Quick Reference

### Essential Commands
```bash
# Check current status
git status

# Create new branch
git checkout -b <branch-name>

# Stage and commit changes
git add <files>
git commit -m "commit message"

# Push changes
git push -u origin <branch-name>

# View commit history
git log --oneline

# Check differences
git diff
```

### Essential Files to Check
- `README.md` - Project overview and setup instructions
- `.gitignore` - Files to exclude from version control
- `package.json` or `requirements.txt` - Dependencies (when added)
- Configuration files in `config/` or root (when added)

---

## Additional Resources

### For Questions
- Check existing documentation in `docs/` (when available)
- Review recent commit messages for context
- Look for TODO or FIXME comments in code
- Check issue tracker or project management tools

### For Help
- If unclear about requirements, ask the user
- If multiple approaches are valid, present options
- If blocked by technical issues, explain clearly
- If assumptions are needed, state them explicitly

---

**End of CLAUDE.md**

This document will evolve as the vertbars project grows. Keep it updated to maintain its usefulness.
