# Product Validator

Type a product idea. Get a **GO / MAYBE / NO-GO** verdict based on real Hacker News comments.

The app searches Hacker News for comments about your idea, then asks Llama 3.3 70B (on Groq) to report:

- market potential
- pain points the idea solves
- existing competition and how to stand out
- your possible unfair advantage

The result is an AI opinion built from 10 comments. Use it as a starting point, not as market research.

## Tech

React 19, TypeScript, Vite, Tailwind CSS, shadcn/ui, FastAPI, Groq, [HN Search API](https://hn.algolia.com/api).

## Run it locally

You need Python 3, Node.js and a [Groq API key](https://console.groq.com/keys).

```bash
git clone https://github.com/saigonga/Product-Validator.git
cd Product-Validator
```

Backend:

```bash
cd product_validator_backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
echo "GROQ_API_KEY=your_key_here" > .env
uvicorn main:app --reload
```

Frontend, in a second terminal:

```bash
cd product_validator_frontend
npm install
npm run dev
```

Open http://localhost:5173.

## API

`GET http://localhost:8000/validate?text=your+idea`

```json
{ "validation_result": "VERDICT: ..." }
```

## Ideas for contributions

- Show the result with headings and line breaks
- Add Product Hunt and Reddit as sources
- Show the Hacker News comments used for the verdict
- Handle errors from the API in the UI

If this is useful to you, a star helps.
