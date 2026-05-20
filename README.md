# japan-corp-tax-accounting

Shared Git repository for the `japan-corp-tax-accounting` Codex skill.

## Purpose

Use this repository as the single source of truth for the skill across multiple devices.

## Repository contents

- `SKILL.md`
- `agents/openai.yaml`
- `assets/`
- `references/`

## Recommended sync workflow

1. Create an empty remote repository on GitHub.
2. Add the remote on this machine:

```powershell
git remote add origin <YOUR_REMOTE_URL>
git branch -M main
git add .
git commit -m "Initial shared skill"
git push -u origin main
```

3. On the second machine, clone the same repository:

```powershell
git clone <YOUR_REMOTE_URL>
```

4. After editing on either machine, sync with:

```powershell
git add .
git commit -m "Update skill"
git push
```

5. Before editing on the other machine, pull first:

```powershell
git pull
```

## Suggested location

Keep the repository in a stable folder, not inside a temporary date-based chat workspace.

Current repository path on this machine:

`C:\Users\nwz04\Documents\Codex\shared-skills\japan-corp-tax-accounting`
