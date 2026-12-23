# Chenkai Bao (鲍辰恺) — Personal Homepage

Personal academic homepage for **Chenkai Bao (OrionChan2004)**, built with Jekyll and based on the [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io) template.

## Deployment to GitHub Pages

1. Create a public repository on GitHub named **`OrionChan2004.github.io`** under your account `OrionChan2004`.
2. Push this local repository to GitHub:
   ```bash
   git remote add origin https://github.com/OrionChan2004/OrionChan2004.github.io.git
   git branch -M main
   git push -u origin main
   ```
3. In the repository's **Settings → Pages**, select **Deploy from a branch** → branch **`main`** → folder **`/ (root)`**, then save.
4. Your homepage will be live at **`https://orionchan2004.github.io`** within 1–2 minutes.

## Where to Edit Content

- `_config.yml`: Site title, bio, avatar, email, GitHub, Google Scholar, LinkedIn, ORCID.
- `_data/navigation.yml`: Top navigation bar links.
- `_pages/includes/intro.md`: Bio & research interests.
- `_pages/includes/news.md`: News timeline.
- `_pages/includes/pub.md`: Publications & working papers.
- `_pages/includes/others.md`: Internships & education.
- `_pages/includes/honers.md`: Honors, scholarships, and competition awards.
- `images/avatar.jpg`: Profile avatar photo.
