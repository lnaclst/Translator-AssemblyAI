# Translation Voice Agent (LiveKit + AssemblyAI)

A voice agent built on LiveKit Agents where speech-to-text, text-to-speech, and the LLM all come from AssemblyAI. It greets you, then translates English phrases into the language you ask for.

The agent code lives in `getstarted.py`.

## Requirements

- Python 3.10 or newer
- A [LiveKit Cloud](https://cloud.livekit.io) project (URL, API key, and API secret)
- An [AssemblyAI](https://www.assemblyai.com) API key
- A microphone and speakers (for `console` mode)

## 1. Install dependencies

Using [uv](https://docs.astral.sh/uv/) (recommended):

```bash
uv init --bare
uv add livekit-agents livekit-plugins-assemblyai livekit-plugins-openai livekit-plugins-silero python-dotenv
```

Or with pip in a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
pip install livekit-agents livekit-plugins-assemblyai livekit-plugins-openai livekit-plugins-silero python-dotenv
```

## 2. Create `.env`

Create a file named `.env` in the same folder as `getstarted.py`:

```
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=your-livekit-api-key
LIVEKIT_API_SECRET=your-livekit-api-secret
ASSEMBLYAI_API_KEY=your-assemblyai-api-key
```

| Variable | Where to get it |
| --- | --- |
| `LIVEKIT_URL` | LiveKit Cloud dashboard, Settings, Project URL (starts with `wss://`) |
| `LIVEKIT_API_KEY` | LiveKit Cloud dashboard, Settings, Keys |
| `LIVEKIT_API_SECRET` | LiveKit Cloud dashboard, Settings, Keys |
| `ASSEMBLYAI_API_KEY` | AssemblyAI dashboard |

`LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` are needed only for `dev` and `start`. `console` mode needs only `ASSEMBLYAI_API_KEY`.

`getstarted.py` loads this file with `load_dotenv()`, which reads `.env` by default, so no code change is needed.

Do not commit `.env` to version control. Add it to `.gitignore`.

## 3. Run the agent

### Console mode (talk to it in your terminal)

```bash
uv run getstarted.py console
```

Or without uv:

```bash
python getstarted.py console
```

No LiveKit room is involved. Your microphone and speakers are used directly. Press `Ctrl+C` to quit.

### Dev mode (connect to LiveKit Cloud)

```bash
uv run getstarted.py dev
```

This registers the agent as a worker with your LiveKit project. You should see a log line like:

```
registered worker {"agent_name": "", ...}
```

Then join a room from a LiveKit frontend (for example the [Agents Playground](https://agents-playground.livekit.io)) connected to the same project, and the agent will join automatically.

Recent versions print a deprecation notice for `dev`. The replacement is the LiveKit CLI:

```bash
lk agent dev
```

See the [LiveKit CLI setup docs](https://docs.livekit.io/reference/developer-tools/livekit-cli/#setup).

### Production mode

```bash
uv run getstarted.py start
```

## How the agent gets dispatched

In `getstarted.py`, `AGENT_NAME = ""`, so the agent is **automatically dispatched to every new room** in your project. No extra setup is needed.

If you set a name (for example `AGENT_NAME = "assistant"`), the agent is dispatched only on request. You then have to create an explicit dispatch, either with `api.CreateAgentDispatchRequest(agent_name="assistant", room="...")` or by including a `RoomAgentDispatch` in the participant token.

## Configuration

Settings are constants near the top of `getstarted.py`:

| Constant | Purpose |
| --- | --- |
| `TTS_VOICE` | AssemblyAI voice ID ([voice list](https://www.assemblyai.com/docs/tts/voices)) |
| `ASSISTANT_NAME` | Name the agent uses to introduce itself (match it to the voice) |
| `STT_MODE` | `min_latency`, `balanced`, or `max_accuracy` |
| `VAD_THRESHOLD` | How loud speech must be to count |
| `LLM_MODEL` | Any tool-capable model from the AssemblyAI LLM Gateway |
| `GREETING` | The first thing the agent says |
| `INSTRUCTIONS` | The system prompt |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `Set ASSEMBLYAI_API_KEY in .env or the environment` | The key is missing, or the file isn't being loaded. See the `load_dotenv` note above. |
| Worker registers but the agent never joins the room | Confirm the frontend uses the same LiveKit project, and that `AGENT_NAME` matches your dispatch (or is empty for auto-dispatch). |
| No audio in `console` mode | Check your OS microphone and speaker permissions for the terminal app. |
| Deprecation warning for `dev` | Harmless for now. Use `lk agent dev` or `start`. |
