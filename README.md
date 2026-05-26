# Git Commit Helper

Smart Git commit assistant for Claude Code that analyzes changes, suggests staging strategy, and generates well-structured commit messages.

## 🎯 What It Does

1. **Analyzes Changes** - Reads git status and diffs
2. **Categorizes Files** - Source, docs, build artifacts, temp files
3. **Suggests Staging** - What to include, review, or exclude
4. **Validates** - Checks for secrets, large files, debug code
5. **Generates Message** - Conventional Commits format
6. **Creates Commit** - Stages files and commits with proper message

## ⚡ Quick Start

```bash
/git-commit-helper
```

Claude will:
- Analyze your changes
- Suggest which files to commit
- Warn about secrets or large files
- Generate a commit message following conventions
- Create the commit after your approval

## 📋 Features

### Smart File Categorization

✅ **Always Include:**
- Source code (.js, .ts, .py, .go, etc.)
- Documentation (.md, .txt, docs/)
- Shared config (package.json, .gitignore)
- Tests (.test.js, .spec.ts)

❌ **Always Exclude:**
- Build artifacts (dist/, build/, *.pyc)
- Dependencies (node_modules/, vendor/)
- IDE settings (.vscode/, .idea/)
- OS files (.DS_Store, Thumbs.db)
- Local config (.env, .env.local)
- Log files (*.log)

⚠️ **Review Required:**
- New binary files
- Files >100KB
- Debug code present

### Validation Checks

🔍 **Secret Detection:**
- API keys, tokens, passwords
- AWS credentials
- Private keys
- Prevents accidental exposure

⚠️ **Large File Warning:**
- Files >1MB flagged
- Suggests Git LFS or external storage

🐛 **Debug Code Detection:**
- console.log statements
- debugger; calls
- print() statements
- Reminds to clean up

### Commit Message Generation

Follows **Conventional Commits** format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Auto-detected types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `chore` - Maintenance
- `refactor` - Code restructuring
- `test` - Tests
- `style` - Formatting

**Example:**
```
feat(auth): add OAuth2 login flow

- Implement OAuth2 with Google provider
- Add token refresh mechanism
- Update README with setup instructions

Closes #123

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>
```

## 🔧 Usage

### Basic Usage

```bash
/git-commit-helper
```

### With Type and Scope

```bash
/git-commit-helper --type feat --scope auth
```

### Amend Previous Commit

```bash
/git-commit-helper --amend
```

## 📖 Example Session

```
You: /git-commit-helper

Claude:
📊 Git Status Analysis

Modified (3):
✓ src/auth/oauth.ts (120 lines added)
✓ README.md (15 lines added)
✓ tests/auth.test.ts (new file)

Staging all 3 files.

Proposed Commit Message:
feat(auth): add OAuth2 login flow

- Implement OAuth2 with Google provider
- Add token refresh mechanism
- Update README with OAuth setup

Commit? (yes/edit/cancel)

You: yes

Claude:
✓ Commit created: abc1234
✓ 3 files committed

Next: git push origin main
```

## 🛡️ Safety Features

- **Prevents secret commits** - Blocks files with API keys/tokens
- **Warns on large files** - Suggests alternatives
- **Detects debug code** - Reminds to clean up
- **Atomic commits** - Suggests splitting if multiple concerns
- **Validates .gitignore** - Suggests additions

## 🎓 Best Practices

The skill enforces:

1. **One logical change per commit**
2. **Clear, descriptive messages**
3. **Imperative mood** ("add" not "added")
4. **Reference issues** (Closes #42)
5. **No secrets in commits**
6. **Clean commit history**

## 📁 File Structure

```
git-commit-helper/
├── SKILL.md          # Skill definition (loaded by Claude)
├── README.md         # This file
└── resources/        # Additional resources (future)
    ├── secret-patterns.json
    ├── gitignore-templates.md
    └── commit-types.md
```

## 🚀 Advanced Features

### Atomic Commit Detection

If changes span multiple concerns, suggests splitting:

```
⚠️ Non-Atomic Commit Detected

Changes include:
• New feature (src/auth/)
• Bug fix (src/api/)
• Docs (README.md)

Split into 3 commits? (yes/no)
```

### .gitignore Suggestions

If excluded files aren't ignored:

```
💡 Add to .gitignore:

dist/
.env.local
.DS_Store

Update .gitignore? (yes/no)
```

### Co-Author Support

Automatically adds:
```
Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>
```

## 🤝 Works With

- Any Git repository
- GitHub, GitLab, Bitbucket
- All programming languages
- All project types

## 📚 References

- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [Git Best Practices](https://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project)

## 📝 License

MIT

---

**Created:** 2026-05-22  
**Version:** 1.0.0  
**Requires:** Claude Code (claude-4-5-sonnet or later)
