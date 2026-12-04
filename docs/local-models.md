# A local model on a small card

Your agent's model and ComfyUI both want the graphics card. On a 32 GB card, Qwen3.8 27B at 3-bit (about 19 GB
with a 131K context) and most image workflows fit side by side. On a 16 GB card they don't, so they take turns:

1. The agent decides to make something and calls the kit (`run`, or `generate` through MCP).
2. The kit runs your unload command, and the model leaves the card.
3. ComfyUI renders with the whole card. The kit waits for every result.
4. The kit tells ComfyUI to unload its models.
5. The tool call returns. The agent's next request makes your model server load the model back, and the agent
   carries on: it looks at the pictures, picks one, asks for the next thing.

Each turn costs a model load and the prompt cache: the next request reads the whole conversation again. After
the first load the model file sits in the system's file cache, so loading again is much faster than the
first time.

## Set it up

You need a model server that loads a model by itself when a request comes in. llama-swap, LM Studio (with
just-in-time loading on) and Ollama all do.

### llama-swap (tested)

[llama-swap](https://github.com/mostlygeek/llama-swap) starts llama-server when a request names a model, and
`GET /unload` stops it.

```bash
python3 comfy_agent.py config unload_llm="curl -sf http://127.0.0.1:8080/unload"
```

If your llama-swap has an API key: `unload_llm="curl -sf -H 'Authorization: Bearer YOUR-KEY' http://127.0.0.1:8080/unload"`.

A Qwen3.8 27B entry for a 16 GB card. The 3-bit file is 13.4 GB and its vision part 0.9 GB, so the context
has to be smaller than on a 32 GB card. Leave the MTP draft (`--spec-type draft-mtp`) off: it adds about
570 MiB. With this entry, nvidia-smi showed the model using 14,976 MiB:

```yaml
models:
  qwen38-16g:
    cmd: >
      llama-server --host 127.0.0.1 --port ${PORT}
      -ngl 999 -fa on -np 1 --no-context-shift
      --cache-type-k q4_0 --cache-type-v q4_0 -b 2048 -ub 512
      --reasoning-format deepseek
      -m /path/to/Qwen3.8-27B-UD-Q3_K_XL.gguf --mmproj /path/to/mmproj-BF16.gguf
      -c 32768
```

### Qwen4-35B-A3B: less card, more system RAM (tested)

Qwen4-35B-A3B uses about 3B of its 35B weights for each token, so its experts can stay in system RAM
(llama.cpp's `--cpu-moe`). That way it took 4,960 MiB on the card (about 5 GB), llama-server held 24,293 MiB of
system RAM (about 24 GB), and it still wrote about 50 tokens a second. It needs a llama.cpp from December 3, 2026 or
later (Qwen 4 support, #33626).

We ran unsloth's `unsloth/Qwen4-35B-A3B-GGUF`: the UD-Q4_K_M file, the n-gram table from its `engram/` folder
(the IQ4_NL one, the same table as the quant's own second file) and `mmproj-BF16.gguf`, 36.1 GB to download.
The entry we ran, for a 16 GB card:

```yaml
models:
  qwen4-16g:
    cmd: >
      llama-server --host 127.0.0.1 --port ${PORT}
      -ngl 999 -fa on -np 1 --no-context-shift
      --cache-type-k q4_0 --cache-type-v q4_0 -b 2048 -ub 512
      --reasoning-format deepseek --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0
      -m /path/to/Qwen4-35B-A3B-UD-Q4_K_M-00001-of-00002.gguf
      --ple /path/to/Qwen4-35B-A3B-engram-IQ4_NL.gguf_file -ot per_layer_token_embd=CPU
      --cpu-moe --mmproj /path/to/mmproj-BF16.gguf
      -c 32768
```

On a 32 GB card, leave out `--cpu-moe`: everything goes on the card, 23,930 MiB for the model alone.

In pi, use `--thinking low`. pi's default level, medium, gets a 400 error from this model's chat template, which
takes low, high and xhigh.

### LM Studio (not tested here)

```bash
python3 comfy_agent.py config unload_llm="lms unload --all"
```

Turn on just-in-time model loading in LM Studio's server settings, so the next request loads the model again.

### Ollama (not tested here)

```bash
python3 comfy_agent.py config unload_llm="curl -sf http://127.0.0.1:11434/api/generate -d '{\"model\": \"qwen3.8:27b\", \"keep_alive\": 0}'"
```

Use the model name you run. Ollama loads it again on the next request.

### Turning it off

```bash
python3 comfy_agent.py config unload_llm=
```

## The agent: pi with the local model

[pi](https://github.com/earendil-works/pi) talks to any OpenAI-compatible server. `~/.pi/agent/models.json`:

```json
{"providers": {"local": {
  "baseUrl": "http://127.0.0.1:8080/v1", "api": "openai-completions", "apiKey": "none",
  "models": [{"id": "qwen38-16g", "reasoning": true, "input": ["text", "image"], "contextWindow": 32768,
              "maxTokens": 8192, "cost": {"input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0}}]}}}
```

Then either install the kit as a skill (see the README) or add its MCP server to `~/.pi/agent/mcp.json`
([chat-apps.md](chat-apps.md)). The MCP route used the fewest tokens in our tests ([tokens.md](tokens.md)).

## What we measured

pi with the entry above, the kit's MCP server and this request: "Make 2 pictures of a red fox asleep in the
snow at dawn with my ComfyUI. Then take the better one and make it night time with a full moon." The card was
a 32 GB RTX 5090 with ComfyUI started with `--reserve-vram 17.5`, so ComfyUI had about as much room as on a
16 GB card.

- It finished in 148 seconds with 9 model calls and 4 ComfyUI jobs.
- Sampled every half second, the model and a working ComfyUI were never on the card at the same time.
- The most the two used together was 15,976 MiB: the model peaked at 15,126 MiB and ComfyUI at 15,296 MiB.

This was a big card made to act like a small one, and your desktop uses some of a real 16 GB card too. If the
model fails to load after a picture, lower `-c` to 16384, which saved about 450 MiB in our tests.

The same request with Qwen4-35B-A3B (the entry above, pi 1.8.0 with `--thinking low`, December 4, one run each):

- Taking turns on the 16 GB setup: 78 seconds, 5 model calls, 2 ComfyUI jobs. The most on the card at once was
  15,226 MiB, ComfyUI rendering.
- On the whole 32 GB card: 50 seconds.
- Kept loaded beside ComfyUI instead of taking turns: with `--reserve-vram 17.5` alone the two reached
  20,304 MiB together, over 16 GB. With ComfyUI's `--vram-headroom 16.5` they stayed at 8,006 MiB, but the night
  edit took 38.8 seconds instead of 14 to 17. Taking turns is the better deal on 16 GB.

These runs made fewer pictures than the Qwen3.8 one (3 against 6: that one said its first two foxes had two
heads and redid them), so the times aren't a straight speed test.

## Things to know

- In this mode `run` always waits for its results, even with `--no-wait`: if the agent took another turn
  while ComfyUI was still rendering, the model would load back into a full card. For long videos, raise
  `--timeout` (seconds, default 600).
- The MCP `generate` tool waits up to 30 minutes in this mode instead of 4.
- Qwen3.8 27B sometimes sees problems that aren't there. In two of our runs it said a sleeping fox had two
  heads and made more pictures; every fox had one head. If it starts redoing work, ask it to show you the
  pictures and let you judge.
- There's nothing to unload with a cloud model (Claude, Codex, ChatGPT), so leave `unload_llm` empty for those.
