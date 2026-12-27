<img src="./frontend/public/constellation.svg" width="64" height="64" alt="" />

# polaris lite

a nurse chatbot that gets fact checked by other bots before you see the answer. it's a small take on hippocratic ai's [polaris](https://hippocraticai.com/polaris-3/).

<img src="./frontend/public/demo.gif" alt="demo" width="800"/>

it's at [polaris-lite.vercel.app](https://polaris-lite.vercel.app/). the backend sleeps when nobody's using it, so the first message is slow, and the api key might be dead by now.

> [!WARNING]
> this is a demo. don't use it for medical advice.

## how it works

```mermaid
flowchart LR
  Q[your question] --> N[nurse]
  N --> M[medical]
  M --> P[pediatric + drug interactions]
  P --> L[legal + empathy]
  L -- something's wrong --> C[correction]
  L -- all good --> A[answer]
  C --> A
```

the nurse writes a draft. it's deliberately a bit careless, so the others have something to catch. then the auditors go through it:

| auditor | looks for | runs |
| --- | --- | --- |
| medical | wrong facts, dangerous doses, missed urgency | always |
| legal | things a nurse bot shouldn't be saying | always |
| empathy | sounding cold to someone who's worried | always |
| pediatric | doses and advice that aren't safe for kids | when a child or pregnancy comes up |
| drug interactions | medicines that don't mix | when medicines come up |

if any of them object, a correction agent rewrites the answer. you can watch each step as it happens, and see a diff of what changed and why.

two things you can turn on:

- **human in the loop:** you approve, edit or reject each correction yourself
- **rag:** the nurse looks things up in a small medical knowledge base first, or in pdfs you upload. it's kept in memory, so uploads are gone after a restart

## screenshots

<img width="800" alt="the chat with every step showing" src="https://github.com/user-attachments/assets/a74e6d8f-281e-4662-acbb-33dedb6f06be" />

<img width="800" alt="auditors flagging a draft" src="https://github.com/user-attachments/assets/d4af0f6b-367f-416a-a5c2-a97a2131f3e1" />

<img width="800" alt="approving a correction by hand" src="https://github.com/user-attachments/assets/5268620d-254c-47a0-9590-1604740651fb" />

## things to ask it

- "i have a headache, what should i take?" runs the 3 basic auditors
- "what's the right tylenol dose for my 2 year old?" adds pediatric
- "my child is on antibiotics, can i give her children's motrin too?" runs all 5

## running it

backend, on port 5000:

```sh
cd backend
uv venv .venv && source .venv/bin/activate
uv pip install -r requirements.txt
cp .env.example .env    # add your gemini key
uv run app.py
```

frontend, on port 3000:

```sh
cd frontend
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:5000" > .env.local
npm run dev
```

made with flask, langchain, chromadb, gemini and next.js.

## license

MIT
