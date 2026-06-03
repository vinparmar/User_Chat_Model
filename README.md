# User Chat Model

Run the development server locally:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python manage.py migrate
.venv\Scripts\python manage.py runserver
```

API usage (POST to `/`):

```bash
curl -X POST http://127.0.0.1:8000/ -H "Content-Type: application/json" -d '{"message":"Hello world"}'
```

You can GET `/` to see usage instructions.
