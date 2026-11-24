# 2026-11-24: Generator model load, LFM2.5-350M

|               |                                                                                  |
| ------------- | -------------------------------------------------------------------------------- |
| Model         | `onnx-community/LFM2.5-350M-ONNX` (`model_q4f16.onnx` + `model_q4f16.onnx_data`) |
| Revision      | `2c07371c2e84776cad597f3d813b7d306d292aea` (commit dated 2026-03-31)             |
| Library       | `@huggingface/transformers` 4.3.2                                                |
| Options       | `device: "webgpu"`, `dtype: "q4f16"`                                             |
| Browser       | Brave 1.100.58 (arm64), Chromium 158.0.8127.42                                   |
| Machine / GPU | MacBook Pro, Apple M3 Pro (integrated GPU), 36 GB memory, macOS Tahoe 26.7.3     |

Browser cache cleared before the run. The encoder was loaded and the 33 chunks embedded first, as on 2026-11-23. Load time measured in the worker with `performance.now()` around the first `getInstance` call.

| Step                                | Time       |
| ----------------------------------- | ---------- |
| Encoder cold load                   | ≈ 2,157 ms |
| Embed 33 chunks                     | ≈ 2,822 ms |
| Generator cold load (q4f16, WebGPU) | ≈ 5,819 ms |

The generator loaded on WebGPU with no errors. The adapter and `shader-f16` are not checked in code yet; the successful q4f16 load is the only evidence both are available.

**Downloads** (Network tab, 200 responses):

| File                                                | Size       | Time   |
| --------------------------------------------------- | ---------- | ------ |
| LFM2.5 `onnx/model_q4f16.onnx_data`                 | 255,107 kB | 3.78 s |
| LFM2.5 `onnx/model_q4f16.onnx`                      | 184 kB     | 118 ms |
| LFM2.5 `tokenizer.json`                             | 988 kB     | 193 ms |
| MiniLM `onnx/model_quantized.onnx`                  | 22,986 kB  | 605 ms |
| ONNX Runtime `ort-wasm-simd-threaded.asyncify.wasm` | 4,705 kB   | 159 ms |

This confirms the encoder's default in the browser is the `model_quantized.onnx` (q8) file.

**Pinned revision not used for every request.** The weights, tokenizer and config came from the pinned revisions, but some small requests went to `resolve/main/`:

- Range requests (`bytes=0-0`, 206) for each file's size, used only for progress totals. [pipelines.js:147](https://github.com/huggingface/transformers.js/blob/028721487d55aac3c7f6bad8d87d1b3511a1027c/packages/transformers/src/pipelines.js#L147) calls `get_file_metadata(model, file)` without the options. These run only when a `progress_callback` is passed, inside a try/catch.
- A full `config.json` fetch from `main`, used to decide which files to load. [pipelines.js:137](https://github.com/huggingface/transformers.js/blob/028721487d55aac3c7f6bad8d87d1b3511a1027c/packages/transformers/src/pipelines.js#L137) passes only `device` and `dtype`, and [get_files.js:30](https://github.com/huggingface/transformers.js/blob/028721487d55aac3c7f6bad8d87d1b3511a1027c/packages/transformers/src/utils/model_registry/get_files.js#L30) drops `revision`. This runs on every load, outside a try/catch.

Read from the 4.3.2 source, not tested: if `main` changes or is removed, the file list could be wrong or the load could fail. Every request went to Hugging Face (`huggingface.co` and its storage redirects), nothing else.

**Cached load.** Cache Storage (`transformers-cache`) kept. Run 1 after closing and reopening the tab, runs 2–4 after a page refresh.

| Step                                                  | Run 1      | Run 2      | Run 3      | Run 4      |
| ----------------------------------------------------- | ---------- | ---------- | ---------- | ---------- |
| Encoder cached load                                   | ≈ 900 ms   | ≈ 908 ms   | ≈ 810 ms   | ≈ 921 ms   |
| Embed 33 chunks                                       | ≈ 2,873 ms | ≈ 2,861 ms | ≈ 2,927 ms | ≈ 2,884 ms |
| Generator cached load (q4f16, WebGPU)                 | ≈ 602 ms   | ≈ 1,109 ms | ≈ 816 ms   | ≈ 626 ms   |
| Slowest LFM2.5 range request (excluding its redirect) | 47 ms      | 539 ms     | 256 ms     | 44 ms      |
| Generator load minus slowest range request            | ≈ 555 ms   | ≈ 570 ms   | ≈ 560 ms   | ≈ 582 ms   |

The variation in the generator's cached load follows the slowest range request to Hugging Face; the rest stays at about 555–580 ms. Consistent with the range requests running before the load, but four runs, not tested directly (e.g. by loading without a `progress_callback`). A direct test is planned and results will be written below.

No file was downloaded in full in any run. Hugging Face was still contacted: six `bytes=0-0` range requests (206, 0.6–0.7 kB, 14–539 ms each) to `resolve/main/` for the encoder model, the LFM2.5 `model_q4f16.onnx`, `model_q4f16.onnx_data`, `tokenizer.json`, `tokenizer_config.json` and `generation_config.json`, each after a redirect. The library sends these with `cache: 'no-store'`. The `config.json` fetch from `main` did not appear, so it was probably served from Cache Storage. Loading with no connection to Hugging Face is not tested.

**Cached load without the generator's `progress_callback`.** Same as above, with `progress_callback` removed from the generator's `getInstance` call only (the encoder still passes one). One run, after a page refresh.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 915 ms   |
| Embed 33 chunks                       | ≈ 2,892 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 428 ms   |

The range requests for the LFM2.5 model files, `tokenizer.json` and `generation_config.json` no longer appeared. Two requests remained:

- The encoder's `model_quantized.onnx` range request (137 ms redirect, 136 ms request), expected, since the encoder still passes a callback.
- A range request for LFM2.5 `tokenizer_config.json` on `main` (141 ms redirect, 16 ms request). This one does not depend on the callback: `get_files` checks for tokenizer files with `get_file_metadata(modelId, "tokenizer_config.json", {})` ([get_tokenizer_files.js:15](https://github.com/huggingface/transformers.js/blob/028721487d55aac3c7f6bad8d87d1b3511a1027c/packages/transformers/src/utils/model_registry/get_tokenizer_files.js#L15)), on every load.

The ≈ 428 ms is below the 555–582 ms in the table above. Those figures subtracted only the range request, not its redirect (about 140–150 ms each). Subtracting the slowest redirect plus request instead (≈ 186, 685, 398 and 192 ms), runs 1–4 come to about 416, 424, 418 and 434 ms, close to this run. A cached load without the callback still includes one round trip to Hugging Face for `tokenizer_config.json`.

Generation not yet tested.
