# Green Basket — deployment

## Important: GitHub Pages is not a Django host
This project uses Django, Python views, sessions, a database and server-side routes. GitHub Pages only serves static files, so it cannot run this application. Use GitHub to store the code and Render (or another Python/Django host) to run it.

## Deploy on Render
1. Extract this ZIP and push the **contents** of `Green-Basket-main` to a GitHub repository (so `manage.py`, `requirements.txt` and `render.yaml` are at repository root).
2. In Render, choose **New + → Blueprint**, connect the GitHub repository and approve the `render.yaml` configuration.
3. After deployment, open the `onrender.com` URL shown by Render.
4. If you use a custom domain, update `DJANGO_ALLOWED_HOSTS` and `DJANGO_CSRF_TRUSTED_ORIGINS` in Render environment variables.
5. Add `RAZORPAY_KEY_ID` and `RAZORPAY_SECRET_KEY` as Render environment variables if payment functionality is needed. Use fresh credentials from Razorpay; do not reuse credentials that were previously committed to a public repository.

## Important data note
The project currently uses SQLite (`db.sqlite3`). This is suitable for a basic test deployment, but the database may not be durable across service replacement/redeployments on ephemeral hosting. For a real store, configure managed PostgreSQL and migrate the data before relying on live orders/users. Uploaded media also needs persistent storage or an external media service on production hosting.

## Local run
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Set `DJANGO_DEBUG=True` locally if needed.
