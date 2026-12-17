# AGRI SAHAYA — deployment

## Deploy with GitHub + Render
1. Create a GitHub repository and upload these files: `agri_sahaya_multilingual_mobile.py`, `requirements.txt`, and `render.yaml`.
2. Sign in to https://render.com and choose **New → Blueprint**.
3. Connect the GitHub repository containing `render.yaml`.
4. Review the service and click **Apply**. Render will build and provide a public `onrender.com` URL.

The app listens on `0.0.0.0` and uses Render's `PORT` environment variable. It uses only Python's standard library, so no third-party packages are required.

## Important data-storage note
The farmer resource listings are stored in SQLite (`agri_sahaya.db`) beside the Python file. On a free hosting instance, local files may not be durable across restarts/redeploys. For reliable long-term resource listings, attach persistent storage (if supported by the selected hosting plan) or migrate the database to a managed database before public production use.
