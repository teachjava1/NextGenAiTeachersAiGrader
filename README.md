# NextGen Ai Teachers – AI Grader

NextGen Ai Teachers is an AI-powered grading assistant for teachers.
It lets you upload a rubric and student work and generates rubric-aligned
scores plus a clean Teacher Comment Summary for Canvas or Google Classroom.

## Features

- Login / registration with Free and Pro plans
- Free plan with daily grading limit
- Pro plan unlocked via Stripe subscription
- Upload rubric and student files (DOCX, PDF, TXT, CSV, code, XLSX)
- Uses OpenAI to generate detailed, plain-text feedback
- Auto-copy Teacher Comment Summary to clipboard in the UI

## Local Development

1. Create a virtual environment (optional but recommended):

   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and fill in:

   - `OPENAI_API_KEY`
   - `FLASK_SECRET_KEY`
   - `STRIPE_SECRET_KEY`
   - `STRIPE_PUBLISHABLE_KEY`
   - `STRIPE_PRICE_ID`
   - `STRIPE_WEBHOOK_SECRET`

4. Run the app:

   ```bash
   python3 app.py
   ```

Then open `http://127.0.0.1:5000` in your browser.

## Deploying on Render

1. Push this repo to GitHub.
2. In Render, create a **New Web Service** and connect the repo.
3. Use:

   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn app:app`

4. In Render → Environment, add:

   - `OPENAI_API_KEY`
   - `FLASK_SECRET_KEY`
   - `STRIPE_SECRET_KEY`
   - `STRIPE_PUBLISHABLE_KEY`
   - `STRIPE_PRICE_ID`
   - `STRIPE_WEBHOOK_SECRET`

5. Deploy. Your public URL can be used as the business website in Stripe.

The `/` route serves a simple landing page for Stripe/business review.
The `/app` route serves the main grading UI.
