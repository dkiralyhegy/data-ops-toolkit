---
name: git-helper
description: Git workflow assistant for daily development tasks. Use when user needs help with git commands, branch switching, merge requests, or general version control operations. Covers committing changes, switching branches, updating branches from origin/dev, creating merge requests from dev to main, and avoiding common git mistakes.
---

# Git Helper

Help with Git workflow commands following best practices for daily development work.

## Common Mistakes to Avoid

| Mistake | Why It's Bad | Correct Approach |
|---------|--------------|------------------|
| `git add .` | Adds ALL files including `.env`, dependencies, temporary files | `git add <specific-files>` or `git add -p` to review changes |
| Not pulling before switching | Branch gets out of sync, conflicts accumulate | `git pull --rebase` before switching branches |
| `git pull` without --rebase | Creates unnecessary merge commits | `git pull --rebase` for clean history |
| Merging dev into feature branch | Creates reverse integration, confusing history | `git rebase origin/dev` on feature branch |
| Force push to shared branches | Overwrites others' work | Never `git push --force` to shared branches |

## Recuperando de `git add .` acidental

Se você adicionou tudo ao staging e quer remover arquivos específicos:

```bash
# 1. Você já fez isso (adicionou tudo)
git add .

# 2. Remove do staging os arquivos que você NÃO quer no commit
git restore --staged arquivo1.sqlx arquivo2.js arquivo3.sqlx

# 3. Commita só o que restou no staging
git commit -m "sua mensagem"
```

**Importante:** `git restore --staged` **NÃO apaga** suas alterações — só remove os arquivos da área de staging. Suas mudanças continuam no disco.

**Alternativa (previne o problema):**
```bash
# Adiciona só os arquivos que você quer, um por um
git add arquivo1.sqlx arquivo2.js

# Ou usa modo interativo para escolher trechos
git add -p
```

## Daily Workflow (Feature Branch)

```bash
# 1. Check what changed
git status

# 2. Update current branch (avoids merge commits)
git pull --rebase

# 3. Add specific files (NEVER git add .)
git add arquivo1.sqlx arquivo2.js
# Or review changes interactively:
git add -p

# 4. Commit with descriptive message
git commit -m "feat: adiciona nova metrica contact_rate"

# 5. Push
git push

# 6. Return to dev and update
git switch dev
git pull --rebase

# 7. Integrate work into dev
git merge nome_da_branch
```

## Switching Branches

### Scenario 1: Switch to EXISTING branch

```bash
git switch nome-da-branch
git pull  # Bring latest changes from that branch
```

### Scenario 2: Switch to existing branch that needs update from dev

```bash
git switch nome-da-branch
git fetch origin
git merge origin/dev    # Or: git rebase origin/dev (cleaner)
```

### Scenario 3: Create NEW branch from dev

```bash
git switch dev
git pull --rebase
git switch -c nova-branch  # Creates branch from updated dev
```

### Scenario 4: Current work unfinished, need to switch

```bash
# Option A: Stash changes
git stash
git switch outra-branch
# ... work on other branch ...
git switch primeira-branch
git stash pop

# Option B: Commit what you have
git add .
git commit -m "wip: trabalho em andamento"
git switch outra-branch
```

## Merge Request: dev → main

Using GitLab CLI (`glab`):

```bash
# 1. Ensure dev is up to date
git switch dev
git pull --rebase

# 2. Create merge request
glab mr create --source dev --target main --title "Release: descricao das alteracoes"
```

Or via web interface:
1. Go to GitLab project
2. Create MR from `dev` to `main`
3. Fill title and description with changes summary
4. Assign reviewers if needed
5. Create and wait for approval

## Commit Message Convention

Follow conventional commits format:

```
<type>: <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `docs`: Documentation changes
- `test`: Test additions/changes
- `chore`: Maintenance tasks

**Examples:**
```
feat: adiciona métrica contact_rate por produto
fix: corrige erro no pipeline de retenção
refactor: otimiza query de vendas
docs: atualiza README com novos campos
```

## Troubleshooting

### Merge conflicts during rebase
```bash
git pull --rebase
# Conflict occurs
# Edit files to resolve
git add .
git rebase --continue
# If too complex, abort:
git rebase --abort
```

### Push rejected after rebase
```bash
# Rebase rewrote history - need force push
git push --force-with-lease  # Safer than --force
```

### Wrong branch, need to move commit
```bash
git switch correct-branch
git switch -c temp-branch  # From wrong branch
git log  # Copy commit hash
git cherry-pick <hash>
git switch wrong-branch
git reset --hard HEAD~1  # Remove from wrong branch
git switch temp-branch
git switch correct-branch
git merge temp-branch
```

### Accidentally committed to wrong branch
```bash
git reset --soft HEAD~1  # Undo commit, keep changes
git switch correct-branch
git add .
git commit -m "correct message"
```
