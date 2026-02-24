---
name: github-deployer
description: Automates the process of uploading local code to a GitHub repository. Use this skill when the user wants to push their current project, initialize a repository, or create a new one on GitHub.
---

# GitHub Deployer Skill

This skill handles the end-to-end workflow of moving local code to GitHub.

## Workflow

1. **Verify Git Initialization**:
   - Check if a `.git` directory exists in the project root.
   - If it doesn't exist, run `git init`.

2. **Verify .gitignore**:
   - Ensure a `.gitignore` file exists to avoid uploading sensitive information or heavy dependencies (like `node_modules`).
   - If missing, suggest creating one based on the project type.

3. **Stage and Commit**:
   - Run `git add .` to stage all files.
   - Prompt the user for a commit message, or use a default one like "Initial commit from Antigravity".
   - Run `git commit -m "[message]"`.

4. **GitHub Repository Creation (Using MCP)**:
   - Use the `github` MCP server tools to check if the repository exists on the user's account.
   - If it does not exist, use the MCP tool to create a new repository.

5. **Connect and Push**:
   - Add the remote origin: `git remote add origin https://github.com/[username]/[repo-name].git`.
   - Rename the branch to main if necessary: `git branch -M main`.
   - Push to GitHub: `git push -u origin main`.

## Usage Guidelines

- **Always verify the remote**: Before adding a remote, check if one already exists using `git remote -v`.
- **Handling Errors**: If a push fails due to authentication, remind the user that the `github` MCP must be configured with a valid Personal Access Token (PAT).
- **Communication**: Keep the user informed at each step (Initializing, Committing, Creating Repo, Pushing).

## Example Commands

```bash
# Initialize
git init

# Check status
git status

# Add remote
git remote add origin https://github.com/user/repo.git

# Push
git push -u origin main
```
