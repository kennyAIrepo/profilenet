# ProfileNet - Local Agent Backend

Run a minimal Express server that proxies chat requests to OpenAI.

Setup

1. Ensure your `.env` contains `OPENAI_API_KEY` (you already added it).
2. Install dependencies:

```bash
npm install openai express dotenv cors
```

3. Start the server:

```bash
npm start
```

A POST endpoint is available at `/api/chat` that accepts JSON:

```json
{ "messages": [{ "role": "user", "content": "Hello" }], "model": "gpt-4o-mini" }
```

Example curl test:

```bash
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Say hi"}]}'
```

If you want, I can add a small frontend that calls this endpoint next.
