# GitHub Repository Setup Instructions

Follow these steps to push this project to GitHub.

---

## Step 1: Create the Repository on GitHub

1. Go to https://github.com/new
2. Set Repository name: `Vehicle_Dynamics_and_Control`
3. Set visibility: **Public**
4. Do NOT initialize with README (we already have one)
5. Click **Create repository**

---

## Step 2: Initialize Git Locally

Open a terminal in the project root folder and run:

```bash
git init
git add .
git commit -m "Initial commit: Add simulation environment and project structure"
```

---

## Step 3: Connect to GitHub and Push

```bash
git remote add origin https://github.com/<your-username>/Vehicle_Dynamics_and_Control.git
git branch -M main
git push -u origin main
```

---

## Step 4: Add Collaborators

1. Go to your repository on GitHub
2. Click **Settings** → **Collaborators**
3. Click **Add people** and invite:
   - Rahul Kosanam
   - Dileep Rao Chilla

---

## Step 5: Recommended GitHub Settings

- Add a repository **description**: `KFT11030 - Path Following Control using Cascaded PID | WHZ Zwickau`
- Add **topics/tags**: `matlab`, `simulink`, `autonomous-driving`, `pid-controller`, `path-following`, `vehicle-dynamics`, `whz`
- Enable **Issues** for task tracking
- Optionally enable **GitHub Projects** for milestone tracking

---

## Recommended Branch Strategy

```
main          ← stable, presentation-ready
└── develop   ← integration branch
    ├── feature/lateral-pid
    ├── feature/longitudinal-pid
    └── feature/parameter-tuning
```
