# 2026-12-03: Generation test, content tweaks, LFM2.5-350M

Continues [2026-12-03-generation-prompts-lfm2.5-350m.md](2026-12-03-generation-prompts-lfm2.5-350m.md). Run C was the best system message there. This test keeps run C's system message and changes the content instead, to see whether small content changes help more than prompt changes.

The content changes are for this test only and will be reverted afterwards.

## Setup

Same as the [prompt variations test](2026-12-03-generation-prompts-lfm2.5-350m.md#setup): model, revision, library, options, browser, machine, decoding settings, seed, the 13 questions and their chunk ids, and the user message format.

System message, run C, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.

## Content changes

Four chunks in `public/api/bot.json` changed. Two kinds of change: a subject added to each role summary, and the viewer described as part of the garment segmentation project.

| Chunk                                                 | Before                                                                                                                                                                                                                                                                                 | After                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `experiencesProjects.browserBot.roleSummary`          | Browser Bot: Sole author. Planned and designed the project, with Claude assisting in summarizing and organizing documents and research, which was then reviewed and tweaked. Code was written by hand, using Claude as a reviewer and rubber duck that only provided hints when asked. | Browser Bot: She was the sole author. She planned and designed the project, with Claude assisting in summarizing and organizing documents and research, which she then reviewed and tweaked. She wrote the code by hand, using Claude as a reviewer and rubber duck that only provided hints when asked. |
| `experiencesProjects.garmentSegmentation.roleSummary` | Garment Segmentation: Main author. Designed the model-agnostic segmentation interface, ran and hand-triaged the baseline, wrote the referential data validators, and built the FastAPI + React viewer over a PostgreSQL schema.                                                        | Garment Segmentation: She was the main author. She designed the model-agnostic segmentation interface, ran and hand-triaged the baseline, wrote the referential data validators, and built the project's FastAPI + React viewer over a PostgreSQL schema.                                                |
| `experiencesProjects.garmentSegmentation.skills.8`    | Garment Segmentation: Built a local FastAPI and React/TypeScript viewer serving 24-megapixel originals downscaled and cached beside each model's cut-out and verdict.                                                                                                                  | Garment Segmentation: Built a local FastAPI and React/TypeScript viewer to more easily view the project's data, which serves 24-megapixel originals downscaled and cached beside each model's cut-out and verdict.                                                                                       |
| `experiencesProjects.pixelPup.roleSummary`            | Pixel Pup: Designed and implemented a Garmin watchface with cute pixel dog animations using Claude to write most of the code based on prompting, while guiding, reviewing, and testing along the way. Developed and provided the art assets.                                           | Pixel Pup: She designed and implemented a Garmin watchface with cute pixel dog animations using Claude to write most of the code based on her prompting, while she guided, reviewed, and tested along the way. She developed and provided the art assets.                                                |

Questions whose chunks include a changed chunk:

| Chunk                             | Questions (index) |
| --------------------------------- | ----------------- |
| `browserBot.roleSummary`          | 21                |
| `garmentSegmentation.roleSummary` | 2, 27             |
| `garmentSegmentation.skills.8`    | 2                 |
| `pixelPup.roleSummary`            | 19, 24            |

The other questions get unchanged chunks, so differences there would come from sampling, not content. With the same seed, they are expected to match run C.

Run C answers, for comparison: see [run C](2026-12-03-generation-prompts-lfm2.5-350m.md#run-c---replace-return-reply-for-assumption-instructions).

## Results

Browser cache cleared before the run, so both loads are cold.

| Step                                | Time       |
| ----------------------------------- | ---------- |
| Encoder cold load                   | ≈ 2,444 ms |
| Embed 33 chunks                     | ≈ 2,792 ms |
| Generator cold load (q4f16, WebGPU) | ≈ 5,773 ms |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                      |
| ----- | --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 170 | She is a full-stack engineer.                                                                                                                                                                                                                                                                               |
| 1     | 161 | She enjoys finding solutions to ambiguous problems and building something people actually want to use.                                                                                                                                                                                                      |
| 2     | 174 | She was the main author.                                                                                                                                                                                                                                                                                    |
| 4     | 83  | Marissa played as a player.                                                                                                                                                                                                                                                                                 |
| 5     | 272 | Yes, she has knowledge of AI, specifically fine-tuning open-source segmentation models to improve their performance on clothing-related images and document learning through practical applications.                                                                                                        |
| 7     | 106 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                |
| 10    | 110 | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                         |
| 19    | 372 | She knows about mutation testing, verification of a suite through teeth by mutation testing, and the importance of running tests against PostgreSQL in Docker rather than SQLite. She also knows about the need to close the dev/prod parity gap with transaction-per-test rollback.                        |
| 21    | 223 | Claude's role for the browser bot was to assist with summarizing and organizing documents and research, reviewing and tweaking the content before it was shared publicly.                                                                                                                                   |
| 24    | 112 | Yes, Claude played a role in the pixel pup project.                                                                                                                                                                                                                                                         |
| 27    | 401 | The text does not provide any information regarding Claude's involvement in the garment segmentation project. It only mentions his role as the main author and his contributions to the design of the model-agnostic segmentation interface, baseline, and FastAPI + React viewer over a PostgreSQL schema. |
| 34    | 293 | The text does not specify whether she went to school for engineering or computer science. It mentions her background in retail, futebol, marathons, and digital nomadism but does not provide evidence of her education.                                                                                    |
| 36    | 116 | No, Marissa does not know Java.                                                                                                                                                                                                                                                                             |

The eight questions with unchanged chunks (0, 1, 4, 5, 7, 10, 34, 36) match run C word for word. Of the five with changed chunks, 24 matches run C; 2, 19, 21 and 27 changed.

Time per question: 83–401 ms. The first question took 170 ms.

#### Evaluating the answers:

- Supported by the text:
  - 0, 1, 7 Same as run C.
  - 24 Same as run C.
  - 19 All from the text; "verification of a suite through teeth" misreads "had teeth".
- Partially supported:
  - 5, 10, 34 Same as run C.
  - 21 Reviewing and tweaking still credited to Claude; "shared publicly" added.
  - 27 First sentence correct; "his role as the main author".
- Not supported:
  - 2 "She was the main author." Doesn't answer the question.
  - 4, 36 Same as run C.

#### Conclusion

Disappointing results. It did not help, almost seemed to be worse.

## Observations

Time to move on from this model.
