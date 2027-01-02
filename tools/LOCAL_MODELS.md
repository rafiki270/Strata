# Local Models launcher and benchmark

`local_model_launcher.py` is an optional Windows launcher for existing Strata, Tundra, `llama.cpp`, Ollama, and voice chat (`haru`, `personaplex`) installations. Opening the window loads no model and selects the API model currently being served, if it is in the registry. Starting a model unloads Ollama models and stops the server recorded by this launcher after checking its creation time and command. An occupied API port is preserved.

A Strata model kept online by a persistent supervisor is not recorded by this launcher. Give its entry a `supervisor_stop` argument list: the supervisor's own stop command, which must also pause its recovery. It runs from `supervisor_cwd` (falling back to `source_root`). Stop runs it only while the API reports that entry's `model_id`, then waits up to `stop_timeout` seconds (default 90) for the model to unload, and reports an error if it is still running. Entries without `supervisor_stop` keep the earlier behaviour: Stop affects only the launcher's own server.

Set `LOCAL_MODELS_REGISTRY` to a private JSON file (or place `local-models.json` beside the script). It contains `asset_root` for existing icons, `state_dir` for generated configurations/logs, an optional `strata_port` integer to unify the shared OpenAI API port across all `strata` and `llama` entries, and a `models` array. Each entry has `key`, `label`, `kind` (`strata`, `llama`, `ollama`, `haru`, or `personaplex`), `model_id`, `contexts` (integers), and `default_context`.

- **Strata / Tundra / Maya entries (`kind: "strata"`)**: set `config` (an existing setup-generated JSON), `python`, `source_root`, and optional `engine` (`"strata"`, `"tundra"`, or `"maya"`; `"tundra"` runs `serve.server --engine strata` against a Tundra terminal/executable; omitting `engine` selects Strata). Set `supervisor_cwd` when the stop command belongs to an older installation than the entry's server. Optional fields are `base` (default `http://127.0.0.1:8080`), `url`, and `ready_timeout`.
- **`llama.cpp` entries (`kind: "llama"`)**: set `executable` (absolute path to `llama-server.exe`), `model` (absolute path to the first GGUF shard), and optional `cwd`, `args`, `env`, `base`, `url`, and `ready_timeout`. The launcher manages `-m`, `--alias`, `--host`, `--port`, and `-c` from the entry and selected context, stripping duplicates from `args`.
- **Ollama entries (`kind: "ollama"`)**: may set `executable` to start its existing service when offline.
- **API proxy**: an optional `proxy` object (`host`, `port`, `python`, `script`, `source_root`) preserves an already configured API proxy. Omit it for local-only use. Keep all paths local. Do not put credentials in the registry.

To use the same address after switching Strata or `llama.cpp` text models, set `"strata_port": 18080` at the top of the registry. This setting covers new entries and overrides saved API addresses. Set the same port in any Strata Terminal profile you also use. Ollama and voice services keep their own addresses.

Point your client at `http://127.0.0.1:18080/v1`. Run `curl.exe -fsS http://127.0.0.1:18080/health` to read the current model ID in `model` (for `llama.cpp`, `/v1/models` returns `data[0].id`). A ready Strata/Tundra server reports `loaded: true`; older Maya profiles report `status: "ok"` and `unloaded: false`. If you have configured LAN access, use the serving computer's hostname in place of `127.0.0.1`. After unloading a model for another task, the next model you load uses the same address.

The context selector lists configured sizes. A listed size does not establish that it fits the GPU or retrieves reliably; validate each profile before adding it. The launcher reports the loaded model and context returned by the API. A missing configuration or runtime remains unavailable while its download/preparation finishes.

## Tuned Qwen4-35B-A3B and Agnes 3.1 Flash profiles

The settings below were measured on an RTX 3090 24 GB (Windows 11, Ryzen 9 9950X3D, 128 GB RAM) and an RTX 3060 Ti 8 GB (Linux, 30 GB RAM):

### Qwen4-35B-A3B on RTX 3090 24 GB (400K context)

- **Tundra `v0.3.1` + `Qwen4-35B-A3B-FROST3.5` (`4.04 bpw`) + `DFlash-2`** (`kind: "strata"`, `engine: "tundra"`, `contexts: [32768, 262144, 409600]`):
  - Flags: `--expert-cache auto --prefill auto --max-context 409600 --kv int8 --kv-resident 32768 --vram-reserve-mib 1536 --ple-io anon --conversation-cache-slots 8 --conversation-cache-mib 32768`, with `drafting: "dflash2"` and `draft_tap: "block-input"`.
  - Why: `--kv-resident 32768` streams KV past 32K from pinned RAM while keeping all 10,240 experts resident in VRAM (`~2.16 GiB` free at load). Measured `288 tok/s` short decode, `161 / 141 tok/s` (`p=1 / p=4`) on 50K tool-calling reviews, `391,822`-token needle pass (`92.7 tok/s`), and `8/8` on 60K–390K retrieval checks.
- **Strata `0.1.98` + `Qwen4-35B-A3B-UD-Q4_K_M` + MTP** (`kind: "strata"`, `contexts: [32768, 262144, 409600]`):
  - Flags: `--expert-cache auto --prefill auto --max-context 409600 --kv int8 --spec 4 --vram-reserve-mib 1536 --ple-io anon --conversation-cache-slots 8 --conversation-cache-mib 32768`.
  - Why: bumping `--vram-reserve-mib` from `1280` to `1536` prevents WDDM pressure during multi-hour Windows desktop runs; `--kv int8` with auto RAM streaming passed a 2h37m 119-case 400K soak (`0` errors, `46/48` on 60K–390K retrieval, `12/12` at 390K, `391,822`-token needle pass at `136.8 tok/s`).
- **Low-VRAM Linux host (RTX 3060 Ti 8 GB, 30 GB RAM, 256K context)**:
  - Strata `0.1.100`/`0.1.101` + `Qwen4-35B-A3B-Compact` + `DFlash-2` with `--max-context 262144 --kv int8 --kv-grow --prefill auto --ple-io direct --vram-reserve-mib 768 --conversation-cache-slots 4 --conversation-cache-mib 4096`. Passed a 72-minute 64-case soak (`0` errors, `24/24` at 60K–150K, `249,913`-token needle pass at `49.0 tok/s`, `8.2 GiB` host RAM free).

### Agnes 3.1 Flash (`Agnes-3.1-Flash-NumaroQ-IQ3_S`, `llama.cpp`)

Strata/Tundra's `qwen4exp` engine currently assumes 40 layers and rejects 48-layer `Agnes-3.1-Flash`, so the launcher runs it via `kind: "llama"` on upstream `llama.cpp` (`b13880`, CUDA 13.5):

```json
{
  "key": "agnes-3.1-flash",
  "kind": "llama",
  "label": "Agnes 3.1 Flash IQ3_S (llama.cpp, MTP)",
  "model_id": "Agnes-3.1-Flash-NumaroQ-IQ3_S",
  "executable": "C:\\path\\to\\llama-cpp-b13880\\llama-server.exe",
  "model": "C:\\path\\to\\Agnes-3.1-Flash-NumaroQ-IQ3_S-00001-of-00002.gguf",
  "args": [
    "-np", "1", "-fa", "on", "--jinja",
    "--moe-cache-fit", "-ub", "2048", "-b", "2048",
    "--fit", "on", "--fit-target", "4608",
    "-ctk", "q4_0", "-ctv", "q4_0",
    "--spec-type", "draft-mtp", "--spec-draft-n-max", "2", "--spec-draft-n-ubatch", "256",
    "--metrics"
  ],
  "contexts": [32768, 131072, 262144],
  "default_context": 262144
}
```

Do not pass `-ngl` or `-ot` alongside `--fit on` (doing so disables `llama.cpp`'s auto-fit). Setting `-ub 2048 -b 2048` avoids `--moe-cache-fit`'s default `8192` micro-batch (`4.3 GiB` compute buffer), and `--fit-target 4608` leaves headroom for MTP's `~1.1 GiB` draft context plus the Windows desktop. On an RTX 3090 24 GB, keep Agnes at `262144` or below and avoid running heavy GPU apps concurrently during 150K+ prompts.

## Haru-4B voice chat

On Windows with an NVIDIA GPU, install [Haru](https://github.com/higurashi-ai/Haru) in its own Python environment. The Maxis installation uses Python 3.13, PyTorch 2.9.1 with CUDA 12.8, `haru-speech==0.1.1`, and `transformers==5.16.0`.

```powershell
python -m venv .venv-haru
$haruPython = Resolve-Path .venv-haru\Scripts\python.exe
& $haruPython -m pip install torch==2.9.1 --index-url https://download.pytorch.org/whl/cu128
& $haruPython -m pip install haru-speech==0.1.1 transformers==5.16.0
& .\.venv-haru\Scripts\hf.exe download higurashi-ai/Haru-4B config.json tokenizer.json model.safetensors --revision 8d6e83bcd3701a76fc27a764965665da1df7da78 --local-dir Haru-4B
```

Add a `haru` entry to the registry with `key`, `label`, `kind`, `python` (absolute path to the Haru environment's `python.exe`), and `checkpoint` (absolute path to the downloaded directory). The optional `port` defaults to 8998. Haru listens on `127.0.0.1`. It never uses the launcher API proxy. Start switches away from any launcher-owned model. It also requests a supervised Strata model to stop when its registry entry declares `supervisor_stop`.

Select **Haru-4B** and click **Start**. When Haru is ready, the launcher opens voice chat in the default browser. Choose a character and a reference clip, then click **Start conversation**. To provide a default English reference, place a clean speech clip you have permission to use at `Lib/site-packages/haru/assets/voices/en.flac` inside the Haru environment. The reference determines how Haru sounds. Install `ffmpeg` on `PATH` if you plan to record reference clips in the browser. **Open Voice Chat** reopens a running session's setup page. **Stop** ends chat and releases GPU memory.

Headless commands use the same lifecycle implementation:

```powershell
python tools/local_model_launcher.py --status
python tools/local_model_launcher.py --start deepseek --context 32768
python tools/local_model_launcher.py --stop
python -m unittest discover -s tools -p test_local_model_launcher.py
```

`local-model-benchmark.py` sends fresh text through the real API, counts it with the model tokenizer, requests 512 output tokens with thinking disabled, and saves every response and timing. Use actual `usage.prompt_tokens` and engine `timings`: token-count estimates and chat-template modes can differ. `prompt_ms` and `prompt_per_second` measure newly processed input; `predicted_ms` and `predicted_per_second` measure generation. Time to first token and full request time are measured separately by the client. Cache reuse above 16 tokens marks a run invalid. Verify output separately: throughput does not measure answer quality.

```powershell
python tools/local-model-benchmark.py --url http://127.0.0.1:8080 --label deepseek-2bit --prompt 32768 --output 512 --runs 3 --out build-local/results
```

For context-capacity tests, reserve at least 512 output positions: 261632 input for a 262144 window, 523776 for 524288, and 1048064 for 1048576. Record failed starts, allocation errors, timeouts and actual input counts. An empty context allocation is not a successful full-context benchmark.

For Avalon use `--kind avalon` and its `/apply-template` and `/tokenize` APIs. Record the exact runtime revision, model quantization, draft model, KV precision, context and storage hardware for comparisons.

Add `--seed-base NAME` to use repeatable archives across engines. Every new result stores its seed and exact request payload. Add `--retrieval` to insert random audit codes at the beginning, middle and end and check that the answer repeats all three.
