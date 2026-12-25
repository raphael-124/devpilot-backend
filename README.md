# DevPilot Backend

FastAPI backend for DevPilot, an AI-powered GitHub companion for startups: automatic code reviews, PR summaries, and changelog generation on every merge.

## What it does

- Login with GitHub
- Connect any of your repos
- Get AI code reviews on every Pull Request automatically
- Auto-generated changelog entries on every merge
- View all reviews on a clean dashboard

## Tech Stack

- **Backend** - Python + FastAPI
- **Auth** - GitHub OAuth
- **Webhooks** - GitHub Webhooks
- **Hosting** - Render

The frontend (Next.js + Tailwind CSS) lives in a separate repository.

## API Endpoints

| Method | Path                   | Description                                       |
| ------ | ---------------------- | ------------------------------------------------- |
| GET    | `/`                    | Health check                                      |
| GET    | `/auth/github`         | Redirects the user to GitHub OAuth                |
| GET    | `/auth/github/callback`| Handles the OAuth callback and returns the user   |
| GET    | `/repos?token=...`     | Lists the authenticated user's GitHub repositories |

## Getting Started

### Prerequisites

- Python 3.9+
- A [GitHub OAuth App](https://github.com/settings/developers)

### Setup

1. Clone the repository:

   ```bash
   git clone git@github.com:raphael-124/devpilot-backend.git
   cd devpilot-backend
   ```

2. Create a virtual environment and install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

3. Configure the environment:

   ```bash
   cp .env.example .env
   ```

   Fill in `.env` (see [`.env.example`](.env.example)):

   | Variable               | Description                                    |
   | ---------------------- | ---------------------------------------------- |
   | `GITHUB_CLIENT_ID`     | Client ID of your GitHub OAuth App              |
   | `GITHUB_CLIENT_SECRET` | Client secret of your GitHub OAuth App          |
   | `FRONTEND_URL`         | URL of the frontend (e.g. `http://localhost:3000`) |

   In your GitHub OAuth App settings, set the **Authorization callback URL** to:
   `http://localhost:8000/auth/github/callback`

4. Run the server:

   ```bash
   uvicorn main:app --reload
   ```

   The API is now available at `http://localhost:8000` and interactive docs at `http://localhost:8000/docs`.

## Deployment

The app is deployed on [Render](https://render.com). The `Procfile` defines the start command:

```
web: uvicorn main:app --host 0.0.0.0 --port $PORT
```

Set the same environment variables in the Render dashboard.

## Security

Never commit your `.env` file. It is ignored by `.gitignore`; use `.env.example` as the template.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to get started. Feel free to open an issue for bugs, ideas, or questions.

## Support

If you find this project useful, consider giving it a ⭐ on GitHub — it helps others discover it.
