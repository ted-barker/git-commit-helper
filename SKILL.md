# Git Commit Helper

Intelligently stage files and create well-structured commit messages following best practices.

## Usage

```
/git-commit-helper [--type feat|fix|docs|chore] [--scope name]
```

**Examples:**
- `/git-commit-helper` — Analyze changes and suggest commit
- `/git-commit-helper --type feat --scope auth` — Pre-specify type and scope
- `/git-commit-helper --amend` — Amend previous commit

## What It Does

1. **Analyzes Git Status**
   - Lists all modified, added, deleted files
   - Shows line changes per file
   - Categorizes files by type

2. **Suggests Staging Strategy**
   - ✅ Include: Source code, docs, configs
   - ⚠️ Review: Large files, generated files
   - ❌ Exclude: Build artifacts, temp files, secrets

3. **Validates Changes**
   - Check for secrets (API keys, tokens, passwords)
   - Detect large files (>1MB)
   - Find debug code (console.log, debugger, pdb)
   - Verify .gitignore patterns

4. **Generates Commit Message**
   - Follows Conventional Commits format
   - Extracts change summary from diffs
   - Suggests type (feat/fix/docs/chore/refactor/test)
   - Lists key changes in body

5. **Executes Commit**
   - Stages suggested files
   - Creates commit with generated message
   - Adds co-author attribution

## Workflow

### Step 1: Analyze Repository State

```bash
git status --porcelain
git diff --stat
git diff --cached --stat
```

Categorize files:
- **Source**: .js, .ts, .py, .go, .rs, .java, etc.
- **Docs**: .md, .txt, .rst, docs/
- **Config**: package.json, .gitignore, .env.example, tsconfig.json
- **Tests**: .test.js, .spec.ts, test/, __tests__/
- **Build**: dist/, build/, .next/, target/
- **Temp**: .DS_Store, *.log, .cache/, node_modules/
- **IDE**: .vscode/, .idea/, *.swp

### Step 2: Show Analysis

Present to user:

```
📊 Git Status Analysis

Modified Files (5):
✓ src/auth/login.ts (48 lines added, 12 deleted)
✓ src/auth/types.ts (15 lines added)
✓ README.md (23 lines added)
⚠️ src/utils/debug.ts (contains console.log statements)
❌ dist/bundle.js (build artifact - should be gitignored)

Untracked Files (3):
✓ tests/auth.test.ts (new test file)
⚠️ .env.local (local config - check for secrets)
❌ node_modules/ (dependency directory - should be gitignored)

Staging Suggestion:
  Include (4 files):
    src/auth/login.ts
    src/auth/types.ts
    README.md
    tests/auth.test.ts
  
  Review (1 file):
    src/utils/debug.ts (contains debug code)
  
  Exclude (2 files):
    dist/bundle.js (add to .gitignore)
    .env.local (add to .gitignore)
    node_modules/ (already in .gitignore)

Validations:
⚠️ Warning: src/utils/debug.ts contains console.log (line 42)
⚠️ Warning: .env.local might contain secrets

Proceed with staging? (yes/edit/cancel)
```

### Step 3: Generate Commit Message

Analyze diffs to determine:

**Commit Type:**
- `feat`: New feature or functionality added
- `fix`: Bug fix
- `docs`: Documentation only changes
- `style`: Formatting, missing semi-colons, etc (no code change)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `perf`: Performance improvement
- `test`: Adding or updating tests
- `chore`: Updating build tasks, package manager, etc

**Commit Scope:**
- Extract from file paths (e.g., `auth`, `api`, `ui`, `db`)
- Ask user if ambiguous

**Subject Line:**
- Imperative mood ("add" not "added" or "adds")
- No capitalization
- No period at end
- Max 50 characters
- Summarize the "what" not the "how"

**Body:**
- Bullet points for multiple changes
- Explain "why" if not obvious
- Reference issues/tickets if applicable

**Example Generated Message:**

```
feat(auth): add OAuth2 login flow

- Implement OAuth2 authentication with Google provider
- Add token refresh mechanism
- Create auth types and interfaces
- Update README with OAuth setup instructions

Closes #123
```

### Step 4: Review and Edit

Show generated message:

```
Proposed Commit Message:

feat(auth): add OAuth2 login flow

- Implement OAuth2 authentication with Google provider
- Add token refresh mechanism
- Create auth types and interfaces
- Update README with OAuth setup instructions

Options:
• "commit" - Create commit with this message
• "edit" - Modify the message
• "change type to fix" - Change commit type
• "change scope to api" - Change scope
• "cancel" - Abort commit
```

### Step 5: Execute Commit

```bash
# Stage approved files
git add src/auth/login.ts src/auth/types.ts README.md tests/auth.test.ts

# Create commit
git commit -m "feat(auth): add OAuth2 login flow

- Implement OAuth2 authentication with Google provider
- Add token refresh mechanism
- Create auth types and interfaces
- Update README with OAuth setup instructions

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

Confirm:
```
✓ Commit created: abc1234
✓ 4 files staged and committed

Next steps:
• Push to remote: git push origin main
• View commit: git show
• Amend if needed: /git-commit-helper --amend
```

## Validation Rules

### Secret Detection Patterns

Check for patterns in diffs:
```regex
API[_-]?KEY\s*=\s*["']?[\w-]+["']?
SECRET[_-]?KEY\s*=\s*["']?[\w-]+["']?
PASSWORD\s*=\s*["']?[\w-]+["']?
TOKEN\s*=\s*["']?[\w-]+["']?
aws_access_key_id
private[_-]?key
```

If found:
```
🚨 Potential Secret Detected!

File: config/settings.py
Line 42: API_KEY = "sk-1234567890abcdef"

This looks like an API key. Do NOT commit this file.

Suggestions:
• Move secret to .env file
• Add .env to .gitignore
• Use environment variables
• Remove secret from code
```

### Large File Detection

Files >1MB:
```
⚠️ Large File Detected

File: assets/video.mp4 (15.2 MB)

Large files should not be committed to Git.

Suggestions:
• Use Git LFS: git lfs track "*.mp4"
• Store in external storage (S3, CDN)
• Add to .gitignore if not needed
• Compress if possible
```

### Debug Code Detection

Patterns:
```regex
console\.(log|debug|info|warn|error)
debugger;
print\(
pdb\.set_trace\(\)
println!
fmt\.Println
```

If found:
```
⚠️ Debug Code Found

File: src/utils/helper.ts
Line 42: console.log('Debug:', data);

Remove debug statements before committing.

Options:
• Remove manually and re-stage
• Continue anyway (not recommended)
• Skip this file
```

## File Categorization Logic

### Always Include
- Source code files being tracked
- Documentation updates
- Configuration that's shared (.gitignore, package.json)
- Tests

### Always Exclude
- Build artifacts (dist/, build/, *.pyc, *.class)
- Dependencies (node_modules/, vendor/, venv/)
- IDE settings (.vscode/, .idea/, *.swp) unless team-shared
- OS files (.DS_Store, Thumbs.db)
- Log files (*.log, logs/)
- Local config (.env, .env.local, secrets.json)
- Temporary files (tmp/, cache/, *.tmp)

### Review Required
- New binary files
- Files >100KB
- Files with "temp" or "test" in name (might be disposable)
- Files outside typical project structure

## Conventional Commits Reference

Format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting (no functional change)
- `refactor`: Code restructuring (no behavior change)
- `perf`: Performance improvement
- `test`: Tests
- `build`: Build system or dependencies
- `ci`: CI configuration
- `chore`: Maintenance
- `revert`: Revert previous commit

**Scopes (examples):**
- `auth`, `api`, `ui`, `db`, `config`, `deps`

**Breaking Changes:**
```
feat(api)!: change authentication endpoint

BREAKING CHANGE: /auth endpoint now requires OAuth2
```

## Advanced Features

### Suggest .gitignore Additions

If excluded files aren't in .gitignore:

```
💡 Suggested .gitignore Updates

Add these entries to .gitignore:

# Build artifacts
dist/
build/

# Environment
.env.local

# OS files
.DS_Store

Add to .gitignore? (yes/no)
```

### Atomic Commit Detection

If changes span multiple concerns:

```
⚠️ Non-Atomic Commit Detected

Your changes include:
• New auth feature (src/auth/)
• Bug fix in API (src/api/fix.ts)
• Documentation update (README.md)

Suggestion: Split into separate commits:

Commit 1 (feat): Auth changes
  src/auth/login.ts
  src/auth/types.ts

Commit 2 (fix): API bug fix
  src/api/fix.ts

Commit 3 (docs): README update
  README.md

Split commits? (yes/no/continue)
```

### Co-Author Support

If pair programming:

```
Add co-authors? (yes/no)

Co-Authored-By: Jane Smith <jane@example.com>
Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>
```

## Progressive Disclosure

Load resources on-demand:

- **SKILL.md** (this file) — Core workflow
- **resources/secret-patterns.json** — Secret detection rules
- **resources/gitignore-templates.md** — Common .gitignore patterns
- **resources/commit-types.md** — Detailed commit type guidance
- **resources/file-categories.json** — File type categorization rules

## Instructions for Claude

When this skill is invoked:

1. **Check Git repository**:
   ```bash
   git rev-parse --git-dir 2>/dev/null
   ```
   If not a git repo: "Not a git repository. Run `git init` first."

2. **Get repository state**:
   ```bash
   git status --porcelain
   git diff --stat
   git diff --cached --stat
   ```

3. **Analyze each file**:
   - Categorize by type (source/docs/config/build/temp)
   - Check size (`ls -lh`)
   - Check for secrets (pattern matching)
   - Check for debug code (pattern matching)
   - Determine if tracked or untracked

4. **Generate staging suggestion**:
   - Include: Source, docs, tests, shared config
   - Exclude: Build artifacts, temp files, secrets
   - Review: Large files, debug code, new binaries

5. **Show analysis** to user with categorized files

6. **Wait for confirmation**:
   - "yes" → Continue to commit message generation
   - "edit" → Let user modify file selection
   - "cancel" → Abort

7. **Generate commit message**:
   - Read diffs to understand changes
   - Determine commit type (feat/fix/docs/etc)
   - Extract scope from file paths
   - Write subject line (imperative, <50 chars)
   - Write body with bullet points
   - Add co-author footer

8. **Show proposed message** and wait for approval

9. **Execute commit**:
   ```bash
   git add <files>
   git commit -m "<message>"
   ```

10. **Confirm completion** and suggest next steps

## Best Practices

- **One logical change per commit**
- **Write for humans** - commits are communication
- **Be specific** - "fix login bug" not "fix bug"
- **Explain why** - not just what
- **Reference issues** - "Closes #42" or "Fixes #123"
- **Test before committing** - ensure code works
- **Review diffs** - use `git diff` before committing
- **Atomic commits** - easy to revert, review, cherry-pick

## Error Handling

**No changes to commit:**
```
No changes detected. Working directory is clean.
```

**Merge conflict:**
```
⚠️ Merge Conflict Detected

Resolve conflicts before committing:
  src/auth/login.ts (both modified)

Resolve and re-run /git-commit-helper
```

**Detached HEAD:**
```
⚠️ Detached HEAD State

You're not on a branch. Create or checkout a branch first:
  git checkout -b feature/new-feature
  git checkout main
```

## Example Sessions

### Session 1: Feature Commit

```
User: /git-commit-helper

Claude:
📊 Git Status Analysis

Modified (2):
✓ src/auth/oauth.ts (120 lines added)
✓ README.md (15 lines added)

New (1):
✓ tests/auth.test.ts (new file)

Staging all 3 files.

Proposed Message:
feat(auth): add OAuth2 login flow

- Implement OAuth2 with Google provider
- Add token refresh mechanism
- Update README with OAuth setup

Commit? (yes/edit)

User: yes

Claude:
✓ Commit created: abc1234
✓ 3 files committed

Next: git push origin main
```

### Session 2: Multiple Concerns (Split Suggested)

```
User: /git-commit-helper

Claude:
⚠️ Non-Atomic Commit Detected

Changes span 2 concerns:
1. Auth feature (src/auth/)
2. API bug fix (src/api/)

Recommend splitting into 2 commits.

Split? (yes/no)

User: yes

Claude:
Commit 1/2: Auth feature

Files:
✓ src/auth/oauth.ts
✓ tests/auth.test.ts

Message:
feat(auth): add OAuth2 login

Commit this? (yes)

User: yes

Claude:
✓ Commit 1 created: abc1234

Commit 2/2: API bug fix

Files:
✓ src/api/users.ts

Message:
fix(api): handle null user IDs

Commit this? (yes)

User: yes

Claude:
✓ Commit 2 created: def5678
✓ All changes committed (2 commits)
```

## Contributing to Another User's Repository

When contributing to someone else's repo, follow this workflow:

### Step 1: Fork and Clone
```bash
# Fork the repo on GitHub (click "Fork" button)
# Clone your fork
git clone https://github.com/your-username/their-repo.git
cd their-repo
```

### Step 2: Set Up Remotes
```bash
# Add the original repo as 'upstream'
git remote add upstream https://github.com/their-username/their-repo.git

# Verify remotes
git remote -v
# Should show:
#   origin    https://github.com/your-username/their-repo.git
#   upstream  https://github.com/their-username/their-repo.git
```

### Step 3: Create Feature Branch
```bash
# Create a branch for your contribution
git checkout -b feature/your-feature-name

# Or if contributing to existing branch
git checkout -b your-branch-name
```

### Step 4: Make Changes and Commit
```bash
# Make your changes, then use this skill
/git-commit-helper

# This will:
# - Validate your changes
# - Create proper commit with co-author attribution
# - Ensure your authorship is clear
```

### Step 5: Push to Your Fork
```bash
# Push to YOUR fork (origin), not their repo (upstream)
git push origin feature/your-feature-name
```

### Step 6: Create Pull Request
Go to their repo on GitHub and click "Create Pull Request"

---

### Authorship Preservation

**Your commits will show:**
- **Author:** Your Name <your.email@example.com>
- **Co-Authored-By:** Claude Opus 4.7 <noreply@anthropic.com>

**On GitHub:**
- ✅ Your avatar and username appear on all commits
- ✅ Your contributions count toward your profile
- ✅ Co-author appears in commit metadata
- ✅ After PR merge, you appear in Contributors section

### Pushing to Separate Branches

If you want to push different features to separate branches in their repo:

```bash
# Push your local branch to a new branch in their repo
git push upstream your-local-branch:their-new-branch

# Example:
git push upstream main:power-planning
git push upstream main:survey-fatigue-audit
```

**Note:** You need write access to push directly. Otherwise, push to your fork and create PRs.

### Validation Checklist

Before pushing to someone else's repo, verify:
- ✅ No secrets or API keys
- ✅ No debug code (console.log, print statements)
- ✅ No build artifacts (dist/, node_modules/)
- ✅ Proper commit message format
- ✅ Your email matches your GitHub account
- ✅ Co-author attribution included

### Common Scenarios

**Scenario 1: Contributing to empty repo**
```bash
git remote add upstream https://github.com/their-username/their-repo.git
git push upstream main
# Your full history with authorship preserved
```

**Scenario 2: Contributing to existing project**
```bash
# Fetch their latest
git fetch upstream
git checkout -b feature/new-feature upstream/main

# Make changes, commit with skill
/git-commit-helper

# Push to your fork for PR
git push origin feature/new-feature
```

**Scenario 3: Separating mixed projects**
```bash
# Clean up your branch
git checkout -b clean-feature
git rm -r unwanted-files/
git commit -m "chore: remove unrelated code"

# Push cleaned branch
git push upstream clean-feature:their-branch-name
```

## Creating Your First Repository

### Option A: Start on GitHub (Recommended for Beginners)

**Step 1: Create repository on GitHub**
1. Go to https://github.com and log in
2. Click the "+" icon (top-right) → "New repository"
3. Fill in:
   - Repository name: `my-project`
   - Description: (optional)
   - Visibility: Public or Private
   - Initialize with README (recommended)
   - Add .gitignore: (select language if needed)
   - License: (MIT, Apache, etc. - optional)
4. Click "Create repository"

**Step 2: Clone to your computer**
```bash
# Get the repo URL from GitHub (green "Code" button)
git clone https://github.com/your-username/my-project.git
cd my-project

# Verify you're connected
git remote -v
# Should show:
#   origin  https://github.com/your-username/my-project.git (fetch)
#   origin  https://github.com/your-username/my-project.git (push)
```

**Step 3: Make your first changes**
```bash
# Create a file
echo "# My Project" > README.md

# Use the skill to commit
/git-commit-helper

# Push to GitHub
git push origin main
```

### Option B: Start Locally (Existing Project)

**Step 1: Initialize git in your project**
```bash
cd /path/to/your/project
git init

# Create initial commit
git add .
git commit -m "chore: initial commit

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

**Step 2: Create repository on GitHub**
1. Go to https://github.com → "+" → "New repository"
2. Repository name: `my-project`
3. **DO NOT** initialize with README (you already have code)
4. Click "Create repository"

**Step 3: Connect local to GitHub**
```bash
# Add GitHub as remote
git remote add origin https://github.com/your-username/my-project.git

# Push your code
git branch -M main
git push -u origin main
```

**Step 4: Verify**
```bash
# Check connection
git remote -v

# View your commits
git log --oneline
```

### Common Beginner Mistakes

**Mistake 1: Pushing to wrong repository**
```bash
# Always verify before pushing
git remote -v
```

**Mistake 2: Forgetting to stage files**
```bash
# Check what's staged
git status

# Stage files
git add file1.txt file2.txt
```

**Mistake 3: Committing everything with `git add .`**
```bash
# This stages EVERYTHING, including secrets
git add .

# Better: Stage specific files
git add src/main.py
git add README.md
```

**Mistake 4: Force push to main**
```bash
# NEVER DO THIS
git push --force origin main

# If you must force push, use --force-with-lease (safer)
git push --force-with-lease origin feature-branch
```

## Understanding Pull Requests (PRs)

A Pull Request (PR) merges your changes into someone else's repository (or another branch in your own repo). You're asking the owner to "pull" your changes into their code.

**Benefits:**
- Code review: Others can review your changes before merging
- Discussion: Comment on specific lines of code
- Testing: CI/CD runs tests before merge
- History: Creates clear record of what changed and why

### Creating a Pull Request

**Scenario**: You forked `bcarroll-wise/Quantitative-UXR` and want to contribute changes.

**Step 1: Make your changes on a branch**
```bash
# Create feature branch
git checkout -b feature/add-screener-builder

# Make changes, then commit
/git-commit-helper

# Push to YOUR fork
git push origin feature/add-screener-builder
```

**Step 2: Open Pull Request on GitHub**
1. Go to the **original repository** (e.g., `bcarroll-wise/Quantitative-UXR`)
2. You'll see a banner: "feature/add-screener-builder had recent pushes"
3. Click "Compare & pull request"
4. Fill in:
   - **Title**: `feat(screener): add screener builder skill`
   - **Description**: Explain what and why
   ```markdown
   ## Summary
   - Added interactive screener builder skill
   - Supports demographic, attitudinal, and behavioral questions
   
   ## Test plan
   - [ ] Tested with sample survey
   - [ ] Validated Qualtrics export
   
   Generated with [Claude Code](https://claude.com/claude-code)
   ```
5. Click "Create pull request"

**Step 3: Wait for review**
- Repository owner reviews your code
- They may request changes (add commits to same branch)
- Once approved, they merge your PR

### Pulling Changes (Staying Up-to-Date)

`git pull` downloads changes from GitHub and merges them into your local branch. It's two commands in one:
1. `git fetch` - Download changes
2. `git merge` - Merge changes into your branch

### Scenario 1: Update Your Local Copy

Someone else pushed changes to `main`. You want to update your local copy.

```bash
# Make sure you're on main
git checkout main

# Pull latest changes
git pull origin main

# Verify
git log --oneline -3
```

### Scenario 2: Sync Your Fork with Upstream

The original repository (`upstream`) has new changes. You want to update your fork (`origin`).

```bash
# Fetch changes from original repo
git fetch upstream

# Merge into your main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main
```

### Scenario 3: Update Feature Branch

You're working on a feature branch. Main has new changes. You want to include them.

```bash
# Fetch latest main
git checkout main
git pull origin main

# Switch to your feature branch
git checkout feature/my-feature

# Option A: Merge (creates merge commit)
git merge main

# Option B: Rebase (cleaner history, but rewrites history)
git rebase main

# Push (if you rebased, need force push)
git push origin feature/my-feature --force-with-lease
```

**Merge vs Rebase:**
- **Merge**: Preserves complete history, creates merge commit
- **Rebase**: Cleaner linear history, rewrites commits (use with caution)
- **When in doubt**: Use merge

### Handling Merge Conflicts

Two people edited the same lines of a file. Git doesn't know which version to keep. You must resolve manually.

**Example conflict:**
```bash
git pull origin main
# Auto-merging src/main.py
# CONFLICT (content): Merge conflict in src/main.py
# Automatic merge failed; fix conflicts and then commit the result.
```

**Step 1: Open conflicted file**
```python
def calculate_power(effect_size, alpha):
<<<<<<< HEAD
    # Your changes
    return power_analysis(effect_size, alpha, beta=0.2)
=======
    # Their changes
    return power_calc(effect_size, alpha, power=0.8)
>>>>>>> origin/main
```

**Step 2: Resolve conflict**

Choose which version to keep (or combine both):
```python
def calculate_power(effect_size, alpha, power=0.8):
    # Combined version
    return power_analysis(effect_size, alpha, beta=(1 - power))
```

**Step 3: Mark as resolved**
```bash
# Stage resolved file
git add src/main.py

# Commit the merge
git commit -m "chore: merge main and resolve conflicts

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"

# Push
git push origin feature/my-feature
```

## Common Beginner Git Commands

### Viewing Status and History

```bash
# See what's changed
git status

# See changes line-by-line (unstaged)
git diff

# See changes line-by-line (staged)
git diff --cached

# View commit history
git log

# Compact one-line history
git log --oneline

# Last 5 commits
git log --oneline -5

# View a specific commit
git show abc1234

# See who changed each line (blame)
git blame src/main.py
```

### Undoing Changes

```bash
# Undo changes in working directory (NOT staged)
git checkout -- file.txt

# Unstage a file (keep changes)
git reset HEAD file.txt

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) - DESTRUCTIVE
git reset --hard HEAD~1

# Revert a commit (creates new commit)
git revert abc1234
```

### Branching

```bash
# List branches
git branch

# List all branches (including remote)
git branch -a

# Create new branch
git branch feature/new-feature

# Create and switch to branch
git checkout -b feature/new-feature

# Switch branches
git checkout main

# Delete branch (local)
git branch -d feature/old-feature

# Delete branch (remote)
git push origin --delete feature/old-feature

# Rename current branch
git branch -m new-name
```

### Stashing (Temporary Save)

```bash
# Save current changes
git stash

# List stashes
git stash list

# Apply most recent stash
git stash apply

# Apply and remove stash
git stash pop

# Apply specific stash
git stash apply stash@{1}

# Delete stash
git stash drop stash@{0}
```

**Use case:** You're working on a feature but need to switch branches urgently.

```bash
# Save work-in-progress
git stash

# Switch to main
git checkout main

# ... do urgent fix ...

# Return to feature
git checkout feature/my-feature
git stash pop
```

## GitHub Basics

### Issues

Issues are like to-do items for your project.

**Creating an issue:**
1. Go to repository → "Issues" tab → "New issue"
2. Title: `Bug: Login form validation broken`
3. Description: Steps to reproduce, expected vs actual behavior
4. Labels: bug, high-priority, frontend
5. Assign: (optional) assign to someone

**Closing issues via commit:**
```bash
git commit -m "fix(auth): validate email format

Closes #42

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>"
```

GitHub automatically closes issue #42 when this commit is merged to main.

### Forking

A fork is your own copy of someone else's repository. You can make changes without affecting the original.

**When to fork:**
- Contributing to open source
- Experimenting with someone else's code
- Creating your own version of a project

**How to fork:**
1. Go to repository (e.g., `bcarroll-wise/Quantitative-UXR`)
2. Click "Fork" button (top-right)
3. Select your account
4. GitHub creates `your-username/Quantitative-UXR`

**Working with forks:**
```bash
# Clone YOUR fork
git clone https://github.com/your-username/Quantitative-UXR.git
cd Quantitative-UXR

# Add original as upstream
git remote add upstream https://github.com/bcarroll-wise/Quantitative-UXR.git

# Verify remotes
git remote -v
# origin    (your fork)
# upstream  (original repo)

# Keep your fork updated
git fetch upstream
git merge upstream/main
git push origin main
```

### Watching and Starring

**Starring:**
- Like "bookmarking" a repository
- Shows support for the project
- Access starred repos at github.com/stars

**Watching:**
- Get notifications for new issues, PRs, releases
- Settings: Watch → All Activity / Releases only / Ignore

### GitHub Actions (CI/CD)

Automated workflows run when you push code or create PRs. Common uses:
- Run tests
- Build application
- Deploy to production
- Lint code

**Example workflow** (.github/workflows/test.yml):
```yaml
name: Run Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt
      - run: pytest
```

## Troubleshooting Common Errors

### Error: "fatal: not a git repository"

**Cause:** You're not in a git repository directory.

**Fix:**
```bash
# Check if you're in right directory
pwd
ls -la | grep .git

# If no .git folder, initialize
git init

# Or navigate to correct directory
cd /path/to/your/repo
```

### Error: "Your branch is behind 'origin/main'"

**Cause:** Remote has changes you don't have locally.

**Fix:**
```bash
# Pull latest changes
git pull origin main
```

### Error: "Updates were rejected because the tip of your current branch is behind"

**Cause:** Someone else pushed changes. You need to pull first.

**Fix:**
```bash
# Pull and merge
git pull origin main

# Then push
git push origin main
```

### Error: "fatal: refusing to merge unrelated histories"

**Cause:** Two repositories with no common commits.

**Fix:**
```bash
git pull origin main --allow-unrelated-histories
```

### Error: "Permission denied (publickey)"

**Cause:** SSH key not configured or not added to GitHub.

**Fix Option 1: Use HTTPS instead**
```bash
# Change remote to HTTPS
git remote set-url origin https://github.com/username/repo.git
```

**Fix Option 2: Set up SSH key**
```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"

# Copy public key
cat ~/.ssh/id_ed25519.pub

# Add to GitHub:
# Settings → SSH and GPG keys → New SSH key
```

### Detached HEAD State

**Cause:** You checked out a specific commit instead of a branch.

**Fix:**
```bash
# See where you are
git status

# Create branch from current position
git checkout -b recover-branch

# Or return to main
git checkout main
```

### Error: "Please commit your changes or stash them before you merge"

**Cause:** You have uncommitted changes that would be overwritten.

**Fix:**
```bash
# Option 1: Commit changes
git add .
git commit -m "wip: save work in progress"

# Option 2: Stash changes
git stash

# Then pull
git pull origin main

# Restore stash if needed
git stash pop
```

## Git Command Cheatsheet

### Setup
```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git init
git clone <url>
```

### Basic Workflow
```bash
git status
git add <file>
git commit -m "message"
git push origin main
git pull origin main
```

### Branching
```bash
git branch <name>
git checkout <name>
git checkout -b <name>
git merge <branch>
git branch -d <name>
```

### Remotes
```bash
git remote -v
git remote add <name> <url>
git fetch <remote>
git push <remote> <branch>
```

### Inspection
```bash
git log
git log --oneline
git diff
git diff --cached
git show <commit>
git blame <file>
```

### Undo
```bash
git checkout -- <file>
git reset HEAD <file>
git reset --soft HEAD~1
git revert <commit>
git stash
git stash pop
```

## Notes

- Compatible with any Git repository
- Works with GitHub, GitLab, Bitbucket, etc.
- Follows industry best practices
- **Preserves authorship when contributing to other repos**
- **Enforces hard validation rules** - no secrets, debug code, or build artifacts
- Configurable via project .gitcommithelper.json (future feature)
- Integrates with Git hooks (pre-commit, commit-msg)
