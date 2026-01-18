# CLAUDE.md - AI Assistant Development Guide

**Repository:** geoffinitely.github.io
**Type:** GitHub Pages Website
**Last Updated:** 2026-01-18
**Status:** Initial Setup Phase

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Current State](#current-state)
3. [Git Workflow](#git-workflow)
4. [Development Guidelines](#development-guidelines)
5. [GitHub Pages Conventions](#github-pages-conventions)
6. [File Structure](#file-structure)
7. [Common Tasks](#common-tasks)
8. [AI Assistant Best Practices](#ai-assistant-best-practices)

---

## Repository Overview

### Purpose
This is a **GitHub Pages repository** for hosting a personal/organizational website at `https://geoffinitely.github.io`. GitHub Pages supports static site generation using Jekyll, plain HTML/CSS/JS, or modern static site generators.

### Key Characteristics
- **Hosting:** GitHub Pages (automatically deploys from repository)
- **Domain:** `geoffinitely.github.io`
- **Repository Name:** Must remain `geoffinitely.github.io` for user page functionality
- **Deployment:** Automatic on push to main/master branch (or configured branch)

---

## Current State

### Repository Status
```
Status: NEW/EMPTY - Initial Setup Phase
Branch: claude/add-claude-documentation-QCMjc
Commits: 0
Files: 0 (excluding .git directory)
```

### What This Means
- No website content exists yet
- No framework or static site generator chosen yet
- Repository is ready for initial project setup
- This CLAUDE.md is the first documentation file

---

## Git Workflow

### Branch Strategy

**⚠️ CRITICAL: Always work on feature branches starting with `claude/`**

#### Current Development Branch
```bash
claude/add-claude-documentation-QCMjc
```

#### Branch Naming Convention
- Feature branches: `claude/<descriptive-name>-<session-id>`
- **NEVER** push directly to main/master without permission
- Session ID suffix is required for authentication

### Git Operations

#### Pushing Changes
```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Branch MUST start with 'claude/' and end with matching session ID
# Otherwise push will fail with 403 HTTP error
```

**Network Retry Policy:**
- Retry failed operations up to 4 times
- Use exponential backoff: 2s, 4s, 8s, 16s
- Applies to: push, fetch, pull operations

Example:
```bash
# First attempt
git push -u origin claude/feature-name-xyz123

# If network failure, wait 2 seconds and retry
# If fails again, wait 4 seconds and retry
# Continue pattern up to 4 total attempts
```

#### Fetching and Pulling
```bash
# Prefer specific branch fetches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

### Commit Guidelines

**Git Safety Protocol:**
- ✅ Create clear, descriptive commit messages
- ✅ Commit logical units of work
- ❌ NEVER update git config
- ❌ NEVER run destructive commands (force push, hard reset) without permission
- ❌ NEVER skip hooks (--no-verify, --no-gpg-sign)
- ❌ NEVER force push to main/master

**Commit Message Format:**
```
<type>: <subject>

<body (optional)>

Examples:
- feat: add initial homepage with hero section
- fix: correct responsive layout on mobile
- docs: update README with setup instructions
- style: improve CSS organization and formatting
- refactor: reorganize component structure
```

### Pull Request Workflow

When creating PRs:
1. Ensure all changes are committed and pushed
2. Run any tests or linters
3. Create PR with descriptive title and body
4. Use this format for PR body:

```markdown
## Summary
- [Bullet points of changes]

## Test Plan
- [ ] Verified locally
- [ ] Checked responsive design
- [ ] Tested in multiple browsers
- [ ] Validated HTML/CSS
```

---

## Development Guidelines

### General Principles

1. **Simplicity First**
   - Avoid over-engineering
   - Only make requested changes
   - Keep solutions focused and simple
   - Don't add unnecessary features

2. **Read Before Modifying**
   - ALWAYS read existing files before editing
   - Understand current patterns and conventions
   - Match existing code style

3. **Security Awareness**
   - Avoid XSS vulnerabilities in user-generated content
   - Validate external inputs
   - Use HTTPS for external resources
   - Be cautious with third-party scripts

4. **No Unnecessary Changes**
   - Don't refactor code that wasn't requested
   - Don't add comments to unchanged code
   - Don't create abstractions for one-time use
   - Delete unused code completely (no `// removed` comments)

### Tool Usage

**Preferred Tools:**
- `Read` - for reading files (NOT `cat`)
- `Edit` - for editing files (NOT `sed/awk`)
- `Write` - for creating new files (NOT `echo >`)
- `Grep` - for searching content (NOT `grep/rg` commands)
- `Glob` - for finding files (NOT `find`)

**Use Bash ONLY for:**
- Git operations
- Package manager commands (npm, yarn, bundler)
- Running builds/tests
- Server commands
- Actual terminal operations

---

## GitHub Pages Conventions

### Supported Frameworks

GitHub Pages supports several approaches:

1. **Plain HTML/CSS/JS**
   - No build process required
   - Direct deployment
   - Simple for basic sites

2. **Jekyll (Default)**
   - Ruby-based static site generator
   - Native GitHub Pages support
   - Requires `_config.yml`

3. **Custom Static Site Generators**
   - React, Vue, Next.js, etc.
   - Requires build step
   - Output to `docs/` folder or root

### Configuration Files

Depending on chosen framework:

#### Jekyll
```yaml
# _config.yml
title: Your Site Title
description: Site description
theme: jekyll-theme-minimal
```

#### Custom Build
```yaml
# .github/workflows/deploy.yml
# GitHub Actions for custom build process
```

### Important Files

- `CNAME` - Custom domain configuration
- `.nojekyll` - Disable Jekyll processing
- `404.html` - Custom 404 page
- `index.html` - Homepage (required)

### Directory Structure Guidelines

**Jekyll Standard:**
```
├── _config.yml       # Jekyll configuration
├── _layouts/         # Page templates
├── _includes/        # Reusable components
├── _posts/           # Blog posts
├── _sass/            # Sass stylesheets
├── assets/           # Static assets (images, css, js)
├── index.html        # Homepage
└── CLAUDE.md         # This file
```

**Plain HTML Standard:**
```
├── index.html        # Homepage
├── css/              # Stylesheets
├── js/               # JavaScript
├── images/           # Image assets
├── pages/            # Additional pages
└── CLAUDE.md         # This file
```

**Modern Framework (React/Next.js):**
```
├── src/              # Source code
├── public/           # Public assets
├── package.json      # Dependencies
├── .github/workflows/ # Build automation
└── CLAUDE.md         # This file
```

---

## File Structure

### Current Structure
```
geoffinitely.github.io/
├── .git/             # Git directory
└── CLAUDE.md         # This file (you are here)
```

### Expected Structure (To Be Determined)
The project structure will be established based on the chosen framework or approach. Update this section once the initial setup is complete.

---

## Common Tasks

### Initial Setup

When setting up the site for the first time:

1. **Choose Framework**
   - Plain HTML/CSS/JS
   - Jekyll
   - Modern framework (React, Vue, etc.)

2. **Create Essential Files**
   - `index.html` (required)
   - `README.md` (documentation)
   - `.gitignore` (exclude build artifacts)

3. **Configure GitHub Pages**
   - Set source branch in repository settings
   - Choose theme (if using Jekyll)
   - Set up custom domain (if needed)

### Adding Content

**For HTML sites:**
```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    <link rel="stylesheet" href="css/style.css">
</head>
<body>
    <!-- Content here -->
</body>
</html>
```

**For Jekyll sites:**
```markdown
---
layout: default
title: Page Title
---

# Page Content
Markdown content here
```

### Testing Locally

**Jekyll:**
```bash
# Install dependencies
bundle install

# Run local server
bundle exec jekyll serve

# Visit: http://localhost:4000
```

**Plain HTML:**
```bash
# Use any simple HTTP server
python -m http.server 8000
# or
npx serve
```

**Modern Framework:**
```bash
# Install dependencies
npm install

# Run development server
npm run dev
```

### Deployment

GitHub Pages deploys automatically when:
- You push to the configured source branch (usually main/master)
- GitHub Actions workflow completes (for custom builds)
- Changes are detected in the repository

**Deployment Checklist:**
- [ ] All changes committed
- [ ] Branch pushed to origin
- [ ] PR created and merged (if required)
- [ ] Wait for GitHub Pages build (check Actions tab)
- [ ] Verify live site at https://geoffinitely.github.io

---

## AI Assistant Best Practices

### When Working on This Repository

1. **Always Read First**
   - Read existing files before modifying
   - Check current structure and conventions
   - Understand the chosen framework

2. **Use Feature Branches**
   - Create/use branches starting with `claude/`
   - Include session ID in branch name
   - Never push directly to main

3. **Keep Changes Focused**
   - Only make requested changes
   - Don't add unnecessary features
   - Avoid over-engineering

4. **Test Before Committing**
   - Validate HTML/CSS
   - Test responsive design
   - Check browser compatibility
   - Run linters if configured

5. **Document Updates**
   - Update this CLAUDE.md when structure changes
   - Keep README.md current
   - Add comments for complex logic only

6. **Respect GitHub Pages Limitations**
   - Static sites only (no server-side code)
   - File size limits (~100MB per file)
   - Repository size soft limit (~1GB)
   - No server-side processing
   - No databases

### Communication Style

- Be concise and clear
- Output text directly (not through echo/bash)
- Use markdown for formatting
- Avoid emojis unless requested
- Focus on facts over validation

### Task Management

When working on complex tasks:
1. Use TodoWrite to plan and track work
2. Break large tasks into smaller steps
3. Mark tasks in_progress before starting
4. Mark completed immediately after finishing
5. Keep only ONE task in_progress at a time

### Code References

When referencing code, use this format:
```
file_path:line_number
```

Example:
> The navigation menu is defined in `src/components/Nav.js:42`

---

## Maintenance Notes

### When to Update This Document

Update CLAUDE.md when:
- Project structure changes significantly
- New frameworks or tools are added
- Conventions or patterns are established
- New deployment workflows are created
- Important decisions are made about architecture

### Version History

- **2026-01-18**: Initial creation (empty repository state)

---

## Quick Reference

### Essential Commands

```bash
# Git workflow
git status                                    # Check status
git add .                                     # Stage changes
git commit -m "message"                       # Commit changes
git push -u origin claude/branch-name-id      # Push to remote

# Local development (varies by framework)
# Jekyll:
bundle exec jekyll serve

# Plain HTML:
python -m http.server 8000

# Modern framework:
npm run dev
```

### Important Reminders

- ⚠️ Branch names MUST start with `claude/`
- ⚠️ Always use `-u` flag on first push
- ⚠️ Retry network failures up to 4 times
- ⚠️ Never force push to main/master
- ⚠️ Read files before editing them
- ⚠️ Keep changes simple and focused

---

## Resources

### GitHub Pages Documentation
- [GitHub Pages Basics](https://docs.github.com/en/pages)
- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Custom Domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

### Web Development Standards
- [HTML Living Standard](https://html.spec.whatwg.org/)
- [CSS Specifications](https://www.w3.org/Style/CSS/)
- [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/WCAG21/quickref/)

---

**End of CLAUDE.md**

*This document should be updated as the repository evolves and new conventions are established.*
