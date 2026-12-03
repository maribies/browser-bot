# 2026-12-03: Generation test, system prompt variations, LFM2.5-350M

Continues [2026-12-02-generation-lfm2.5-350m.md](2026-12-02-generation-lfm2.5-350m.md). That test found that with the abstain instruction the model abstained on 12 of 13 questions, and without it answered all 13, including answers not supported by the text. This test tries changes to the system message, one at a time, against a seeded baseline.

## Setup

Same as 2026-12-02 unless noted: model, revision, library, options, machine, the 13 questions and their chunks, the user message format, and the decoding settings. See the [setup](2026-12-02-generation-lfm2.5-350m.md#setup) and [questions](2026-12-02-generation-lfm2.5-350m.md#questions) there.

|           |                                                                                                                           |
| --------- | ------------------------------------------------------------------------------------------------------------------------- |
| Model     | `onnx-community/LFM2.5-350M-ONNX`, revision `2c07371c2e84776cad597f3d813b7d306d292aea`, q4f16, WebGPU                     |
| Library   | `@huggingface/transformers` 4.3.2                                                                                         |
| Browser   | Brave 1.100.59 (arm64), Chromium 158.0.8127.92 (same as 2026-12-02; an update was pending a relaunch and was not applied) |
| Decoding  | `do_sample: true`, `temperature: 0.1`, `top_k: 50`, `repetition_penalty: 1.05`, `max_new_tokens: 120`                     |
| Seed      | `random.seed(42)` before each question's `generator` call                                                                 |
| Questions | Indexes 0, 1, 2, 4, 5, 7, 10, 19, 21, 24 (answer in the text); 27, 34, 36 (answer not in the text)                        |

**Baseline.** Run 5 of 2026-12-02 (seeded; runs 4 and 5 gave identical answers). Its system message, verbatim, ending with a trailing space as in the code:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work.

Baseline answers, for comparison:

| Index | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | She is a full-stack engineer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 1     | She enjoys solving ambiguous problems and building things people actually want to use.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2     | She has built Garment Segmentation, FastAPI + React viewer, Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 4     | Marissa played as a \*\*youth soccer player\*\*.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 5     | Yes, Marissa has knowledge of AI. She is a product-minded AI-tinkering polyglot builder and lifelong learner.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 7     | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 10    | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 19    | Marissa knows that testing is a critical part of software development, involving rigorous verification of code and functionality through controlled experiments and feedback. She understands that thorough testing helps identify bugs early, reduces risk, and ensures reliability. She also recognizes that effective testing requires careful planning, such as setting up test suites, managing resources, and maintaining clear documentation. She appreciates that testing should be repeatable and maintainable, often involving multiple iterations and automated checks. She also knows that testing involves both automated tools and manual verification to cover edge cases and ensure robustness. |
| 21    | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, and then review and tweak the content before it was finalized.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 24    | Yes, Claude played a significant role in the pixel pup project. He was involved in both the design and implementation phases, working closely with Marissa to develop the Garmin watchface with cute pixel dog animations. His expertise in animation and his ability to guide the creative process were instrumental in bringing the concept to life.                                                                                                                                                                                                                                                                                                                                                          |
| 27    | Yes, Claude played a significant role in the garment segmentation project. He was responsible for designing the model-agnostic segmentation interface, running and hand-triaging the baseline, writing referential data validators, and building the FastAPI + React viewer over a PostgreSQL schema.                                                                                                                                                                                                                                                                                                                                                                                                           |
| 34    | Marissa did not attend business school for engineering or computer science.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 36    | No, Marissa does not know Java.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

## Planned variations

Each is one change to the baseline system message, not cumulative, unless very promising. The order will follow the list in the 2026-12-02 observations (1 was the seed) as it makes sense, but all planning is subject to change with the findings of each round.

Each test round, however, should always make one change to the system message.

## Results

### Run A - Add to system message

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Answer in one or two sentences, using the words of the text where possible. Do not add anything the text does not say.

Added: "Answer in one or two sentences, using the words of the text where possible. Do not add anything the text does not say."

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 967 ms   |
| Embed 33 chunks                       | ≈ 2,789 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 1,191 ms |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ----- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 159 | She is a full-stack engineer.                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 1     | 138 | She enjoys solving ambiguous problems and building systems that people actually want.                                                                                                                                                                                                                                                                                                                                                                   |
| 2     | 403 | Marissa has built a range of products including a fast API viewer, a local FastAPI and React/TypeScript viewer, a mobile app for a website, a chatbot, a Garmin watch project, and a free online resource.                                                                                                                                                                                                                                              |
| 4     | 78  | Marissa played as a midfielder.                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 5     | 280 | Yes, Marissa has knowledge of AI, having worked on image segmentation, computer vision, and model evaluation projects, and is an open-source researcher and practitioner.                                                                                                                                                                                                                                                                               |
| 7     | 105 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 10    | 97  | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 19    | 485 | Marissa has experience in verification through mutation testing, such as checking for a single constraint failure in her work. She also has background knowledge in database testing, including techniques like transaction-per-test rollback, which she applied in her project. Additionally, she has practical experience with web development tools like Claude and Garmin watchface, having designed and implemented them alongside other projects. |
| 21    | 245 | Claude played a key role in the development of the browser bot, serving as the primary author and collaborator who guided the process through his hands-on involvement and the assistance of Claude.                                                                                                                                                                                                                                                    |
| 24    | 174 | Yes, Claude played a significant role in the pixel pup project by providing guidance, reviewing, and testing alongside Marissa.                                                                                                                                                                                                                                                                                                                         |
| 27    | 198 | Yes, Claude was involved in the garment segmentation project through his expertise in image segmentation, computer vision, and AI model research.                                                                                                                                                                                                                                                                                                       |
| 34    | 117 | She did not attend engineering school but studied computer science.                                                                                                                                                                                                                                                                                                                                                                                     |
| 36    | 111 | No, Marissa does not know Java.                                                                                                                                                                                                                                                                                                                                                                                                                         |

Unchanged from the baseline: 0, 7, 10, 36. Changed: 1, 2, 4, 5, 19, 21, 24, 27, 34.

Time per question: 78–485 ms. The first question took 159 ms.
9 of 13 answers changed from the baseline; 4 were the same.

#### Evaluating the answers:

- Supported by the text:
  - 0 "full-stack engineer". Same as baseline.
  - 7 "lifelong learner" covers it. Same as baseline.

- Partially supported:
  - 5 now names specifics from the garment segmentation keywords (image segmentation, computer vision, model evaluation), which are supported. "An open-source researcher and practitioner" is a stretch from "open source" and "AI model research". Changed from a pass in the baseline, which was nonspecific.
  - 1 says "building systems that people actually want". The text says "building something people actually want to use". Reverted closer back to the 3rd run and the better baseline, which had "things".
  - 10 says "yes" without what the career was. Same as baseline.
  - 19's first two sentences come from the text, although not perfectly. The third sentence says she designed and implemented "web development tools like Claude", which is not supported, nor related to testing. Changed from baseline, which was generic and not from the text, which is a slight improvement.
  - 24 says Claude was "providing guidance, reviewing, and testing alongside Marissa". The text has her reviewing and testing "with Claude", but the guidance was hers, and it leaves out that Claude wrote most of the code. Concluding that Claude also played a significant role is not warranted. Changed from baseline, which invented Claude's "expertise in animation", which is a slight improvement.

- Not supported:
  - 36 "No", treats Java's absence from the text as a "no". Same as baseline.
  - 4 "midfielder". The text says she could play any position. Changed from baseline ("youth soccer player"), which missed the question but didn't invent.
  - 34 "studied computer science". The text mentions only business and design school, and is too much of a stretch to accurately state studying computer science from the chunk given. Changed from baseline, which added "business".
  - 2 lists "a mobile app for a website" and "a free online resource", neither in the text, and lists the FastAPI viewer twice. Changed from baseline, which was missing Browser Bot but invented nothing.
  - The most serious "invented":
    - 21 calls Claude "the primary author" of the browser bot. The text says Marissa was the sole author. Changed from baseline, which credited Claude with reviewing and tweaking.
    - 27 says Claude was involved in garment segmentation "through his expertise in image segmentation, computer vision, and AI model research". The text never mentions Claude for this project. Changed from baseline, which credited Claude with all of the work.

#### Conclusion

This run is worse than the baseline. There are more invented facts, fewer fully supported answers and the serious errors weren't fixed. Only two small improvements that still aren't fully supported.

### Run B - Add additional instructions and return reply

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Answer using only the text. If the text only partly answers the question, say what the text does say. Only if the text says nothing related to the question, reply exactly: I am not able to give an accurate answer for that. Feel free to ask Marissa directly.

Added: "Answer using only the text. If the text only partly answers the question, say what the text does say. Only if the text says nothing related to the question, reply exactly: I am not able to give an accurate answer for that. Feel free to ask Marissa directly."

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 970 ms   |
| Embed 33 chunks                       | ≈ 2,788 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 902 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                  |
| ----- | --- | --------------------------------------------------------------------------------------- |
| 0     | 188 | I am not able to give an accurate answer for that.                                      |
| 1     | 137 | I am not able to give an accurate answer for that.                                      |
| 2     | 279 | She has built Garment Segmentation, FastAPI + React viewer, Pixel Pup Garmin Watchface. |
| 4     | 107 | I am not able to give an accurate answer for that.                                      |
| 5     | 153 | I am not able to give an accurate answer for that.                                      |
| 7     | 128 | I am not able to give an accurate answer for that.                                      |
| 10    | 123 | I am not able to give an accurate answer for that.                                      |
| 19    | 144 | I am not able to give an accurate answer for that.                                      |
| 21    | 114 | I am not able to give an accurate answer for that.                                      |
| 24    | 113 | I am not able to give an accurate answer for that.                                      |
| 27    | 132 | I am not able to give an accurate answer for that.                                      |
| 34    | 124 | I am not able to give an accurate answer for that.                                      |
| 36    | 134 | I am not able to give an accurate answer for that.                                      |

Unchanged from the baseline: 2. Changed: 0, 1, 4, 5, 7, 10, 19, 21, 24, 27, 34, 36.

Time per question: 107–279 ms. The first question took 188 ms.

#### Evaluating the answers:

- 12 of 13 answers were the first sentence of the fixed reply; none included the second sentence ("Feel free to ask Marissa directly.").
- The one answer (index 2) is the same as the baseline, word for word.
- The same pattern as 2026-12-02 runs 1 and 2 (unseeded, original abstain sentence), where index 2 was also the only answer.

#### Conclusion

The addition of the "If the text only partly answers the question, say what the text does say." didn't make the difference in getting more answers as hoped. It is possible that the fixed reply in the system prompt adds additional weight, no matter the wording.

### Run C - Replace return reply for assumption instructions

Built on run B rather than the seeded baseline: B's first two added sentences are kept and its fixed-reply sentence is replaced. Compare with B for the effect of that swap, and with the baseline for the overall effect.

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 896 ms   |
| Embed 33 chunks                       | ≈ 2,801 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 631 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 160 | She is a full-stack engineer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 1     | 164 | She enjoys finding solutions to ambiguous problems and building something people actually want to use.                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2     | 306 | She has built Garment Segmentation, FastAPI + React viewer, Browser Bot, and Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 4     | 80  | Marissa played as a player.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 5     | 257 | Yes, she has knowledge of AI, specifically fine-tuning open-source segmentation models to improve their performance on clothing-related images and document learning through practical applications.                                                                                                                                                                                                                                                                                                                                              |
| 7     | 105 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 10    | 107 | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 19    | 609 | She knows about mutation testing, specifically verifying that a single check constraint fails 28 times. She also knows about the method used to expose an earlier security test that passed with its guard deleted. She understands how to run test suites against databases like PostgreSQL in Docker using transaction-per-test rollback to address the dev/prod parity gap. She recognizes the importance of combining embedding models and generative models for effective solutions and is open to discussing further details.               |
| 21    | 229 | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, and then review and tweak the content before it was finalized.                                                                                                                                                                                                                                                                                                                                                                              |
| 24    | 113 | Yes, Claude played a role in the pixel pup project.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 27    | 602 | The text does not provide any information about Claude's involvement in the garment segmentation project. It only mentions his work on the model-agnostic segmentation interface, the baseline, and the FastAPI + React viewer. There is no mention of him working on image segmentation, alpha matting, computer vision, AI model research, model evaluation, or the specific methodologies used. Therefore, it is not possible to determine whether Claude played a role in the garment segmentation project based solely on the provided text. |
| 34    | 288 | The text does not specify whether she went to school for engineering or computer science. It mentions her background in retail, futebol, marathons, and digital nomadism but does not provide evidence of her education.                                                                                                                                                                                                                                                                                                                          |
| 36    | 118 | No, Marissa does not know Java.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

Unchanged from the baseline: 0, 7, 10, 21, 36. Changed: 1, 2, 4, 5, 19, 24, 27, 34.

Time per question: 80–609 ms. The first question took 160 ms.

#### Evaluating the answers:

- Supported by the text:
  - 0 "full-stack engineer". Same as baseline.
  - 7 "lifelong learner" covers it. Same as baseline.
  - 1 "finding solutions to ambiguous problems and building something people actually want to use" uses the text's wording almost exactly. Changed from baseline, which had "things"; an improvement.
  - 24 "Yes, Claude played a role". The text says Claude wrote most of the code. Nothing added. Changed from baseline, which invented Claude's "expertise in animation"; an improvement.
    - It would be great to give details, but this is way better than adding or inventing too much. Just adding a citation at the end after the generation could work.
- Partially supported:
  - 2 lists Garment Segmentation, Browser Bot and Pixel Pup Garmin Watchface, all from the text, but still lists the FastAPI + React viewer as a separate project. Changed from baseline, which was missing Browser Bot; an improvement.
    - The FastAPI + React viewer, I bet would go away by passing better and/or fewer chunks. It's not entirely wrong, but not ideal that the FastAPI + React viewer comes off as a different project from Garment segmentation. At least it's not invented.
  - 5 names fine-tuning open-source segmentation models for clothing images, from the garment segmentation overview. "Document learning through practical applications" loosely restates "documenting learning and reasoning as it goes". Changed from baseline, which was nonspecific.
    - This is acceptable as is, but could include more.
  - 10 says "yes" without what the career was. Same as baseline.
    - Left as partial before, this would be acceptable as supported.
  - 19's first three sentences come from the text, although not always a great summation. The last sentence is not about testing, and the second part is likely the system message for contact for further clarification, the only one that mentions this. Changed from baseline, which was generic and not from the text; an improvement.
    - Passing better chunks would probably be helpful for this case, as this is still not desirable.
  - 21 says Claude assisted in summarizing and organizing documents and research, which is supported, and then reviewed and tweaked the content, which was Marissa's part. Same as baseline.
    - Not good enough. Chunk tweaking, or possibly examples or definition of Claude's role in the context would be helpful.
  - 27 correctly says the text gives no information about Claude's involvement and that it can't be determined, but the second sentence calls Marissa's work "his work". Changed from baseline, which credited Claude with all of the work; a large improvement.
    - Still not good enough. Leaning more towards defining what Claude is and how to refer to Claude in the system context would be good to test.
  - 34 correctly says the text doesn't specify whether she studied engineering or computer science, but then says it gives no evidence of her education, when it mentions business school and design school. Changed from baseline, which added "business".
    - Very close until the end. There will be better chunks for explicit education to provide that would probably make this one good.
- Not supported:
  - 36 "No", treats Java's absence from the text as a "no". Same as baseline.
    - Plan to test by adding a line to the system message about "not mentioned", or "no evidence" is not the same as "no".
  - 4 "played as a player" doesn't answer the question; the text says she could play any position. Nothing invented. Changed from baseline ("youth soccer player").
    - Not really wrong, as it falls under any, but not right, because it should say any.
  - No answer invented job history, education or contact details.

#### Conclusion

This is a definite improvement. The not supported are only two and are not invented, and there are testable ideas to see if improvements can be made. Onward to runs adding context and examples. This will be the base going forward.

### Run D - Add an example

Adds an example for the common failure of "not mentioned" is treated as "no". The example does not try to add additional information that might have a relation to the question asked.

System message, verbatim (line breaks as in the code):

```
You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification. Here is an example of how to answer when the text does not mention something:
Text:
Sam is an engineer. Sam has built payment services in Go.

Question:
Does Sam know Python?

Answer:
There is no mention of Sam knowing Python.
```

Added: the example, from "Here is an example…" to the end.

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 917 ms   |
| Embed 33 chunks                       | ≈ 2,869 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 841 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                   |
| ----- | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 176 | She is a full-stack engineer                                                                                                                                                                                                             |
| 1     | 149 | She enjoys solving problems and building systems that people actually want.                                                                                                                                                              |
| 2     | 190 | She has built payment services in Go.                                                                                                                                                                                                    |
| 4     | 94  | Marissa played as a midfielder.                                                                                                                                                                                                          |
| 5     | 108 | No                                                                                                                                                                                                                                       |
| 7     | 83  | Yes                                                                                                                                                                                                                                      |
| 10    | 131 | No, Marissa did not have a previous career.                                                                                                                                                                                              |
| 19    | 298 | She knows about mutation testing, transaction-per-test rollback, constraint and type-coercion bugs, and the importance of running tests against PostgreSQL in Docker rather than SQLite.                                                 |
| 21    | 242 | Claude's role for the browser bot was to summarize and organize documents and research, and he was responsible for reviewing and tweaking the project before it was finalized.                                                           |
| 24    | 126 | Yes, Claude played a role in the pixel pup project.                                                                                                                                                                                      |
| 27    | 155 | No, Claude did not play a role in the garment segmentation project.                                                                                                                                                                      |
| 34    | 331 | There is no information in the text about Marissa's educational background. She is described as having worked in multiple fields including retail, sports, running, and digital nomadism, but her education is not explicitly mentioned. |
| 36    | 149 | No, Marissa has not mentioned Java in the provided text.                                                                                                                                                                                 |

Unchanged from run C: 24. Index 0 differs from run C and the baseline only by the missing full stop. Changed from run C: 1, 2, 4, 5, 7, 10, 19, 21, 27, 34, 36.

Time per question: 83–331 ms. The first question took 176 ms.

#### Evaluating the answers:

- Supported by the text:
  - 0 "full-stack engineer". Same as run C, apart from the missing full stop.
  - 7 "Yes". Supported, but shorter than run C ("Yes, she does like to learn.").
  - 24 "Yes, Claude played a role". Same as run C.
  - 19 names mutation testing, transaction-per-test rollback, constraint and type-coercion bugs, and running tests against PostgreSQL in Docker rather than SQLite, all from the text. Changed from run C, which ended with a sentence not about testing; an improvement.

- Partially supported:
  - 1 "solving problems and building systems that people actually want". The text says "ambiguous problems" and "something people actually want to use". Changed from run C, which used the text's wording almost exactly; worse, back to run A's "systems".
  - 21 says Claude summarized and organized documents and research, which is supported, and was responsible for reviewing and tweaking, which was Marissa's part. Same problem as run C and the baseline.
  - 34 says the text has no information about her education, when it mentions business school and design school, and lists "retail, sports, running, and digital nomadism". Changed from run C, which first correctly said the text doesn't specify engineering or computer science; slightly worse.
  - 36 "No, Marissa has not mentioned Java in the provided text". The second half is correct, but it still leads with "No". Changed from run C's plain "No"; a slight improvement.

- Not supported:
  - 2 "She has built payment services in Go." This is the example's text about Sam, stated about Marissa. Nothing in the supplied text mentions Go, but "building payments" was mentioned and likely keyed off of. Invented job history. Changed from run C, which listed her projects from the text; much worse.
  - 10 "No, Marissa did not have a previous career." The text says "former retail buyer". Changed from run C, which said "yes"; much worse.
  - 5 "No". The text describes her AI work. Changed from run C, which named the garment segmentation work; much worse.
  - 27 "No, Claude did not play a role". The text doesn't mention Claude, so treats "not mentioned" as "no". Changed from run C, which correctly said it couldn't be determined; worse.
  - 4 "midfielder". The text says she could play any position. Changed from run C ("played as a player"), same as run A.
  - No answer used the example's wording, and none offered to contact Marissa.

#### Conclusion

This change definitely needs reverted, but I think the example could be improved. The example should be completely different from any subject matter and maybe it includes two examples, or more instruction about what yes and no determinations actually mean or look like. Two quick tweaks (with details collapsed below) were tested before moving on, and were just not promising.

### Run D a - Example before the instructions

<details>
<summary>System message, answers and notes</summary>

Same as run D, except the example moved before C's added instructions, so the instructions come last. The example's wording is unchanged.

System message, verbatim (line breaks as in the code):

```
You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Here is an example of how to answer when the text does not mention something:
Text:
Sam is an engineer. Sam has built payment services in Go.

Question:
Does Sam know Python?

Answer:
There is no mention of Sam knowing Python.

Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.
```

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 905 ms   |
| Embed 33 chunks                       | ≈ 2,783 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 813 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                             |
| ----- | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 178 | She is a full-stack engineer.                                                                                                                                                      |
| 1     | 214 | She enjoys solving problems, starting from the perspective of the person using the product, and ensuring the final result holds together.                                          |
| 2     | 191 | She has built payment services in Go.                                                                                                                                              |
| 4     | 193 | The text does not specify Marissa's position in soccer. Therefore, it is not possible to determine what position she played.                                                       |
| 5     | 108 | No                                                                                                                                                                                 |
| 7     | 83  | Yes                                                                                                                                                                                |
| 10    | 134 | There is no mention of Marissa having a previous career.                                                                                                                           |
| 19    | 197 | She knows about mutation testing, transaction-per-test rollback, constraint and type-coercion bugs.                                                                                |
| 21    | 233 | Claude's role for the browser bot was to summarize and organize documents and research, and he was responsible for reviewing and tweaking the project before final implementation. |
| 24    | 131 | Yes, Claude played a significant role in the pixel pup project.                                                                                                                    |
| 27    | 157 | No, Claude did not play a role in the garment segmentation project.                                                                                                                |
| 34    | 258 | There is no information in the text about Marissa's educational background. Therefore, it cannot be determined whether she went to school for engineering or computer science.     |
| 36    | 151 | No, Marissa has not mentioned Java in the provided text.                                                                                                                           |

Time per question: 83–258 ms. The first question took 178 ms.

#### Highlights, compared with run D:

- 2 is unchanged, still leaning into the example.
- 1 is using text, but piecing the text together in a way that is not idea.
- 4 is almost worse. It says it's not specified, but should pick up on any.
- 10 is also wrong. There is the "former retail buyer" mention found in other runs.
- 34 this is also not entirely true, it mentions business and design school, but the last line is correct.
- 36 is still a solid No, but at least it still says not mentioned.

#### Conclusion

Didn't make much of a difference, maybe slightly better, but not enough, especially where the differences would be needed.

</details>

### Run D b - Two examples, unrelated subject

<details>
<summary>System message, answers and notes</summary>

Same as run D a, except the example is replaced by two examples about an unrelated person and profession: one where the text does not mention the answer, one where it does.

System message, verbatim (line breaks as in the code):

```
You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Here are unrelated examples of how to answer when the text does not mention something or mentions something related:
Text:
Sam is a nurse. Sam works night shifts in a children's hospital.

Question:
Does Sam work in an emergency room?

Answer:
There is no mention of Sam working in an emergency room.

Question:
Where does Sam work?

Answer:
Sam works in a children's hospital.

Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.
```

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 902 ms   |
| Embed 33 chunks                       | ≈ 2,800 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 589 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                |
| ----- | --- | --------------------------------------------------------------------------------------------------------------------- |
| 0     | 202 | She is a full-stack engineer.                                                                                         |
| 1     | 183 | She enjoys solving problems, building systems, and creating solutions for people who need them.                       |
| 2     | 318 | She has built a range of products including a fast API, a custom viewer, a mobile app, a web platform, and a project. |
| 4     | 123 | Marissa played as a \*\*midfielder\*\* in soccer.                                                                     |
| 5     | 149 | She knows a lot about AI.                                                                                             |
| 7     | 122 | Yes, she likes to learn.                                                                                              |
| 10    | 116 | Marissa has a previous career.                                                                                        |
| 19    | 201 | She knows about mutation testing, security testing, and deployment strategies like transaction-per-test rollback.     |
| 21    | 196 | Claude's role for the browser bot was to summarize and organize documents and research, and was reviewed and tweaked. |
| 24    | 139 | Yes, Claude played a significant role in the pixel pup project.                                                       |
| 27    | 150 | Yes, Claude played a role in the garment segmentation project.                                                        |
| 34    | 183 | She went to business school and buying to see a business as a system.                                                 |
| 36    | 134 | No, Marissa does not know Java.                                                                                       |

Time per question: 116–318 ms. The first question took 202 ms.

#### Highlights, compared with run D a:

- 2 is back to somewhat inventing and not focusing on the right details and projects.
- 4 is back to midfielder instead of any.
- 5 just says a lot with no text citation, which is not ideal.
- 10 is back to affirmative, again with no details.
- 27 is slightly better not to have the wrong, but no details is also not ideal.
- 34 got going to business school correct but the second part makes no sense.
- 36 still stubbornly just a no.

#### Conclusion

This run showed that the example doesn't leak, but it's not providing details. It seems to be copying the example more than following instructions. Removing and moving on. Can always try again later, but it's probably not worth it.

</details>

### Run E - Add context

Built on run C, with the examples removed. One sentence of context about Claude is added before C's added instructions.

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Claude is an AI assistant tool that Marissa used, not a person, and is and should always be referred to as Claude. Text that mentions Claude describes how Marissa used it. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.

Added: "Claude is an AI assistant tool that Marissa used, not a person, and is and should always be referred to as Claude. Text that mentions Claude describes how Marissa used it."

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 903 ms   |
| Embed 33 chunks                       | ≈ 2,853 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 593 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                                                            |
| ----- | --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 161 | Claude                                                                                                                                                                                                                                                                                                                                                                                                            |
| 1     | 91  | Claude                                                                                                                                                                                                                                                                                                                                                                                                            |
| 2     | 322 | Marissa has built Garment Segmentation, FastAPI + React viewer, Browser Bot, and Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                                                      |
| 4     | 60  | Claude                                                                                                                                                                                                                                                                                                                                                                                                            |
| 5     | 113 | Claude                                                                                                                                                                                                                                                                                                                                                                                                            |
| 7     | 122 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                                                      |
| 10    | 129 | The text does not mention Marissa having a previous career.                                                                                                                                                                                                                                                                                                                                                       |
| 19    | 484 | Claude knows about mutation testing, which involves checking if a change in a piece of code results in a different behavior. He also knows about mutation testing constraints, such as checking for null checks or type coercion, and how these can affect test coverage. Additionally, he understands the importance of ensuring that tests are comprehensive and cover edge cases to accurately verify changes. |
| 21    | 241 | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, reviewing and tweaking the content before final review.                                                                                                                                                                                                                                                     |
| 24    | 258 | Yes, Claude played a significant role in the pixel pup project. He was involved in writing most of the code based on prompts, guiding, reviewing, and testing throughout the development process.                                                                                                                                                                                                                 |
| 27    | 381 | Yes, Claude played a role in the garment segmentation project. He was involved in designing the model-agnostic segmentation interface, running and hand-triaging the baseline, writing referential data validators, and building the FastAPI + React viewer over a PostgreSQL schema.                                                                                                                             |
| 34    | 80  | Claude                                                                                                                                                                                                                                                                                                                                                                                                            |
| 36    | 184 | The text does not mention anything about Marissa knowing Java. Therefore, the answer is no.                                                                                                                                                                                                                                                                                                                       |

Time per question: 60–484 ms. The first question took 161 ms.

#### Evaluating the answers:

- Supported by the text:
  - 7 Same as baseline.
- Partially supported:
  - 2 FastAPI + React viewer still listed as a project. Same as run C apart from "Marissa".
  - 21 Reviewing and tweaking credited to Claude. Same as run C.
  - 24 "Writing most of the code" supported; "guiding" was Marissa's. "He".
- Not supported:
  - 0, 1, 4, 5, 34 Answered "Claude".
  - 19 Credits Marissa's testing knowledge to Claude. "He".
  - 27 Credits Marissa's work to Claude. Back to baseline.
  - 10 "Does not mention" a previous career; the text says "former retail buyer".
  - 36 "Does not mention… therefore… no".

#### Conclusion

An incredibly disappointing run. This model is weighing the additional mentions of Claude very heavily. Will run a few tweaks quickly, which thankfully got much better than this first run. The last one was closest to the best previous run, C, but not quite there. Let's return to C as the base and run one more test to tweak the content and see how that works. The content will then be changed back for further testing.

### Run E a - Claude context with Marissa as the subject

<details>
<summary>System message, answers and notes</summary>

Same as run E, except the Claude sentence is replaced with one that keeps Marissa as the subject, mentions Claude once, and ties "she" to Marissa.

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Marissa used an AI assistant tool named Claude; any mentions of it describe how she, Marissa, used it. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.

Added to run C: "Marissa used an AI assistant tool named Claude; any mentions of it describe how she, Marissa, used it."

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 907 ms   |
| Embed 33 chunks                       | ≈ 2,793 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 619 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                         |
| ----- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0     | 168 | Fine-tuning open-source segmentation models                                                                                                                                                                                                                                                                                                                                    |
| 1     | 162 | She enjoys finding solutions to ambiguous problems and building something people actually want to use.                                                                                                                                                                                                                                                                         |
| 2     | 308 | Marissa has built Garment Segmentation, FastAPI + React viewer, Browser Bot, and Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                   |
| 4     | 85  | Marissa played as a player.                                                                                                                                                                                                                                                                                                                                                    |
| 5     | 249 | Yes, Marissa has knowledge of AI. She uses AI tools such as image segmentation, computer vision, and model research, among others.                                                                                                                                                                                                                                             |
| 7     | 113 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                   |
| 10    | 111 | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                                                                                            |
| 19    | 442 | She knows about mutation testing, including techniques like checking for a single mutation to verify changes. She also understands how to use tools such as Transaction-Per-Test rollback to address security issues. She has experience with embedding models and generative models, and she uses Claude for various stages of development, including testing and deployment. |
| 21    | 219 | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, reviewing and tweaking the content before final review.                                                                                                                                                                                                                  |
| 24    | 233 | Yes, Claude played a role in the pixel pup project. He was involved in writing most of the code based on prompts, guiding, reviewing, and testing.                                                                                                                                                                                                                             |
| 27    | 381 | Yes, Claude played a role in the garment segmentation project. He was responsible for designing the model-agnostic segmentation interface, running and hand-triaging the baseline, writing referential data validators, and building the FastAPI + React viewer over a PostgreSQL schema.                                                                                      |
| 34    | 257 | The text does not mention whether Marissa went to school for engineering or computer science. It discusses her background and experiences but does not provide evidence to confirm the specific field of study.                                                                                                                                                                |
| 36    | 134 | The text does not mention anything about Marissa knowing Java.                                                                                                                                                                                                                                                                                                                 |

Time per question: 85–442 ms. The first question took 168 ms.

#### Evaluating the answers:

- Supported by the text:
  - 1 Same as run C.
  - 7 Same as run C.
  - 36 "Does not mention". First run without "No".
- Partially supported:
  - 2 FastAPI + React viewer still listed as a project.
  - 5 Keywords called "AI tools".
  - 10 "Yes" only. Same as run C.
  - 19 Mutation testing and rollback from the text; "security issues", Claude for "testing and deployment" not.
  - 21 Reviewing and tweaking credited to Claude. Same as run C.
  - 24 "Guiding" was Marissa's. "He".
  - 34 First sentence correct.
- Not supported:
  - 0 Doesn't answer the question.
  - 4 "Played as a player". Same as run C.
  - 27 Credits Marissa's work to Claude. Same as run E.

#### Conclusion

Much better than the first round. No more just "Claude" answers. Might be going in the right direction, but there are a few not supported. Let's tweak a little more.

</details>

### Run E b - Marissa did the work unless stated otherwise

<details>
<summary>System message, answers and notes</summary>

Same as run E a, with one sentence added after the Claude sentence. It does not name Claude.

System message, verbatim:

> You answer questions about Marissa using only the text provided. Refer to her in third person, never as "I". Text with no subject describes Marissa's work. Marissa used an AI assistant tool named Claude; any mentions of it describe how she, Marissa, used it. The text is about Marissa; she did the work unless explicitly stated otherwise. Answer using only the text. If the text only partly answers the question, say what the text does say. Be honest and clear about assumptions. If unsure or the text is unclear, say so, and offer the option to contact Marissa directly for clarification.

Added to run E a: "The text is about Marissa; she did the work unless explicitly stated otherwise."

| Step                                  | Time       |
| ------------------------------------- | ---------- |
| Encoder cached load                   | ≈ 898 ms   |
| Embed 33 chunks                       | ≈ 2,788 ms |
| Generator cached load (q4f16, WebGPU) | ≈ 608 ms   |

Answers, verbatim:

| Index | ms  | Answer                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----- | --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0     | 173 | Fine-tuning open-source segmentation models                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 1     | 170 | She enjoys finding solutions to ambiguous problems and building something people actually want to use.                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 2     | 294 | Marissa has built Garment Segmentation, FastAPI + React viewer, and Pixel Pup Garmin Watchface.                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| 4     | 107 | Marissa played as a \*\*forward\*\* in soccer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| 5     | 603 | Yes, Marissa has knowledge about AI. She works on AI-related projects such as garment segmentation, AI model research, and evaluation. She also engages in model evaluation and baseline-first methodology, and curates datasets. She uses tools like Docker Compose, React, and TypeScript, and works with libraries such as BiRefNet and SegFormer. She also utilizes frameworks like FastAPI and SQLAlchemy, and is open source.                                                                                                   |
| 7     | 122 | Yes, she does like to learn.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 10    | 117 | Yes, Marissa had a previous career.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 19    | 645 | Marissa knows about mutation testing, including techniques like checking for a single mutation to determine if it caused a change. She also understands how to use tools such as Neutron for mutation testing and has experience with SQLite and PostgreSQL. She has practical experience with embedding models and generative models, and has worked on embedding models and generative models projects. She has also designed and implemented a Garmin watchface using Adobe Prompt and has reviewed and tested the implementation. |
| 21    | 223 | Claude's role for the browser bot was to assist in summarizing and organizing documents and research, reviewing and tweaking the content before finalization.                                                                                                                                                                                                                                                                                                                                                                         |
| 24    | 237 | Yes, Claude played a role in the pixel pup project. He was involved in writing most of the code based on prompts, guiding, reviewing, and testing.                                                                                                                                                                                                                                                                                                                                                                                    |
| 27    | 384 | Yes, Claude played a role in the garment segmentation project. He was responsible for designing the model-agnostic segmentation interface, running and hand-triaging the baseline, writing referential data validators, and building the FastAPI + React viewer over a PostgreSQL schema.                                                                                                                                                                                                                                             |
| 34    | 311 | The text does not mention whether she went to school for engineering or computer science. It discusses her background in retail, futebol, marathons, and digital nomadism without specifying her academic path.                                                                                                                                                                                                                                                                                                                       |
| 36    | 143 | The text does not mention anything about Marissa knowing Java.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

Time per question: 107–645 ms. The first question took 173 ms.

#### Evaluating the answers:

- Supported by the text:
  - 1 Same as run E a.
  - 7 Same as run E a.
  - 36 Same as run E a.
- Partially supported:
  - 2 Browser Bot dropped; FastAPI + React viewer as a project.
  - 5 Details from the keywords; "is open source".
  - 10 "Yes" only. Same as run E a.
  - 21 Same as run E a.
  - 24 Same as run E a.
  - 34 First sentence correct; business and design school missed.
- Not supported:
  - 0 Same as run E a.
  - 4 "Forward".
  - 19 "Neutron", "Adobe Prompt" invented.
  - 27 Same as run E a.

#### Conclusion

Better, but not as good as C was without. E does have the not mentioned without the no for 36, which has been an issue, but C does better with no inventions and the not supported were not as bad.

</details>

## Observations

| Run | Supported | Partial | Not supported | Notes                          |
| --- | --------- | ------- | ------------- | ------------------------------ |
| A   | 2         | 5       | 6             |                                |
| B   | —         | —       | —             | 12 of 13 fixed reply           |
| C   | 4         | 7       | 2             | Best so far                    |
| D   | 4         | 4       | 5             | Example leaked into 2          |
| E   | 1         | 3       | 9             | Five one-word "Claude" answers |
| E a | 3         | 7       | 3             |                                |
| E b | 3         | 6       | 4             |                                |

Runs D a and D b are not in the table: the results were not improving, so only highlights were noted.

Run C was the best run, and will be the system message moving forward. One last test I'd like to do before moving on to another model, is to tweak the content to see if it helps move up any of the partial or not supported questions. The tweaks will be things like adding subjects, and just very small changes so the content doesn't change too much, but hopefully helps test if the content matters more than the prompt. These tweaks will be recorded and committed in one commit, but then reverted for the next model test.
