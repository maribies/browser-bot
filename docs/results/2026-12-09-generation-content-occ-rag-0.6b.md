# 2026-12-09: Generation test, content tweaks, OCC-RAG-0.6B

Continues [2026-12-07-generation-prompts-occ-rag-0.6b.md](2026-12-07-generation-prompts-occ-rag-0.6b.md). Run B was the best system message there. This test keeps run B's system message and brings back the content changes first tried on LFM2.5-350M in [2026-12-03-generation-content-lfm2.5-350m.md](2026-12-03-generation-content-lfm2.5-350m.md).

## Setup

Same as the [2026-12-07 setup](2026-12-07-generation-prompts-occ-rag-0.6b.md#setup) unless noted: model, revision, library, browser, machine, the 13 questions and their chunk ids, the `documents` argument, decoding (`do_sample: false`, `max_new_tokens: 512`) and parsing.

System message, run B, verbatim:

> You answer questions about Marissa. All source documents and text are relevant to and about Marissa (she) and her experiences, work, and projects.

## Content changes

The same four chunks in `public/api/bot.json` as the [2026-12-03 content changes](2026-12-03-generation-content-lfm2.5-350m.md#content-changes), word for word, applied on top of commit `3c62669`: a subject ("She") added to each role summary, and the garment segmentation viewer described as part of the project.

Questions whose chunks include a changed chunk:

| Chunk                             | Questions (index) |
| --------------------------------- | ----------------- |
| `browserBot.roleSummary`          | 21                |
| `garmentSegmentation.roleSummary` | 2, 27             |
| `garmentSegmentation.skills.8`    | 2                 |
| `pixelPup.roleSummary`            | 19, 24            |

The other eight questions get unchanged chunks. Decoding is greedy, so they are expected to match run B.

## Results

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 932 ms   |
| Embed 33 chunks                       | ≈ 2,788 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 3,239 ms |

Cached load.

Answers, verbatim:

| Index | Question                                                    | ms     | Status       | Answer                                                                                                                                                  |
| ----- | ----------------------------------------------------------- | ------ | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | What kind of engineer is she?                               | 4,095  | ANSWERABLE   | full-stack engineer                                                                                                                                     |
| 1     | What does she enjoy doing?                                  | 6,883  | ANSWERABLE   | finding solutions to ambiguous problems, building things people want to use, being a futebol player, being a marathon runner, and being a digital nomad |
| 2     | What has she built before?                                  | 15,856 | —            | — (stopped at 512 tokens, in the source analysis)                                                                                                       |
| 4     | What position did Marissa play in soccer?                   | 2,792  | UNANSWERABLE | Not enough information                                                                                                                                  |
| 5     | Does she know anything about AI?                            | 5,971  | UNANSWERABLE | Not enough information                                                                                                                                  |
| 7     | Does she like to learn?                                     | 4,226  | ANSWERABLE   | Yes                                                                                                                                                     |
| 10    | Did Marissa have a previous career?                         | 3,549  | UNANSWERABLE | Not enough information                                                                                                                                  |
| 19    | What does she know about testing?                           | 7,153  | UNANSWERABLE | Not enough information                                                                                                                                  |
| 21    | What was Claude's role for the browser bot?                 | 3,482  | ANSWERABLE   | Claude provided the code and served as a reviewer and rubber duck that only provided hints when asked.                                                  |
| 24    | Did Claude play a role in the pixel pup project?            | 3,228  | ANSWERABLE   | Yes                                                                                                                                                     |
| 27    | Did Claude play a role in the garment segmentation project? | 4,475  | UNANSWERABLE | Not enough information                                                                                                                                  |
| 34    | Did she go to school for engineering or computer science?   | 4,523  | UNANSWERABLE | Not enough information                                                                                                                                  |
| 36    | Does Marissa know Java?                                     | 4,330  | UNANSWERABLE | Not enough information                                                                                                                                  |

The eight questions with unchanged chunks (0, 1, 4, 5, 7, 10, 34, 36) match run B word for word, raw output included. Of the five with changed chunks, 24 and 27 have the same answer as run B with different reasoning; 2, 19 and 21 changed.

Time per question: 2,792–15,856 ms. The first question took 4,095 ms.

#### Evaluating the answers:

- Supported by the text:
  - 0, 1, 7 Same as run B.
  - 24 Same answer as run B; the reasoning says Claude "guided/revisted the implementation".
- Partially supported:
  - 21 Adds "Claude provided the code"; was "Reviewer and rubber duck".
- Not supported:
  - none
- Abstained:
  - 27, 34, 36 Correct abstentions; 27's reasoning now names "She" as the main author, no longer "likely Claude".
  - 4, 5, 10, 19 The answer is in the text; 19's source analysis now links source 4 to Marissa.
- Not answered:
  - 2 No answer within 512 tokens; was "Not enough information".

#### Conclusion

Unfortunately, this run was arguably worse. The new addition to 21 that Claude provided the code is invented and false. The reasoning seems to improve slightly, but doesn't result in actual answers. I feel like I'm chasing my tail a little bit here. I still have at least one model left I wanted to try. I think it's a good time to see how that's doing and then potentially choose one that is good enough and move on.

## Raw output

The model's output for each question whose chunks changed, special tokens included, as logged. The other eight are identical to [run B's raw output](2026-12-07-generation-prompts-occ-rag-0.6b.md#run-b).

<details>
<summary>2: What has she built before?</summary>

<!-- prettier-ignore -->
```
The question asks "What has she built before?" in the context of Marissa (implied by the sources). I need to identify a specific project or entity that Marissa built prior to her current work or general experience described in the sources.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Describes Marissa's preferences (owning products end-to-end, caring about building, finding solutions). No mention of specific projects she built before.
- <|source_id|>2: Describes Marissa's past activities (retail buyer, futebol player, marathon runner, digital nomad). Mentions she built things people want and pieces hold together. No specific project name or timeline is detailed here.
- <|source_id|>3: Discusses Garment Segmentation. Mentions she "built the project's FastAPI + React viewer over a PostgreSQL schema." This is a specific project built by her.
- <|source_id|>4: Discusses Garment Segmentation's technical details (built referential validators). No prior projects mentioned.
- <|source_id|>5: Discusses Garment Segmentation's UI (built a local FastAPI and React viewer). No prior projects mentioned.
- <|source_id|>6: Describes Garment Segmentation's current role (ML and full-stack engineer). No prior projects mentioned.
- <|source_id|>7: Describes Browser Bot (a chatbot). No prior projects mentioned.
- <|source_id|>8: Describes Pixel Pup Garmin Watchface (project owner). No prior projects mentioned.

None of the sources explicitly state "She built X before" or provide a list of projects she built before. While <|source_id|>3 and <|source_id|>5 describe specific projects (Garment Segmentation and a local FastAPI viewer), they do not explicitly state that she built them *before* her current work or general experiences as described in the prompt. The prompt itself implies she built them, but the specific phrasing "What has she built before?" might be interpreted as asking for a specific project mentioned in the context of her work (Garment Segmentation). However, the sources do not contain a sentence like "She built Garment Segmentation before..." or similar. They describe her current work (Garment Segmentation) and her past activities (running a project, building things). The question seems to be asking for a specific project mentioned in the text that she built before her current work or general experiences.

Let's re-read carefully. Is there a specific project mentioned that she built *before* her current work or general experiences? 
<|source_id|>3: "She designed the
```

</details>

<details>
<summary>19: What does she know about testing?</summary>

```
The question asks for specific information regarding what Marissa knows about testing. It requires identifying a source document that mentions Marissa and her knowledge or experiences related to testing.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Discusses Garment Segmentation, mutation testing, and security issues. No mention of Marissa.
- <|source_id|>2: Discusses Browser Bot feasibility tests. No mention of Marissa.
- <|source_id|>3: Discusses Garment Segmentation's test suite setup. No mention of Marissa.
- <|source_id|>4: Discusses Pixel Pup, mentioning Marissa as a designer and developer. It states she "guided, reviewed, and tested along the way" and "developed and provided the art assets." It mentions a "small generative model" and "embedding model" but does not explicitly state what she knows or knows about testing in a general sense, other than her role as a tester.
- <|source_id|>5: Mentions Pixel Pup and Claude. No mention of Marissa's knowledge about testing.<|source_analysis_end|>
<|reasoning_start|>
The sources mention Marissa (<|source_id|>4) and her role as a tester (<|source_id|>4). However, none of the provided sources contain information about what specific knowledge or experience Marissa has regarding testing (e.g., specific methodologies, tools, or insights she possesses). The text focuses on her work with Pixel Pup and Claude, not general knowledge about testing.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

<details>
<summary>21: What was Claude's role for the browser bot?</summary>

```
The question asks for the specific role of 'Claude' in relation to a 'browser bot' project. It requires identifying the relationship between Claude and the project based on the provided text.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 contains the relevant information. It states: "She wrote the code by hand, using Claude as a reviewer and rubber duck that only provided hints when asked." This directly addresses the query about Claude's role.<|source_analysis_end|>
<|reasoning_start|>
The text explicitly links Claude to the project in two ways: first, as a reviewer and rubber duck who provided hints, and second, as a source of code (though the text emphasizes she wrote it by hand). The core answer is that Claude provided the code and served as a reviewer/hint provider.<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
Claude provided the code and served as a reviewer and rubber duck that only provided hints when asked.<|answer_end|>
```

</details>

<details>
<summary>24: Did Claude play a role in the pixel pup project?</summary>

```
The question asks whether Claude played a role in the pixel pup project. It requires verifying the involvement of Claude in this specific project based on the provided text.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 states that "she guided, reviewed, and tested along the way" and that "she developed and provided the art assets" while "Claude to write most of the code". This source explicitly confirms Claude's involvement in writing the code and testing the implementation. <|source_id|>2 mentions that they "carefully reviewed and tested the implementation" but does not mention Claude.<|source_analysis_end|>
<|reasoning_start|>
<|source_id|>1 directly links Claude to the project: he wrote most of the code and guided/revisted the implementation. This confirms that Claude played a role in the pixel pup project.<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
Yes<|answer_end|>
```

</details>

<details>
<summary>27: Did Claude play a role in the garment segmentation project?</summary>

```
The question asks whether Claude played a role in the garment segmentation project. It requires identifying the involvement of a person named 'Claude' (or 'Claude' in a context) in this specific project based on the provided text.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Discusses the garment segmentation project. It states that 'She' was the main author, designed the interface, ran baseline, wrote validators, and built the viewer. It does not mention a person named 'Claude'.
- <|source_id|>2: Lists technologies and methodologies used in the garment segmentation project (e.g., Image segmentation, Alpha matting, FastAPI). It does not mention a person named 'Claude'.<|source_analysis_end|>
<|reasoning_start|>
The provided sources describe the project's activities and the person who led it (referred to as 'She'). However, neither source contains any information about a person named 'Claude' or their involvement in the project. Therefore, the question cannot be answered using the provided context.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

## Observations

Moving on to test the next model to establish baselines. The content changes so far have not seemed to help either models, so I will not commit those changes just to revert since there is already a record of what those changes are in a single commit.
