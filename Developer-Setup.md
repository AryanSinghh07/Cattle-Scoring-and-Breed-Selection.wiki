# Developer setup

| Folder | What |
|---|---|
| `web/` | v3 website: Next.js 16, React 19, TypeScript, Tailwind 4 |
| `api/` | FastAPI service (analysis, records, review, feed calculator) |
| `ml/` | Detection, points, measurements, BCS, breed model training |
| `supabase/` | Migrations, security self-check, Edge Function `send-push` |
| `docs/` | Sources and setup guides |

## Website (Node 22)
```bash
cd web
npm install
cp .env.example .env.local     # fill in the values below
npm run dev                    # http://localhost:3000
```
`.env.local` needs `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`. These values are public. **Never** put a secret or service-role key in the website.

## API (Python 3.12, reuses the ML environment)
```bash
cd ml
python -m venv .venv
.venv\Scripts\activate                # macOS/Linux: source .venv/bin/activate
pip install -r ../api/requirements.txt
cd ../api
cp .env.example .env
# put breed_classifier.onnx and labels.json into api/models/
export PYTHONPATH=../ml               # Windows: set PYTHONPATH=../ml
uvicorn app.main:app --reload --port 8000   # http://127.0.0.1:8000/docs
```
The first start downloads the Mask R-CNN weights (~180 MB). On Windows, call `127.0.0.1` rather than `localhost`.

## Database
Create a Supabase project and run the migrations in `supabase/migrations` in order. [supabase/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/supabase/README.md) explains the keys and how to make yourself an admin.

More: [web/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/web/README.md) · [api/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/api/README.md) · [ml/README.md](https://github.com/AryanSinghh07/Cattle-Scoring-and-Breed-Selection/blob/main/ml/README.md)
