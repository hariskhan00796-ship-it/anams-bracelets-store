# Anam's Bracelet Shop

This project is a Django storefront and JSON API. Products, stock, orders, and store settings are stored in PostgreSQL in production; product and site images are stored in an S3-compatible cloud bucket. The admin dashboard uses Django staff authentication and database-backed sessions. The browser's `localStorage` is used only for the customer's cart.

## Run locally on Windows

In PowerShell, copy the example environment file and install the dependencies:

```powershell
Copy-Item .env.example .env.local
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py seed_products
.\.venv\Scripts\python.exe manage.py createsuperuser
.\.venv\Scripts\python.exe manage.py runserver
```

Set a unique `DJANGO_SECRET_KEY` in `.env.local` before deploying or sharing a development environment. Local development uses SQLite unless `DATABASE_URL` is set. Open `http://127.0.0.1:8000/` for the shop and `http://127.0.0.1:8000/manage/` for the owner dashboard. Do not double-click `index.html` or use a static file preview: it is a Django template, so the `{% ... %}` and `{{ ... }}` tags only render when Django serves the page.

The dashboard requires a Django staff account. `createsuperuser` securely prompts for the initial username and password. Change the password later with:

```powershell
.\.venv\Scripts\python.exe manage.py changepassword YOUR_USERNAME
```

## Store management

After signing in at `/manage/`, add products, set price and stock, and type a category such as `Bracelets` or `Shirts`. Categories are generated from active products, so new categories appear in the storefront automatically. Set stock to zero to mark an item sold out. Website content and settings include the announcement, contact details, WhatsApp number, social links, shipping prices, and store photos.

Products with existing orders cannot be deleted; hide them instead to preserve the order history. Checkout recalculates prices and shipping on the server, checks stock, and decrements inventory in a database transaction.

## Set up PostgreSQL and image storage

Create a PostgreSQL database and an S3-compatible storage bucket before deploying. Supabase can provide both services:

1. Create a Supabase project and copy its PostgreSQL connection string from **Project Settings → Database**. Use the provider's recommended connection method for serverless deployments.
2. Create a Storage bucket. From **Storage → S3 Connection**, copy the S3 access key, secret key, region, and endpoint. The access keys are private server credentials; never put them in browser code or commit them to GitHub.
3. Copy `.env.example` to `.env.local` for local use. Fill in `DATABASE_URL`, `DJANGO_SECRET_KEY`, and `DJANGO_ALLOWED_HOSTS`. For cloud uploads, also fill in `AWS_STORAGE_BUCKET_NAME`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_REGION_NAME`, and `AWS_S3_ENDPOINT_URL`. Keep `AWS_S3_ADDRESSING_STYLE=path` for Supabase. Leave these storage values empty to use bundled photos locally.

The S3 credentials are used by Django only. Uploaded photos are stored in the configured bucket and served using signed URLs. On Vercel, uploads are disabled until cloud storage is configured; do not rely on Vercel's temporary local filesystem for uploaded files.

## Deploy to Vercel

This is Django, not a Node/Next.js app. Vercel detects `manage.py`, installs `requirements.txt`, runs Django's static collection, and serves the WSGI application. Connect the GitHub repository to Vercel and add the following variables under **Project Settings → Environment Variables** for each environment you deploy:

| Variable | Required value |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `DJANGO_SECRET_KEY` | Long, unique random secret; do not reuse the example |
| `DJANGO_DEBUG` | `0` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated Vercel and custom domain hostnames, without `https://` |
| `AWS_STORAGE_BUCKET_NAME` | Cloud bucket name |
| `AWS_ACCESS_KEY_ID` | S3-compatible access key |
| `AWS_SECRET_ACCESS_KEY` | S3-compatible secret key |
| `AWS_S3_REGION_NAME` | Region supplied by the storage provider |
| `AWS_S3_ENDPOINT_URL` | S3 endpoint supplied by the storage provider |
| `AWS_S3_ADDRESSING_STYLE` | `path` for Supabase Storage |

Set `DJANGO_ALLOWED_HOSTS` to include the Vercel domain, for example `your-project.vercel.app`, and any custom domain. For Vercel Preview deployments, use the specific Preview hostnames or an appropriate `.vercel.app` wildcard.

After connecting the project and adding its environment variables, deploy. Then install and link the Vercel CLI and initialize the production database:

```powershell
vercel env run -e production -- python manage.py migrate
vercel env run -e production -- python manage.py seed_products
```

Create the first production staff account securely by running:

```powershell
vercel env run -e production -- python manage.py createsuperuser
```

The command prompts for the username, email, and password. If you prefer a non-interactive setup, add `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_EMAIL`, and `DJANGO_SUPERUSER_PASSWORD` to Vercel temporarily and run `createsuperuser --noinput`; remove the password variable after the account is created. Django hashes the saved password and protects dashboard access with authenticated sessions. No separate plaintext `ADMIN_PASSWORD` is used.

Open `https://your-domain/manage/` and sign in with that staff account. Use **Change password** in the dashboard to rotate the password. Run the migration command after deploying future model changes.

## Verify changes

Run these checks from the project directory:

```powershell
.\.venv\Scripts\python.exe manage.py check
.\.venv\Scripts\python.exe manage.py makemigrations --check --dry-run
.\.venv\Scripts\python.exe manage.py test
```

This project has no `npm run build`; Django's checks, migrations, tests, and Vercel deployment build are the relevant validation steps.
