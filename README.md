# egoces.github.io

Landing page for **Ego-CES: A Benchmark for Criterion-Driven Episode Segmentation in Continuous Egocentric Video**.

## Publish to `https://egoces.github.io`

1. On GitHub, open the **`egoces`** organization and create a **public** repository named **`egoces.github.io`** (leave it empty—no README or `.gitignore`).
2. From PowerShell inside this `website/` folder, run:

```powershell
cd d:\research\ss\EgoCES_prism\website
git init -b main
git add .
git commit -m "Initial Ego-CES landing page"
git remote add origin https://github.com/egoces/egoces.github.io.git
git push -u origin main
```

3. Open **`https://github.com/egoces/egoces.github.io/settings/pages`** and confirm:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)`
4. Wait 1–2 minutes and visit **`https://egoces.github.io`**.
