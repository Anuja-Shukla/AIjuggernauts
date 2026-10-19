# AIjuggernauts

AI products and consulting site (aijuggernauts.com), built with Jekyll on GitHub Pages.

- `index.md`, `ai-clinic.md`, `chakravyuha-ai.html`, `consulting.md`, `contact.md` — main pages
- Contact form is a pop-up (in `_layouts/default.html`) that posts to FormSubmit; `contact.md` is the no-JavaScript fallback
- `healthx/` and `skillx/` are redirects (HealthX was renamed AI Clinic; SkillX merged into AI Consulting)
- `ai-news/` + `_data/ai_news.json` — AI News feed (no longer in the menu), refreshed daily by `.github/workflows/update-ai-news.yml`
  (AIStudyTools also reads this feed to pick newsletter topics)
- `assets/videos/` — AI Clinic (healthx-*), training (skillx-*) and Chakravyuha AI explainer videos

The free teaching tools, simulations and newsletter moved to aistudytools.com, and
Conferences, Faculty Jobs and the Reference Checker moved to theresearchschool.com.
The old URLs under `tools/`, `simulations/`, `newsletter/`, `conferences/` and `jobs/`
are small redirect pages so existing links and shared games keep working.
