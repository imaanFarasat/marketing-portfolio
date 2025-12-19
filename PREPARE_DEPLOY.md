# Portfolio Deployment Preparation

This document lists the files and folders that have been configured to be **excluded** from GitHub and Netlify deployments to ensure a clean, professional repository.

## 🚫 Excluded Files (Local Only)
These files will reside on your local machine but will not be uploaded to GitHub.

### 1. Helper Scripts
*   `*.ps1` (PowerShell scripts used for automation)
*   `*.py` (Python scripts used for image fixing and text correction)
*   **Location:** Root and `emails/` directory.

### 2. Temporary/Tooling Folders
*   `fetch images/`: Contains raw image fetching scripts and temporary downloads.
*   `.vscode/`: Your local editor configuration.
*   `.gemini/`: AI Assistant internal files.

### 3. Temporary Files
*   `check.html`: A temporary check file.
*   `*.log`: Log files.

## ✅ Files Ready for Deployment
Everything else in the `Portfolio 001` folder is ready to go, including:

*   `index.html` (Homepage)
*   `pages/` (Portfolio Sub-pages)
*   `emails/` (Email HTML templates - *cleaned versions only*)
*   `landing-pages/` (Landing page templates)
*   `assets/` (Images, CSS, JS, Data)
*   `data/` (JSON/CSV data for reports)

## Next Steps
1.  **Initialize Git:** `git init` (if not already done)
2.  **Add Files:** `git add .` (The `.gitignore` will automatically filter out the excluded files)
3.  **Commit:** `git commit -m "Initial portfolio commit"`
4.  **Add Remote:** `git remote add origin https://github.com/imaanFarasat/marketing-portfolio.git`
5.  **Push:** `git push -u origin main`
6.  **Deploy:** Connect Netlify to your GitHub repo.
