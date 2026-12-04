# SME-CU Digital Docs — គម្រោងសាប៊ូ

Static web portal for the **SME Coordination Unit (`អ.ស.ត.ម.`)** Soap Project, ready for **GitHub Pages**.

## Pages

| Path | Description |
| --- | --- |
| `index.html` | Main portal hub linking to all 4 tools |
| `registration/` | Registration Information PWA (enterprise size, requirements, document checklist & fees) |
| `checklist.html` | Printable A4 Required Document Checklist (12 sections, `localStorage` state) |
| `workflow.html` | Interactive 12-step application process flowchart |
| `complaint-form.html` | Customer complaint submission form (prototype storing to `localStorage`) |

## Deploy to GitHub Pages

1. Create a new **Public** repository on GitHub (e.g., `sme-cu-docs`).
2. Push this folder to GitHub:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)` → click **Save**
4. After ~1 minute, your site will be live at `https://<your-username>.github.io/<your-repo>/`.

