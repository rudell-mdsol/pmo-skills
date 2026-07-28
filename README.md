# PMO & Developer Copilot Skills

This repository contains a collection of custom GitHub Copilot Agent Skills designed to automate program management, engineering reviews, and agile workflows. 

Copilot automatically reads the `.github/skills/` directory in this repository to learn these custom behaviors and makes them available as slash commands in Copilot Chat.

---

## 🛠 Available Skills

### 1. Compass Performance Review
**Command:** `/compass-perf-review-strict`

Acts as an objective Engineering Performance Review Evidence Analyst. It scans your GitHub activity chronologically to reconstruct your work history and drafts an evidence-backed performance review based on your 3DEXPERIENCE Compass Scorecard.

#### How to use it:
1. Open this repository (or any workspace where you have installed this skill locally) in **VS Code** or on **GitHub.com**.
2. Open the **Copilot Chat** panel.
3. Type `/` in the chat box to bring up the command menu and select `/compass-perf-review-strict`.
4. Hit **Enter** to execute it (or append a quick message like `/compass-perf-review-strict Let's start my review`).
5. Copilot will immediately lock into the Evidence Analyst persona, ask for your date range, query your repository activity for confirmation, and request your scorecard. Answer its prompts sequentially!

---

## ⚙️ How to Add a New Skill

To add a new skill to this repository:
1. Create a new folder under `.github/skills/` (e.g., `.github/skills/issue-triage/`).
2. Create a `SKILL.md` file inside that new folder.
3. Add the required YAML frontmatter at the top of the file (must include `name` and `description`). The `name` you define here becomes your slash command.
4. Write your markdown instructions below the frontmatter. Copilot will automatically discover it!
