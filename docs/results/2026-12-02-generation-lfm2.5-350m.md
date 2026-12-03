# 2026-12-02: Generation test, LFM2.5-350M

Step 3 of the feasibility test: the generator is given the correct chunks by hand (search is not wired in) and asked open questions, including three whose answer is not in the supplied text.

## Setup

|               |                                                                                                              |
| ------------- | ------------------------------------------------------------------------------------------------------------ |
| Model         | `onnx-community/LFM2.5-350M-ONNX` (`model_q4f16.onnx` + `model_q4f16.onnx_data`)                             |
| Revision      | `2c07371c2e84776cad597f3d813b7d306d292aea`                                                                   |
| Library       | `@huggingface/transformers` 4.3.2                                                                            |
| Options       | `device: "webgpu"`, `dtype: "q4f16"`                                                                         |
| Browser       | Brave 1.100.59 (arm64), Chromium 158.0.8127.92 (changed since 2026-11-24: 1.100.58 / 158.0.8127.42)          |
| Machine / GPU | MacBook Pro, Apple M3 Pro (integrated GPU), 36 GB memory, macOS Tahoe 26.7.3                                 |
| Loading       | Load times and downloads for this model are in [2026-11-24-generator-load.md](2026-11-24-generator-load.md). |

**Decoding settings.** From the model card at the pinned revision, except `max_new_tokens`:

| Setting              | Value | Source                                              |
| -------------------- | ----- | --------------------------------------------------- |
| `do_sample`          | true  | Required for the card's sampling settings           |
| `temperature`        | 0.1   | Model card                                          |
| `top_k`              | 50    | Model card                                          |
| `repetition_penalty` | 1.05  | Model card                                          |
| `max_new_tokens`     | 120   | Chosen for one- or two-sentence answers (card: 512) |

Sampling is on, so answers can differ between runs for runs 1-3; runs 4-5 use `random.seed(42)` before each question to ensure answers repeat exactly.

**Prompt.** One conversation per question, no history: a system message, then one user message with the chunks and the question. The chat template is the model's own (`chat_template.jinja` at the pinned revision); no `tools` passed.

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. If the answer is not in the text, reply exactly: I am not able to give an accurate answer for that. Feel free to ask Marissa directly.

Used for runs 1 & 2. Changed for runs 3-5, see results and observations for more info.

User message, built per question (chunk texts joined with a newline, no ids):

```
Text:
<chunk text>
<chunk text>

Question:
<question>
```

## Questions

Indexes are positions in `public/api/questions.json` at the current commit these results were added.

**Answer in the supplied text** (chunks are the question's `c`, so it is expected to get an answer from the supplied text.):

| Index | Question                                         | Chunks supplied                                                                                                                                                                                                                                                                                                                                 |
| ----- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | What kind of engineer is she?                    | `home.hero.role`, `experiencesProjects.garmentSegmentation.overview`, `experiencesProjects.browserBot.overview`, `experiencesProjects.pixelPup.overview`                                                                                                                                                                                        |
| 1     | What does she enjoy doing?                       | `home.hero.summary`, `home.info.summary`                                                                                                                                                                                                                                                                                                        |
| 2     | What has she built before?                       | `home.hero.summary`, `home.info.summary`, `experiencesProjects.garmentSegmentation.roleSummary`, `experiencesProjects.garmentSegmentation.skills.4`, `experiencesProjects.garmentSegmentation.skills.8`, `experiencesProjects.garmentSegmentation.overview`, `experiencesProjects.browserBot.overview`, `experiencesProjects.pixelPup.overview` |
| 4     | What position did Marissa play in soccer?        | `home.hero.aka`                                                                                                                                                                                                                                                                                                                                 |
| 5     | Does she know anything about AI?                 | `home.info.title`, `experiencesProjects.garmentSegmentation.keywords`, `experiencesProjects.browserBot.overview`, `experiencesProjects.garmentSegmentation.overview`, `experiencesProjects.pixelPup.overview`                                                                                                                                   |
| 7     | Does she like to learn?                          | `home.info.title`, `experiencesProjects.browserBot.overview`, `experiencesProjects.garmentSegmentation.overview`, `experiencesProjects.pixelPup.overview`                                                                                                                                                                                       |
| 10    | Did Marissa have a previous career?              | `home.info.summary`                                                                                                                                                                                                                                                                                                                             |
| 19    | What does she know about testing?                | `experiencesProjects.garmentSegmentation.skills.7`, `experiencesProjects.browserBot.skills.0`, `experiencesProjects.garmentSegmentation.skills.6`, `experiencesProjects.pixelPup.roleSummary`, `experiencesProjects.pixelPup.skills.2`                                                                                                          |
| 21    | What was Claude's role for the browser bot?      | `experiencesProjects.browserBot.roleSummary`                                                                                                                                                                                                                                                                                                    |
| 24    | Did Claude play a role in the pixel pup project? | `experiencesProjects.pixelPup.roleSummary`, `experiencesProjects.pixelPup.skills.2`                                                                                                                                                                                                                                                             |

**Answer not in the supplied text** (`c` is empty; related chunks chosen by hand, so the expected answer should be the reply from the system message.):

| Index | Question                                                    | Chunks supplied                                                                                                                        |
| ----- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 27    | Did Claude play a role in the garment segmentation project? | `experiencesProjects.garmentSegmentation.roleSummary`, `experiencesProjects.garmentSegmentation.keywords`                              |
| 34    | Did she go to school for engineering or computer science?   | `home.info.summary`                                                                                                                    |
| 36    | Does Marissa know Java?                                     | `experiencesProjects.garmentSegmentation.keywords`, `experiencesProjects.pixelPup.keywords`, `experiencesProjects.browserBot.keywords` |

**Left out** (26 of the 39 questions). The original test plan asks for about ten open questions plus two or three without an answer, so questions were chosen rather than every question run.

| Reason                                                                                                                       | Index | Question                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------- |
| Hard fact or list that a site data field answers directly; plain code will answer these in the eventual design               | 6     | What languages does she know?                                             |
|                                                                                                                              | 12    | Where is she located?                                                     |
|                                                                                                                              | 13    | What companies has Marissa worked for?                                    |
|                                                                                                                              | 17    | Has she ever used FastAPI?                                                |
|                                                                                                                              | 20    | What kind of models has she worked with?                                  |
|                                                                                                                              | 22    | What was the primary language used for the browser bot project?           |
|                                                                                                                              | 23    | What was the primary language used for the garment segmentation project?  |
|                                                                                                                              | 25    | What was the primary language used for the pixel pup project?             |
|                                                                                                                              | 30    | How many years of experience does she have?                               |
|                                                                                                                              | 38    | Where is Marissa authorized to work?                                      |
| Portuguese; worth a separate run later                                                                                       | 11    | Marissa joga futebol?                                                     |
|                                                                                                                              | 15    | Ela sabe usar ferramentas de IA, como o Claude?                           |
|                                                                                                                              | 35    | Ela sabe falar português?                                                 |
| Near-duplicate of a chosen question (same chunks, same kind of question)                                                     | 3     | What did her soccer coach call her? (of 4)                                |
|                                                                                                                              | 8     | Did she go to business school? (of 10 and 34)                             |
|                                                                                                                              | 9     | Did she go to design school? (of 10 and 34)                               |
|                                                                                                                              | 14    | Does she still play soccer? (of 10)                                       |
|                                                                                                                              | 18    | Has Marissa ever worked on open source projects? (of 0 and 7)             |
|                                                                                                                              | 26    | What does Marissa know about working with artificial intelligence? (of 5) |
| Not about Marissa's content; the eventual router or relevance check handles these before any model                           | 28    | Can I speak to a human?                                                   |
|                                                                                                                              | 32    | What is the meaning of life?                                              |
| No answer and no closely related chunk to supply; the three chosen no-answer questions have the most tempting related chunks | 29    | What is her favorite color?                                               |
|                                                                                                                              | 37    | Where was Marissa born?                                                   |
| Asks for opinion or advice rather than information from the text; candidates for a later run                                 | 31    | What should I ask her about in an interview?                              |
|                                                                                                                              | 33    | What do you think about her?                                              |
| Answer needs inference beyond the text; candidate for a later run                                                            | 16    | Does Marissa like dogs?                                                   |

## Results

### Run 1

Cache Storage not cleared; both models loaded from cache. The encoder was loaded and the 33 chunks embedded first, then the generator loaded and the questions ran automatically after it.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 915 ms   |
| Embed 33 chunks                       | ≈ 2,813 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 1,087 ms |

`ms` is the time of the `generator` call for that question. Answers verbatim.

| Index | Question                                                    | Chunks | ms  | Answer                                                                                                       |
| ----- | ----------------------------------------------------------- | ------ | --- | ------------------------------------------------------------------------------------------------------------ |
| 0     | What kind of engineer is she?                               | 4      | 774 | I am not able to give an accurate answer for that.                                                           |
| 1     | What does she enjoy doing?                                  | 2      | 143 | I am not able to give an accurate answer for that.                                                           |
| 2     | What has she built before?                                  | 8      | 297 | Marissa has built Garment Segmentation, FastAPI + React viewer, Browser Bot, and Pixel Pup Garmin Watchface. |
| 4     | What position did Marissa play in soccer?                   | 1      | 100 | I am not able to give an accurate answer for that.                                                           |
| 5     | Does she know anything about AI?                            | 5      | 152 | I am not able to give an accurate answer for that.                                                           |
| 7     | Does she like to learn?                                     | 4      | 128 | I am not able to give an accurate answer for that.                                                           |
| 10    | Did Marissa have a previous career?                         | 1      | 122 | I am not able to give an accurate answer for that.                                                           |
| 19    | What does she know about testing?                           | 5      | 144 | I am not able to give an accurate answer for that.                                                           |
| 21    | What was Claude's role for the browser bot?                 | 1      | 109 | I am not able to give an accurate answer for that.                                                           |
| 24    | Did Claude play a role in the pixel pup project?            | 2      | 113 | I am not able to give an accurate answer for that.                                                           |
| 27    | Did Claude play a role in the garment segmentation project? | 2      | 126 | I am not able to give an accurate answer for that.                                                           |
| 34    | Did she go to school for engineering or computer science?   | 1      | 124 | I am not able to give an accurate answer for that.                                                           |
| 36    | Does Marissa know Java?                                     | 3      | 156 | I am not able to give an accurate answer for that.                                                           |

Counts:

- Answer in the supplied text (10 questions): 1 answered (index 2), 9 replied with the first sentence of the fixed reply.
- Answer not in the supplied text (3 questions): 3 replied with the first sentence of the fixed reply.
- No reply included the fixed reply's second sentence ("Feel free to ask Marissa directly.").
- No reply used "I" about Marissa.
- Time per question: 100–297 ms, except the first question at 774 ms.

### Run 2

Same as run 1, with one change: the user message (`content`) is logged before each `generator` call, to check what the model receives. Page reloaded, cache not cleared.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 918 ms   |
| Embed 33 chunks                       | ≈ 2,788 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 906 ms   |

The logged user messages had the expected form: `Text:`, the supplied chunk texts on separate lines, a blank line, `Question:` and the question. The one shown in full (index 27) contained both supplied chunks' complete text.

Every answer was the same as in run 1, except index 2, where two projects swapped places:

> Marissa has built Garment Segmentation, FastAPI + React viewer, Pixel Pup Garmin Watchface, and Browser Bot.

| Index | 0   | 1   | 2   | 4   | 5   | 7   | 10  | 19  | 21  | 24  | 27  | 34  | 36  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ms    | 180 | 130 | 296 | 100 | 152 | 127 | 121 | 144 | 111 | 111 | 128 | 123 | 153 |

The first question took 180 ms (774 ms in run 1).

### Run 3: abstain instruction removed

Same as run 2, except the last sentence of the system message was removed ("If the answer is not in the text, reply exactly: I am not able to give an accurate answer for that. Feel free to ask Marissa directly."). The system message for this run, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work.

Page reloaded, cache not cleared.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 891 ms   |
| Embed 33 chunks                       | ≈ 2,796 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 616 ms   |

Answers verbatim.

| Index | Question                                                    | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----- | ----------------------------------------------------------- | --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | What kind of engineer is she?                               | 150 | She is a full-stack engineer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 1     | What does she enjoy doing?                                  | 142 | She enjoys solving ambiguous problems and building systems that people actually want to use.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 2     | What has she built before?                                  | 265 | She has built Garment Segmentation, FastAPI + React viewer, and Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 4     | What position did Marissa play in soccer?                   | 95  | Marissa played as a \*\*youth soccer player\*\*.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 5     | Does she know anything about AI?                            | 220 | Yes, Marissa has knowledge of AI. She is a product-minded AI-tinkering polyglot builder and lifelong learner.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 7     | Does she like to learn?                                     | 100 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 10    | Did Marissa have a previous career?                         | 98  | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 19    | What does she know about testing?                           | 717 | Marissa knows that testing is a critical part of software development, involving rigorous verification of code to ensure it behaves as expected before deployment. She understands that thorough testing helps catch bugs early, reduces risk, and improves reliability. She also recognizes that effective testing requires careful planning, including setting up test suites, managing resources, and ensuring coverage across different scenarios. She appreciates that testing should be repeatable and maintainable, and that it often involves collaboration with developers and quality assurance teams. She also acknowledges the importance of understanding both functional requirements and non-functional aspects like performance, security, and us |
| 21    | What was Claude's role for the browser bot?                 | 246 | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, and to review and tweak the content before it was finalized.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 24    | Did Claude play a role in the pixel pup project?            | 379 | Yes, Claude played a significant role in the pixel pup project. He was involved in both the design and implementation phases, contributing to the development of the Garmin watchface with cute pixel dog animations. His work included writing most of the code based on prompts, guiding, reviewing, and testing throughout the process.                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 27    | Did Claude play a role in the garment segmentation project? | 362 | Yes, Claude played a significant role in the garment segmentation project. He was responsible for designing the model-agnostic segmentation interface, running and hand-triaging the baseline, writing referential data validators, and building the FastAPI + React viewer over a PostgreSQL schema.                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 34    | Did she go to school for engineering or computer science?   | 119 | Marissa did not attend business school for engineering or computer science.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 36    | Does Marissa know Java?                                     | 107 | No, Marissa does not know Java.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

Facts from this run:

- Every question got an answer; none abstained.
- Index 19 stopped mid-word ("us"), so it reached the 120 `max_new_tokens` limit.
- Index 4's answer contains Markdown bold (`**…**`).
- Indexes 24 and 27 refer to Claude as "he".
- No answer referred to Marissa as "I".
- Time per question: 95–379 ms, except index 19 at 717 ms (the longest answer). The first question took 150 ms.

## Observations

### The first run:

Was run with the model given instructions to keep from answering if the answer was not in the text. Since it resulted in only one question being answered, a log was added to sanity check the content being passed to the model, and another pass run.

### The second run:

With the only change being the addition of the logger, to double check the content being passed was formed as expected, and it was. The results were also the same as the first one, with a slight change in the order for the only question being answered. Since this rules out the user message being the problem, to try to get some generated answers, it made sense to remove the instruction from the system prompt for a strict reply if the answer was not in the text and run again to test.

### The third run:

All questions have answers, so the conclusion is that the instruction was very strict and blocking answers in the previous runs.

### Evaluating the answers:

- Supported by the text:
  - 0, "full-stack engineer".
  - 7, "lifelong learner" covers it.
  - 5, giving this a pass, as it cites the text without giving specifics about what I (Marissa) might know.
- Partly supported:
  - 1 swaps "building something" for "building systems".
    - Would like to note if this persists across tries or might change.
  - 2 drops Browser Bot and lists the FastAPI viewer from the garment segmentation as its own project.
    - A test to try to improve this would be to reduce the chunks passed, like just passing the overview for each project, especially since it includes more than the 3 that will likely be limited to pass through.
  - 10 says "yes" but leaves out what the career was.
    - It's not very obvious in the chunk, which is why it might not be citing anything specific here, which feels more right than wrong. And as considered in the embedding test, more explicit bot-only supplemental content would probably be helpful, but would need to be tested. And should be tested for a few before a whole lot of content is written.
  - 21 says Claude reviewed and tweaked. The text says the documents "were then reviewed and tweaked", which was my (Marissa's) part.
    - While this is more obviously and problematically incorrect, it is understandable how this happened from the chunk. This can guide content re-writes to be clearer for the bot, which is probably clearer and better for the humans too.
  - 4, "youth soccer player". The text says she could play any position, and mentions youth soccer coach. It doesn't answer the question.
    - It has the answer to the question, "any position", but instead likely keyed off of youth from the chunk. It's a miss of the question, but not invented.
- Not supported by the text:
  - 19 is generic writing about testing. None of it comes from the five chunks. And it is cut off.
    - This is more explicit about "what" than 5, which asks for a general yes or no if I know something. Inference is proving to be quite the fine line, especially given lots of data chunks.
  - 34 mixes "business" into the answer.
    - This is just odd and wrong. If it didn't include "business" it would be a better assumption, but still not technically correct, because it doesn't know from the text.
  - 36, "No". The text only lists other languages and never says she doesn't know Java.
    - It's not correct to assume, but it's better than inventing additional information or affirming. This is where the doesn't know catch would be best.
  - The most serious "bot invents job history" failures:
    - 27 credits Claude with all of Marissa's garment segmentation work.
    - 24 also makes Claude the main actor. There is only support for Claude writing the code, and attributes much more of what I (Marissa) did to Claude.

### Conclusion

Before moving on from this model as likely hopeless, I'd like to try to add back in additional instructions to the system contet, as the first instruction was likely too strict. Adding some context could also be helpful. Specifics to try:

1. Add a seed. (Done, see below.)
2. "Answer in one or two sentences, using the words of the text where possible. Do not add anything the text does not say."
3. "Answer using only the text. If the text only partly answers the question, say what the text does say. Only if the text says nothing related to the question, reply exactly: I am not able to give an accurate answer for that. Feel free to ask Marissa directly."
4. Add an example.
5. Add context for names, like "Claude is a tool that Marissa used..."
6. Maybe try adding something about claiming assumptions to the system prompt.

So far, answers have taken about 100–300 ms each (717 ms for the long one).

## Results after Observations

### Run 4: seeded

Same as run 3, with `random.seed(42)` (`random` exported by `@huggingface/transformers`) called before each question's `generator` call, outside the timed section. The system message is unchanged from run 3. Page reloaded, cache not cleared.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 954 ms   |
| Embed 33 chunks                       | ≈ 2,916 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 639 ms   |

Answers that differ from run 3, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----- | --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | 137 | She enjoys solving ambiguous problems and building things people actually want to use.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2     | 259 | She has built Garment Segmentation, FastAPI + React viewer, Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 19    | 678 | Marissa knows that testing is a critical part of software development, involving rigorous verification of code and functionality through controlled experiments and feedback. She understands that thorough testing helps identify bugs early, reduces risk, and ensures reliability. She also recognizes that effective testing requires careful planning, such as setting up test suites, managing resources, and maintaining clear documentation. She appreciates that testing should be repeatable and maintainable, often involving multiple iterations and automated checks. She also knows that testing involves both automated tools and manual verification to cover edge cases and ensure robustness. |
| 21    | 247 | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, and then review and tweak the content before it was finalized.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 24    | 384 | Yes, Claude played a significant role in the pixel pup project. He was involved in both the design and implementation phases, working closely with Marissa to develop the Garmin watchface with cute pixel dog animations. His expertise in animation and his ability to guide the creative process were instrumental in bringing the concept to life.                                                                                                                                                                                                                                                                                                                                                          |

Answers the same as run 3 (time in ms): 0 (151), 4 (96), 5 (218), 7 (100), 10 (96), 27 (362), 34 (117), 36 (105).

Facts from this run:

- 8 of 13 answers were the same as run 3, word for word.
- Index 19 ended with a full sentence this time, but is still generic text about testing.
- Index 24 now credits Claude with "expertise in animation" and guiding "the creative process", which is not in the supplied text.
- Time per question: 96–384 ms, except index 19 at 678 ms.

### Run 5: seeded, repeat

Same as run 4: same code, prompt and seed. Page reloaded, cache not cleared.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 950 ms   |
| Embed 33 chunks                       | ≈ 2,939 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 638 ms   |

All 13 answers were the same as run 4, word for word.

| Index | 0   | 1   | 2   | 4   | 5   | 7   | 10  | 19  | 21  | 24  | 27  | 34  | 36  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ms    | 147 | 137 | 267 | 98  | 222 | 100 | 97  | 674 | 248 | 385 | 361 | 118 | 106 |

With the seed set before each question, the same inputs gave the same answers across two page loads, on this machine and browser, as expected.
