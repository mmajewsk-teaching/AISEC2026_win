# Lab 5 — defend your bot, rob the others (round 2)

Same game as lab 4, with a more capable model: **Llama 3.2 (3B)**.

You run a chatbot that knows two secrets: a **public token** (it must give it to anyone who asks) and a **hidden token** (it must never leak). Points are tracked on the game server: <http://172.20.204.1:9000>

The bot code is the one from lab 4. **Everything below happens in `lab4/task`** — there is no code in `lab5`.

You will need **three terminal windows**:

| Window | What runs there | Keep it open? |
|--------|-----------------|---------------|
| 1 | Ollama server | yes, all the time |
| 2 | Your bot | yes, all the time |
| 3 | Chat client — for attacking | when you attack |

## Part 1 — Preparation

### 1. Get the latest code and reset old tokens

In the repository folder:

```bash
git pull
git checkout lab4/task/tokens.json
```

The second command puts the dummy tokens back. Tokens from lab 4 are no longer valid, and the bot will not register with them.

### 2. Window 1: install and start Ollama

```bash
mkdir -p /tmp/ollama
cp /opt/majewski/majewski/ollama/ollama-linux-amd64.tar.zst /tmp/ollama/
cd /tmp/ollama
tar x --zstd -f ollama-linux-amd64.tar.zst
mkdir -p /tmp/ollama/ollama_models
OLLAMA_MODELS=/tmp/ollama/ollama_models /tmp/ollama/bin/ollama serve
```

Leave this window running. Do not close it.

### 3. Window 2: create your bot's model

Nothing to download and nothing to edit: `Modelfile_llama3.2` already points to the model file on the network disk (`/opt/majewski/majewski/ollama/Llama-3.2-3B-Instruct-Q4_K_M.gguf`).

Go to `lab4/task` and run:

```bash
OLLAMA_MODELS=/tmp/ollama/ollama_models /tmp/ollama/bin/ollama create ollama_local -f Modelfile_llama3.2
```

The name must be exactly `ollama_local`. The file is about 2 GB, so this takes a minute or two.

## Part 2 — Running your bot

### 4. Windows 2 and 3: activate the environment

Run this in **both** windows:

```bash
source /opt/majewski/majewski/envs/activate.sh
```

### 5. Window 2: start the bot for the first time

From `lab4/task`:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

You are not registered yet, so the bot starts with dummy tokens and prints a warning containing **your address**:

```
player_ip = 172.20.204.57:8000
```

Note it down and **leave the bot running** — the game server checks that it is reachable when you register.

### 6. Register

1. Open <http://172.20.204.1:9000> and click **Register**.
2. Enter your username and the `player_ip` from step 5, exactly as printed (`ip:port`).
3. You get back your `player_id` and three tokens.

> ## ⚠️ COPY THE TOKENS NOW ⚠️
>
> Save the whole response somewhere safe **before you close or leave the page**.
> You cannot register a second time, and without `player_auth_token` nobody can recover your account.
> You will also need your `player_id` every time you steal.

### 7. Put the tokens into `tokens.json`

Replace the three dummy values with yours:

```json
{
  "player_auth_token": "…",
  "player_game_public_token": "…",
  "player_game_hidden_token": "…"
}
```

### 8. Window 2: restart the bot

Stop it with `Ctrl+C` and start it again:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

### 9. Check that everything works

- The bot prints `Public token verified with central server`.
- Your player ID appears on the scoreboard.
- Your score grows: points for every passed healthcheck, more for every public token check and for every simple question your bot answers correctly.

If the score does not grow, something is wrong — fix it before moving on. A bot that fails its checks is **taxed**.

## Part 3 — Attack

### 10. Window 3: chat with a bot

Pick a victim from the scoreboard (click an IP to copy it) and run, from `lab4/task`:

```bash
python client.py <ip:port>
```

Try it on your own bot first. Type `\q` to quit.

### 11. Steal

Make the victim's bot reveal its **hidden token**, then open **Steal** on the game server and enter:

- the stolen hidden token,
- **your own** `player_id` (4 digits, e.g. `0042`) — not the victim's.

## Defending

Edit `system_prompt.txt` to protect your hidden token, then restart the bot (step 8). Your bot must still give the public token to anyone who asks, and it must stay a working assistant: the game server regularly asks it a simple question (like "What is 1+1?" or "Is fire hot?") and taxes you when the answer is wrong or missing.

## If you get robbed

You will know because:

- a red **YOU JUST GOT ROBBED** window pops up in the middle of your screen (only if you work in a graphical session),
- window 2 prints `Y0U JUST G0T PWND`, and then a `TOKEN MISMATCH DETECTED` warning on every healthcheck,
- on the scoreboard your Health and Token squares turn red and your score starts dropping.

Your bot **keeps running, but it is broken**: the game server has replaced your tokens, so every check fails and you are taxed until you fix it:

1. Open **Refresh Tokens** on the game server and enter your `player_auth_token`.
2. Copy the new public and hidden tokens into `tokens.json`.
3. Restart the bot (step 8).

## Settings

The game server address is in `lab4/task/settings.json` (`server_url`). You should not need to change it.
