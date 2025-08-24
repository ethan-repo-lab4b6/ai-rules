---
description: Create a comprehensive pull request with proper title, description, and quality checks
argument-hint: [title]
allowed-tools: Bash, Read
---

## Current Branch Status
- Branch: !`git branch --show-current`
- Commits since main: !`git log main..HEAD --oneline`
- Changed files: !`git diff main..HEAD --stat`

## Pull Request Creation Task

First, use the test-runner subagent to ensure quality:
1. Run all tests and fix any failures
2. Run linting and fix issues
3. Ensure code formatting is correct

Then use the code-reviewer subagent to:
1. Review all changes for quality issues
2. Check security considerations
3. Verify best practices are followed

Finally, create the pull request with:
- Title: $ARGUMENTS
- Comprehensive description including:
  - What changes were made and why
  - Any breaking changes or migration notes
  - Testing approach used
  - Screenshots/examples if relevant

Push branch and create PR using GitHub CLI if available.