---
description: Comprehensive code review with security, performance, and best practices analysis
argument-hint: [focus-area]
allowed-tools: Bash, Read
---

## Current Changes
- Git diff: !`git diff --stat`
- Recent commits: !`git log --oneline -5`

## Review Task
Use the code-reviewer subagent to perform a comprehensive review:

1. Analyze all changed files for code quality issues
2. Check for security vulnerabilities and potential risks
3. Review performance implications and optimization opportunities
4. Ensure adherence to coding standards and best practices
5. Verify proper error handling and edge case coverage
6. Check test coverage for new functionality

Focus area: $ARGUMENTS

Provide actionable feedback organized by priority (Critical/Warnings/Suggestions).