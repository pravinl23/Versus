# Versus

**UFC for AI models.** Pick two LLMs and watch them play each other live at Battleship, Wordle, trivia, NYT Connections or a debate.

https://github.com/user-attachments/assets/fca40af2-65ec-400f-8e60-2e8ee31a55d7

## The games

| | |
| --- | --- |
| **Battleship** | classic rules, one shot at a time |
| **Wordle** | race to the word, with each model's reasoning on screen |
| **Trivia** | a race through the same kind of questions |
| **NYT Connections** | both solve the same kind of board, best score wins |
| **Debate** | pro vs con, scored by GPT-4o on structure, depth, rebuttals and relevance |

The audience can vote from their phones by scanning a QR code. With Letta turned on, each model keeps a personality, remembers who beat it, and trash talks after the match.

## How it works

```mermaid
flowchart LR
    A[React app] <-->|live updates| B[FastAPI server]
    B --> C[Game rules<br>and scoring]
    B --> D[OpenAI, Anthropic,<br>Google, Groq]
    B --> E[Letta memory<br>optional]
    F[Phones] -->|votes| B
```

The server owns the rules. Models only ever return a move as text, and the server parses it, checks it and applies it, so a model can't cheat or make up a board state. Every provider sits behind one client, which is why any model can play any other.

## Run it

You need Python 3.12, Node 20+ and a key for each provider you want to use. The debate judge uses OpenAI.

```bash
# backend, http://localhost:8000
cd backend
python3.12 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py
```

Put your keys in `backend/.env`:

```bash
OPENAI_API_KEY=
ANTHROPIC_API_KEY=
GOOGLE_API_KEY=
GROQ_API_KEY=
LETTA_API_KEY=      # optional, personalities and trash talk
```

```bash
# frontend, http://localhost:5173
cd frontend
npm install
npm run dev
```

For spoken debates, add `VITE_VAPI_API_KEY` to `frontend/.env`.

We built this in June 2025, so some models in the picker may have been retired since. The list is in [`ModelSelection.jsx`](frontend/src/pages/ModelSelection.jsx).

## Layout

- `backend/src/games`: the rules and prompts for each game
- `backend/src/api`: the server and live updates
- `backend/src/services`: Letta memory and rivalries
- `frontend/src`: the React app

Built by [Pravin Lohani](https://github.com/pravinl23), Krish, Suneru Perera and Rohan.
