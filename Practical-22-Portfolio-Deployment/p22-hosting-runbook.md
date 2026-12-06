# Experiment 22: Static Portfolio Deployment Runbook (GitHub Pages)

- **Component:** `p22-portfolio/index.html` (publishing directory: `p22-portfolio/`)
- **Target Host:** GitHub Pages (`https://<username>.github.io/arshpreet-2610990230-iwt-portfolio/`)
- **Repository Name:** `arshpreet-2610990230-iwt-portfolio`
- **Build Requirement:** None (static HTML5 with inline CSS3 and vanilla DOM clipboard JavaScript)
- **Verification:** GitHub Actions Pages workflow completion, HTTP `200 OK` status in DevTools **Network**, and zero errors in **Console**

---

## 1. Pre-Deployment Package Check

1. Confirm `p22-portfolio/index.html` resides at the root of `p22-portfolio/` with zero broken external file paths.
2. Confirm internal section navigation (`#about`, `#projects`, `#skills`, `#repo`) and `mailto:arshpreet0230.becse26@chitkara.edu.in` resolve locally.
3. Confirm `#copy-cmd-btn` executes the clipboard copy handler and updates `#copy-status` (`aria-live="polite"`).

---

## 2. Repository Setup & Upload Runbook

1. Sign in to GitHub and create a public repository named `arshpreet-2610990230-iwt-portfolio`.
2. Open PowerShell inside `p22-portfolio/` and push `index.html` to the `main` branch:
   ```powershell
   cd p22-portfolio
   git init
   git add index.html
   git commit -m "Publish static portfolio site"
   git branch -M main
   git remote add origin https://github.com/<username>/arshpreet-2610990230-iwt-portfolio.git
   git push -u origin main
   ```

---

## 3. GitHub Pages Activation Steps

1. Open the repository on GitHub and select **Settings -> Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose branch `main` and directory `/ (root)`, then click **Save**.

---

## 4. Post-Deployment Verification Checklist

1. Open the repository **Actions** tab and wait until the `pages build and deployment` workflow succeeds.
2. Navigate to `https://<username>.github.io/arshpreet-2610990230-iwt-portfolio/` with Chromium DevTools (`F12`) open.
3. Verify in **Network** that `index.html` returns `200 OK` over HTTPS and confirm zero errors appear in **Console**.
4. Test `#copy-cmd-btn` on the live URL to verify `#copy-status` reports `Command copied.` (or manual copy fallback when clipboard permissions are restricted).
