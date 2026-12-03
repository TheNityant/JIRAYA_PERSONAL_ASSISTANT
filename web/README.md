# Jiraya Web

The Next.js frontend provides account sign-in, service connections, and the
automation builder. The FastAPI backend handles the connected workflows.

## Local development

Backend (repository root):

```powershell
python -m uvicorn app.main:app --reload
```

Frontend:

```powershell
cd web
Copy-Item .env.local.example .env.local
npm install
npm run dev
```

On macOS or Linux, replace `Copy-Item` with `cp .env.local.example .env.local`.
The example points the frontend at a backend running on `127.0.0.1:8000`;
update `.env.local` if your backend runs elsewhere.

Open `http://127.0.0.1:3000`. Create an account/sign in, then connect services through the first-run connection screen.

The UI stores automation definitions through the FastAPI `/automations` API.
Gmail automations support sender/subject/body filters, a semantic condition,
user context, action configuration, approval policy, and a match preview.

The existing Verifier -> Reconciliator -> Obligation pipeline remains backend-owned; the visual nodes expose that lifecycle instead of delegating orchestration to n8n.
