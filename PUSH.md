# Upload to GitHub — 3 steps

The local repo is ready and the remote is already configured:
`https://github.com/ayushkrvatsa/powerbi-adventureworks-internship.git`

## Step 1 — Create the empty repo on GitHub

1. Open https://github.com/new while signed in as **ayushkrvatsa**.
2. Repository name: `powerbi-adventureworks-internship`
3. Leave it **public**, and **do not** tick "Add a README", ".gitignore" or a licence (the local repo already has them).
4. Click **Create repository**.

## Step 2 — Push

Open Git Bash and run:

```bash
cd "C:/Users/Ayush Kumar/PowerBI-Internship-Submission"
git push -u origin main
```

Windows will pop up a **Git Credential Manager** sign-in window. Sign in to GitHub (browser or PAT). That is the only part that needs your account — I cannot do it from here because no GitHub credentials are stored on this machine.

## Step 3 — Verify

Refresh the GitHub repo page. You should see:
- `Nexvia 1.pbix`
- `PowerBI-Internship-Presentation.pptx`
- `README.md`
- a `docs/` folder with setup, architecture, user guide, presentation, RLS, reflection draft and the diagram

## Later, after any final changes in Power BI

```bash
cd "C:/Users/Ayush Kumar/PowerBI-Internship-Submission"
cp "C:/Users/Ayush Kumar/OneDrive/Documents/Nexvia 1.pbix" "Nexvia 1.pbix"
git add -A
git commit -m "Update report"
git push
```
