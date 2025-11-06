# ⚙️ CI/CD Pipeline using GitHub Actions

This project demonstrates how to **automate testing and deployment** using **GitHub Actions**.

## 🎯 Objective
Learn how to trigger workflows on code pushes, automatically run tests, and deploy artifacts to hosting platforms.

## 🧩 Workflow Description
The workflow defined in `.github/workflows/main.yml`:
- Triggers on every push to the `main` branch.
- Sets up **Node.js** as the runner environment.
- Installs dependencies and runs tests.
- Builds the project using `npm run build`.
- (Optionally) deploys build artifacts to GitHub Pages or another platform.

## 🚀 Expected Output
- A fully automated CI/CD pipeline that builds and tests your React app on every push.
- Workflow status visible in the **Actions** tab.
- Automatic deployment (if configured).

## ▶️ How to Use
1. Push your project to GitHub.
2. Add this workflow file under `.github/workflows/main.yml`.
3. Push your changes to the **main** branch.
4. Check the **Actions** tab in GitHub to see the workflow running.
