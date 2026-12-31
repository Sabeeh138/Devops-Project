# VeriDrive

VeriDrive is a car-rental risk review prototype. It analyzes user-submitted text or posts from a Mastodon account and presents a risk score, confidence, and reasons for the recommendation. Reviewers can inspect stored analyses and record their own decisions in an admin dashboard.

The React frontend calls a FastAPI backend. The scoring engine combines an XGBoost toxicity model with a sentiment model. Firebase provides email/password sign-in and Firestore persistence for analyses, review decisions, and notifications. The project includes scripts for sentiment training, drift checks, and MLflow model promotion.

## Run locally

Use Python 3.11, Node.js 20 or newer, npm, and Git LFS. From the repository root, download the LFS datasets and enter the application directory.

```sh
git lfs pull
cd "devops project"
python -m venv venv
```

Activate the environment with `source venv/bin/activate` on macOS or Linux, or `./venv/Scripts/Activate.ps1` in PowerShell. Install the backend dependencies and start the API.

```sh
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

The API exposes [interactive documentation](http://localhost:8000/docs) and a [health endpoint](http://localhost:8000/health). The default `TRANSFORMERS` mode loads `toxicity_model_v3.pkl` from the application directory. For sentiment, it tries the MLflow registry when configured, then a local `sentiment_model/` directory, then a pretrained DistilBERT model from Hugging Face. The first run may download model weights.

In a second terminal, run the frontend from the repository root.

```sh
cd "devops project/frontend"
npm install
npm run dev
```

Open [the local frontend](http://localhost:5173). To build the static frontend, run `npm run build` in the same directory.

## Configure integrations

Place backend settings in `devops project/.env`. Set `APP_ENV` in the process environment to select an additional `.env.<environment>` file when needed.

| Feature | Configuration |
| --- | --- |
| Saved analyses and email/password sign-in | Enable Firestore and Email/Password sign-in in a Firebase project. Set `FIREBASE_SERVICE_ACCOUNT` to the path to its service-account JSON on the backend. Use the matching Firebase web app configuration in [`frontend/src/firebase.js`](devops%20project/frontend/src/firebase.js). |
| Mastodon sign-in | Set `MASTODON_INSTANCE`, `MASTODON_CLIENT_ID`, `MASTODON_CLIENT_SECRET`, and `MASTODON_REDIRECT_URI`. Register the exact callback URI with Mastodon. The local callback is `http://localhost:8000/auth/mastodon/callback`. |
| Admin dashboard | Set `ADMIN_USERNAME`, `ADMIN_PASSWORD`, and `JWT_SECRET` on the backend. Open `/#/admin` in the frontend. |
| Separate frontend and API hosts | Set backend `FRONTEND_URL` to the frontend origin. Set `VITE_BACKEND_URL` in `frontend/.env.local` for development or in the frontend build environment for deployment. Use the API base URL without a trailing slash. |
| MLflow model registry | Set `MLFLOW_TRACKING_URI` and `MLFLOW_MODEL_ALIAS` to load a registered sentiment model. The default alias is `Production`. |

Keep service-account files, OAuth secrets, admin credentials, and JWT secrets outside version control. The manual submission endpoint returns a result ID. Opening the saved result requires Firestore.

## API overview

| Endpoint | Purpose |
| --- | --- |
| `GET /health` | Report inference service status. |
| `GET /login/mastodon` | Start the Mastodon sign-in flow. |
| `POST /analyze/manual/text` | Analyze up to ten submitted posts with an optional `bio` and return a result ID. |
| `GET /get_analysis/{result_id}` | Retrieve a stored result. |
| `POST /user/analyze` | Submit an analysis with a Firebase ID token. |
| `GET /admin/records` | List analyses for review with an admin token. |

## Tests, Docker, and MLOps

The regression fixture requires the checked-in toxicity model and two generated sentiment artifacts. Train the sentiment model and run the suite from `devops project/` with the Python environment active and Git LFS files downloaded.

```sh
python train_sentiment.py
```

The training script writes `models/sentiment_model.joblib` and `models/sentiment_vectorizer.joblib`. Type `quit` when it opens the interactive prediction prompt, then run the regression suite.

```sh
python -m pytest test_regression.py
```

The suite checks scoring behavior, response structure, determinism, and latency.

Build and start the backend container from `devops project/`.

```sh
docker build -t veridrive .
docker run --rm -p 127.0.0.1:8000:8000 veridrive
```

The image runs the API as a non-root user and uses `/health` as its health check. For Firestore in Docker, mount the service-account file at runtime and set `FIREBASE_SERVICE_ACCOUNT` to the container path.

- [`transformers_sentiment.py`](devops%20project/transformers_sentiment.py) fine-tunes a transformer sentiment model.
- [`ct_loop.py`](devops%20project/ct_loop.py) exports examples from admin decisions to `human_overrides_staging.csv` for review and training.
- [`drift_monitor.py`](devops%20project/drift_monitor.py) compares production text with the baseline dataset.
- [`promote_model.py`](devops%20project/promote_model.py) assigns an MLflow registry alias to a chosen model version.
- [`mlops.yml`](devops%20project/.github/workflows/mlops.yml) defines proposed test, retraining, and deploy jobs. The file lives under the application directory, so GitHub Actions does not discover it from this repository root. The staging and production steps are deployment placeholders. [GitHub Actions workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)

## Project files

| Path | Contents |
| --- | --- |
| [`devops project/main.py`](devops%20project/main.py) | FastAPI routes, authentication, and analysis flows. |
| [`devops project/risk_engine.py`](devops%20project/risk_engine.py) | Text preprocessing and risk scoring. |
| [`devops project/firebase_service.py`](devops%20project/firebase_service.py) | Firestore access for records, notifications, and overrides. |
| [`devops project/frontend/`](devops%20project/frontend/) | React and Vite frontend. |
| [`Presentation.pdf`](Presentation.pdf) | Project presentation. |
