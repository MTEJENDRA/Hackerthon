# How to push this project to GitHub

Your project is already a **Git repository** with one commit. Follow these steps to put it on GitHub.

---

## Step 1: Create a new repository on GitHub

1. Go to **https://github.com** and sign in.
2. Click the **+** (top right) → **New repository**.
3. Choose a **Repository name** (e.g. `ser-demo-ui` or `speech-emotion-recognition`).
4. Leave it **empty**: do **not** add a README, .gitignore, or license (you already have them locally).
5. Click **Create repository**.

---

## Step 2: Connect and push from your PC

Open **PowerShell** or **Command Prompt**, go to your project folder, then run (replace `YOUR_USERNAME` and `REPO_NAME` with your GitHub username and repo name):

```bash
cd "c:\Users\malli\OneDrive\Documents\OFFLINE-3"

git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git

git branch -M main

git push -u origin main
```

**Example:** If your GitHub username is `johndoe` and the repo is `ser-demo-ui`:

```bash
git remote add origin https://github.com/johndoe/ser-demo-ui.git
git branch -M main
git push -u origin main
```

---

## Step 3: If GitHub asks for login

- **Username:** your GitHub username.
- **Password:** use a **Personal Access Token**, not your GitHub password.
  - GitHub → **Settings** → **Developer settings** → **Personal access tokens** → create a token with `repo` scope, then paste it when asked for password.

After this, your project will be on GitHub. You can add the new README and push again if you want:

```bash
git add README.md PUSH_TO_GITHUB.md
git commit -m "Add README and push instructions"
git push
```
