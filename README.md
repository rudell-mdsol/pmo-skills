# PMO & Developer Copilot Skills

This repository contains a collection of custom GitHub Copilot Agent Skills designed to automate program management, engineering reviews, and agile workflows. 

Copilot automatically reads the `.github/skills/` directory to learn these custom behaviors and makes them available as slash commands in Copilot Chat.

---

## 🛠 Available Skills

### 1. Compass Performance Review
**Command:** `/compass-perf-review-strict`

Acts as an objective Engineering Performance Review Evidence Analyst. It scans your GitHub activity chronologically to reconstruct your work history and drafts an evidence-backed performance review based on your 3DEXPERIENCE Compass Scorecard.

---

## 🚀 How to Use These Skills

You have two options for using the skills in this repository depending on your workflow:

### Option 1: Install Globally (Recommended for Team Members)
If you want to use the `/compass-perf-review-strict` command in **any** repository on your computer, you need to save it to your local global Copilot folder. 

1. Clone this repository to your local machine.
2. Open your Terminal (Mac/Linux) or PowerShell (Windows).
3. Create your global skills directory and copy the skill over:

**Mac/Linux:**
```bash
mkdir -p ~/.copilot/skills/compass-perf-review-strict
cp -r .github/skills/compass-perf-review-strict/SKILL.md ~/.copilot/skills/compass-perf-review-strict/
