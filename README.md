# Python Lab — 40-question Flask assessment

## Project files
- `app.py` — Flask routes, password/session authentication, and loading the question bank.
- `templates/login.html` — password-protected login page.
- `templates/index.html` — assessment interface; questions are injected by Flask from JSON.
- `templates/setup_error.html` — setup warning page.
- `data/questions.json` — single source of truth for questions, expected answers, marks, and explanations.
- `requirements.txt` — Flask dependency.
- `public/` — retained project static assets.

## Assessment settings
- 40 questions; 60 minutes; 100 total marks; syllabus sections 1–15.

## Add or edit questions
Edit only `data/questions.json`. Each question needs `id`, `topic`, `type`, `prompt`, `expected`, `marks`, `options`, `correct_index`, and `explanation`. For non-MCQ questions, use `options: null` and `correct_index: null`. Keep IDs unique. The displayed question count and total marks are calculated from this file.

## Vercel environment variables
Set `ASSESSMENT_PASSWORD` and `SESSION_SECRET` in Vercel Project → Settings → Environment Variables. Do not commit actual secrets to GitHub. Apply variables to Production (and Preview if needed), then redeploy.

## Deploy
Keep the existing Vercel project. Commit and push the complete project structure. Login is at `/`; assessment is at `/assessment` and requires an authenticated session. `/logout` clears the session. `/health` returns status.

## Notes
Written and programming responses are included in the downloadable teacher report but are not automatically executed or graded.
