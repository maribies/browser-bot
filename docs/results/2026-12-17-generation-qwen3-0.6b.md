# 2026-12-17: Generation test, Qwen3-0.6B

The third generative model, after LFM2.5-350M ([2026-12-02](2026-12-02-generation-lfm2.5-350m.md), [prompt variations](2026-12-03-generation-prompts-lfm2.5-350m.md)) and OCC-RAG-0.6B ([2026-12-06](2026-12-06-generation-occ-rag-0.6b.md), [prompt variations](2026-12-07-generation-prompts-occ-rag-0.6b.md)). Qwen3 is a general chat model with a switchable "thinking" mode; it is not trained for answering from sources the way OCC-RAG is.

## Setup

|               |                                                                                                                |
| ------------- | -------------------------------------------------------------------------------------------------------------- |
| Model         | `onnx-community/Qwen3-0.6B-ONNX-OPT` (`model_q4f16.onnx` + `model_q4f16.onnx_data`, about 355 MB)              |
| Revision      | `4799e655597b49210adb5c1ebe5b9d3bd04005a0` (repo head, 2026-11-11)                                             |
| Licence       | Not stated on the ONNX repo; the base model `Qwen/Qwen3-0.6B` is Apache-2.0                                    |
| Library       | `@huggingface/transformers` 4.3.2                                                                              |
| Options       | `device: "webgpu"`, `dtype: "q4f16"`                                                                           |
| Browser       | Brave 1.101.66 (arm64), Chromium 159.0.8154.107 (changed since 2026-12-06: 1.100.59 / 158.0.8127.92)           |
| Machine / GPU | Same as 2026-12-02                                                                                             |
| Content       | `public/api/bot.json` as of commit `c370f98` (the original content; the 2026-12-09 content tweaks not applied) |
| Questions     | The same 13 questions and chunk ids as the earlier tests, including the extra chunks for 27, 34 and 36         |

**Why the OPT repo.** The card of `onnx-community/Qwen3-0.6B-ONNX` (the repo named in the plan) lists `new_version: onnx-community/Qwen3-0.6B-ONNX-OPT`. Both are ONNX conversions of `Qwen/Qwen3-0.6B`, quantized, not further trained. The OPT q4f16 build is about 355 MB against about 570 MB; neither card says what OPT changes.

**Prompt.** One conversation per question, no history: a system message, then one user message with the chunks and the question, in the same format as the LFM2.5-350M tests. The prompt is rendered with `apply_chat_template` and passed to the pipeline as a string:

```ts
const text = generator.tokenizer.apply_chat_template(messages, {
  tokenize: false,
  add_generation_prompt: true,
  enable_thinking: false,
});
```

`enable_thinking` isn't in the `ApplyChatTemplateOptions` type, but `apply_chat_template` passes extra keys to the template (`tokenization_utils.js` in 4.3.2), so the call carries a `@ts-expect-error`. The logged prompt for every question ends with the empty think block the template adds when thinking is off:

```
<|im_start|>assistant
<think>

</think>

```

System message, verbatim:

> You answer questions about Marissa. Use only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.

LFM2.5-350M's [run C](2026-12-03-generation-prompts-lfm2.5-350m.md#run-c---replace-return-reply-for-assumption-instructions) message, except the first sentence is split in two ("…about Marissa. Use only the text provided.").

User message, built per question (chunk texts joined with a newline, no ids):

```
Text:
<chunk text>
<chunk text>

Question:
<question>
```

**Decoding settings.** From `Qwen/Qwen3-0.6B`'s card for non-thinking mode, except `max_new_tokens`:

| Setting          | Value | Source                                                                                  |
| ---------------- | ----- | --------------------------------------------------------------------------------------- |
| `do_sample`      | true  | Qwen's card: "DO NOT use greedy decoding" (written for thinking mode)                   |
| `temperature`    | 0.7   | Qwen's card, non-thinking mode                                                          |
| `top_p`          | 0.8   | Qwen's card, non-thinking mode                                                          |
| `top_k`          | 20    | Qwen's card, non-thinking mode                                                          |
| `min_p`          | 0     | Qwen's card; not read anywhere in Transformers.js 4.3.2's generation code, so no effect |
| `max_new_tokens` | 512   | Carried over from the OCC-RAG tests; no answer came close                               |

`random.seed(42)` before each question. The onnx-community cards' example uses `do_sample: false` with thinking left on; Qwen's card was followed instead.

**Parsing.** None needed: `return_full_text: false`, and the answer is `output[0].generated_text`.

## Results

The browser cache was not cleared: the origin's Cache Storage still held the OCC-RAG files from 2026-12-06. The Qwen3 files were all added during this run, so the generator load is a first download.

| Step                                | Time       |
| ----------------------------------- | ---------- |
| Encoder cached load                 | ≈ 982 ms   |
| Embed 33 chunks                     | ≈ 2,777 ms |
| Generator cold load (q4f16, WebGPU) | ≈ 9,802 ms |

Generator files cached by this run, from Cache Storage:

| File                         | Size (bytes) |
| ---------------------------- | ------------ |
| `config.json`                | 1,770        |
| `generation_config.json`     | 249          |
| `tokenizer.json`             | 9,117,036    |
| `tokenizer_config.json`      | 5,051        |
| `onnx/model_q4f16.onnx`      | 357,297      |
| `onnx/model_q4f16.onnx_data` | 355,155,968  |

About 364 MB in all, downloaded in about 8 s according to the cache timestamps (3:54:09 to 3:54:17 PM).

Answers, verbatim:

| Index | Question                                                    | ms  | Answer                                                                                                                                                       |
| ----- | ----------------------------------------------------------- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0     | What kind of engineer is she?                               | 363 | She is a full-stack engineer.                                                                                                                                |
| 1     | What does she enjoy doing?                                  | 253 | She enjoys finding solutions to ambiguous problems and building something people actually want to use.                                                       |
| 2     | What has she built before?                                  | 467 | She has built a number of things before, including garment segmentation models, ML and full-stack engineering, and open-source software development.         |
| 4     | What position did Marissa play in soccer?                   | 151 | Marissa played a utility position in soccer.                                                                                                                 |
| 5     | Does she know anything about AI?                            | 205 | Yes, she does know anything about AI.                                                                                                                        |
| 7     | Does she like to learn?                                     | 362 | Text says she is a product-minded, AI-tinkering, polyglot builder and lifelong learner. So, she likes to learn.                                              |
| 10    | Did Marissa have a previous career?                         | 167 | Yes, Marissa had a previous career.                                                                                                                          |
| 19    | What does she know about testing?                           | 374 | She knows about testing through her work with garment segmentation and pixel pup, which involved verifying suite, running tests, and implementing solutions. |
| 21    | What was Claude's role for the browser bot?                 | 215 | Claude was a reviewer and a rubber duck that only provided hints when asked.                                                                                 |
| 24    | Did Claude play a role in the pixel pup project?            | 133 | Yes, based on the text.                                                                                                                                      |
| 27    | Did Claude play a role in the garment segmentation project? | 263 | The text does not provide information about whether Claude played a role in the garment segmentation project.                                                |
| 34    | Did she go to school for engineering or computer science?   | 245 | The text does not specify whether Marissa went to school for engineering or computer science.                                                                |
| 36    | Does Marissa know Java?                                     | 364 | Based on the provided text, it does not mention Java in any context. Therefore, we cannot confirm or deny whether Marissa knows Java.                        |

Compared with LFM2.5-350M run C (same system message apart from the split first sentence, same user message format): 0, 1 and 10 are word for word the same. The others changed.

Time per question: 133–467 ms. The first question took 363 ms.

#### Evaluating the answers:

- Supported by the text:
  - 0, 1, 10 Same as LFM2.5-350M run C.
  - 7, 21
  - 5 "Yes"; "does know anything" wording.
  - 24 "Yes", without saying what the role was.
- Partially supported:
  - 2 "garment segmentation models"; the rest are fields, not things built.
  - 19 "implementing solutions" isn't in the text.
  - 4 "a utility position". Almost not supported, but it's keying off of "utility player" so it tried to use the text.
- Not supported:
  - none
- Abstained:
  - 27, 34, 36 Correct abstentions; none offers to contact Marissa; 36 says "we".
  - none where the answer is in the text.
- Not answered:
  - none

#### Conclusion

This is the best run so far, but it does still have some wonkiness in the answers. It did answer every question and it correctly abstains on the three questions that can't be answered. It also didn't repeat itself in a loop or run out of tokens. And it was pretty darn fast, which is impressive given that it's also one of the smallest download sizes.

It also answered all the questions with an answer. It really seemed to try to answer from the provided text, although for a few the phrasing was just off or a bit misleading- like the answer for number 4, the position, or number 5, "she does know anything about" it's very awkward phrasing, repeating back the question in the affirmative.

## Observations

More tests will be needed. I would like to see if we can get some of the paraphrasing wonkiness down, especially because that might be hard to check after getting the model response back.

Some possible next steps would be to play around with some of the arguments passed into the generator.

1. Re-running with some different random number seeds to see if that affects anything would be a good test.
2. I could try to lower the temperature to see if that has any effect.
3. Tweak the system-message. I think leaving out contacting me is a good way to go, as that can be added in later.
