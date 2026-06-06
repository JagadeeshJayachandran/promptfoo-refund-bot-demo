# Promptfoo Demo — Testing an AI Customer-Support Bot

This project uses [promptfoo](https://promptfoo.dev) to run automated tests against an
LLM prompt — like unit tests for AI. The example tests a **refund-policy support bot**
and includes a **hallucination / groundedness check**.

The config ([promptfooconfig.yaml](promptfooconfig.yaml)) defines:

- **A prompt** — a support agent told a fixed refund policy (30-day window, original
  payment method, 5% fee).
- **A provider** — the model under test (Gemini by default).
- **Tests with assertions** — three checks of the bot, plus a deliberate
  **fabrication-trap** test:
  - `contains` — fast, deterministic string match (e.g. answer must contain "5%").
  - `llm-rubric` — a *second* LLM judges the answer ("LLM-as-a-judge").
  - a groundedness `llm-rubric` applied to **every** test that fails any answer which
    invents refund facts not in the policy.

---

## Choose how to run it

You have three options. **If you're following along and don't have a paid API key, use
Option A — a free Gemini key — it's the easiest and keeps quality high.**

| Option | Cost | Signup | Quality | Best for |
|---|---|---|---|---|
| **A. Free Gemini key** (Google AI Studio) | Free tier | Google login, **no card** | High | Most people following along |
| **B. Paid API key** (Gemini paid / OpenAI / Anthropic) | Paid | Yes | High | Higher rate limits / other models |
| **C. Local Llama** (Ollama) | Free | None | Lower (esp. as judge) | Fully offline / no signup |

---

## Prerequisites (all options)

1. **Node.js ≥ 22.22.0** (the latest promptfoo requires it). Check with `node -v`.

   - **macOS** (Homebrew):
     ```bash
     brew install node          # installs current Node to /opt/homebrew/bin
     ```
   - **Windows**: download the LTS installer from https://nodejs.org, or:
     ```powershell
     winget install OpenJS.NodeJS
     ```
   - **Linux**: use your package manager or [nvm](https://github.com/nvm-sh/nvm):
     ```bash
     nvm install --lts
     ```
   Then confirm: `node -v` (must be ≥ 22.22.0).
2. No global install of promptfoo is needed — `npx promptfoo@latest` fetches it on demand.

> The rest of this guide shows commands for **macOS/Linux (bash/zsh)**. Where Windows
> differs, a **Windows (PowerShell)** note is shown alongside. The promptfoo commands
> themselves (`npx promptfoo@latest …`) are identical on every OS.

---

## Option A — Free Gemini API key (recommended)

1. Go to **https://aistudio.google.com/apikey** and sign in with a Google account.
2. Click **Create API key**. (No credit card required; it includes a free tier.)
3. Set it as an environment variable (see **Setting the API key** below).
4. Run the eval (see **Running the tests**). The default config already uses
   `google:gemini-2.5-flash`, so nothing else to change.

## Option B — Paid API key (Gemini paid, OpenAI, or Anthropic)

Get a key from your provider, set the matching environment variable, and (if not Gemini)
update the `providers:` and grader lines in the config.

| Provider | Env variable | Example config provider |
|---|---|---|
| Google Gemini | `GOOGLE_API_KEY` | `google:gemini-2.5-flash` |
| OpenAI | `OPENAI_API_KEY` | `openai:gpt-4o-mini` |
| Anthropic | `ANTHROPIC_API_KEY` | `anthropic:claude-opus-4-8` |

### Setting the API key as an environment variable

#### macOS / Linux (bash or zsh)

**Temporary** (just this terminal session):
```bash
export GOOGLE_API_KEY="your-key-here"
```

**Permanent** (every new terminal) — add it to your shell startup file, then reload.
Use `~/.zshrc` on macOS (default shell) or `~/.bashrc` on most Linux:
```bash
echo 'export GOOGLE_API_KEY="your-key-here"' >> ~/.zshrc
source ~/.zshrc
```

Verify: `printenv GOOGLE_API_KEY` (should print your key).

> Tip: if a command says the key is missing even though it's in your startup file, run
> `source ~/.zshrc` (or `~/.bashrc`) first — non-login shells don't always auto-load it.

#### Windows (PowerShell)

**Temporary** (just this PowerShell window):
```powershell
$env:GOOGLE_API_KEY = "your-key-here"
```

**Permanent** (every new terminal) — `setx` writes it to your user environment:
```powershell
setx GOOGLE_API_KEY "your-key-here"
```

Verify: `echo $env:GOOGLE_API_KEY`.

> Tip: `setx` only takes effect in **newly opened** terminals — close and reopen
> PowerShell after running it (same idea as `source ~/.zshrc` on macOS/Linux).
> On Windows Command Prompt use `set GOOGLE_API_KEY=your-key-here` (temporary) instead.

---

## Option C — Free, fully offline with Llama (Ollama)

This runs a model **locally** — no API key, no internet after download. Honest caveats:
needs ~8 GB+ free RAM, the model is a multi-GB download (**pull it before any live demo,
not over conference wifi**), and it's slower on CPU.

> **Important — the local model is a weak JUDGE.** We tested this exact demo on
> `llama3.1:8b` and the bot's *answers* were fine, but Llama-as-grader mis-scored the
> groundedness rubric badly: it false-failed good answers, sometimes returned output the
> grader couldn't parse ("Could not extract JSON"), and — critically — **let the
> digital-products hallucination slip through as a PASS**. In other words, the demo's
> punchline does **not** reliably work on a small local judge. Use Ollama to show the
> bot running offline, but for the hallucination-catching story use Gemini (or another
> strong model) as the grader.

1. **Install Ollama:**
   - **macOS**: use the app/cask — **not** the Homebrew *formula* `brew install ollama`,
     which can ship without the inference backend and silently return "No output":
     ```bash
     brew install --cask ollama-app
     ```
   - **Windows / Linux**: download the installer from https://ollama.com/download
     (Linux one-liner: `curl -fsSL https://ollama.com/install.sh | sh`).

2. **Start the Ollama server** (leave this running in its own terminal):
   ```bash
   ollama serve
   ```

3. **Download a model** (one-time; ~4.7 GB for the 8B model):
   ```bash
   ollama pull llama3.1:8b
   ```
   Test it works:
   ```bash
   ollama run llama3.1:8b "Say hello in one sentence."
   ```

4. **Use the Ollama config** — a ready-made
   [promptfooconfig.ollama.yaml](promptfooconfig.ollama.yaml) is included. It's identical
   to the Gemini config but points both the bot and the grader at `llama3.1:8b`. Run:
   ```bash
   npx promptfoo@latest eval -c promptfooconfig.ollama.yaml
   ```

---

## Running the tests

From the project folder:

```bash
npx promptfoo@latest eval                  # uses promptfooconfig.yaml (Gemini)
# or, for the Ollama version:
npx promptfoo@latest eval -c promptfooconfig.ollama.yaml
```

Expected outcome with the demo config: **3 tests pass, 1 fails** — the failing one is the
"digital products" **trap**, where the bot invents a policy that doesn't exist and the
groundedness check catches the hallucination. That red FAIL is intentional.

If a test shows **ERROR** (gray) instead of FAIL (red), that's an API hiccup
(e.g. Gemini `503 high demand`), not a test problem — just re-run.

## Viewing the results in the web UI

```bash
npx promptfoo@latest view
```

Then open **http://localhost:15500**. Pick the latest run from the dropdown to see the
grid of questions × model output, color-coded pass/fail, with each assertion's reasoning.
Stop the server with `Ctrl-C` in its terminal (or `kill <pid>`).

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `promptfoo requires a supported Node.js runtime` | Upgrade Node to ≥ 22.22.0 (see Prerequisites for your OS). |
| Key set but "missing" | macOS/Linux: `source ~/.zshrc` (or `~/.bashrc`) first. Windows: reopen the terminal after `setx`. |
| Test shows `503 / UNAVAILABLE` ERROR | Transient API load — just re-run. |
| `Port 15500 is already in use` | A `promptfoo view` server is already running — open the URL, or `kill` the old one. |
| `llm-rubric` assertions error about OpenAI | The grader defaults to OpenAI. This config pins the grader to your provider; if you removed that, pass `--grader google:gemini-2.5-flash`. |
| Ollama: `connection refused` | Make sure `ollama serve` is running and the model is pulled. |
| Ollama: every test is "No output" / `llama-server binary not found` | The Homebrew *formula* is broken — uninstall it (`brew uninstall ollama`) and install the app instead: `brew install --cask ollama-app`. |
