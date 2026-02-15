# CLAUDE CODE INSTRUCTIONS

## What to say to Claude Code

Open a terminal in this folder and run `claude`. Then paste this prompt:

---

I have a static site in this folder (index.html + README.md) that I want to publish to GitHub Pages. Please do the following:

1. Initialize a git repo in this folder
2. Create a new public GitHub repo called "replacement-migration" using the GitHub CLI (gh)
3. Add all files, commit, and push to main
4. Enable GitHub Pages on the main branch (root)
5. Tell me the live URL when done

---

## Prerequisites

Make sure you have these installed before running Claude Code:

- **git** (you almost certainly have this)
- **GitHub CLI** (`gh`) — install from https://cli.github.com/
  - Mac: `brew install gh`
  - Windows: `winget install GitHub.cli`
- Run `gh auth login` first if you haven't authenticated

## That's it

Claude Code will handle the git init, repo creation, push, and Pages setup.
Your site will be live at: https://YOUR-USERNAME.github.io/replacement-migration/
