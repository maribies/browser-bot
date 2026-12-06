# 2026-12-06: Generation test, OCC-RAG-0.6B

The second generative model, after LFM2.5-350M ([prompt variations](2026-12-03-generation-prompts-lfm2.5-350m.md), [content tweaks](2026-12-03-generation-content-lfm2.5-350m.md)). OCC-RAG is trained to answer only from supplied sources and to abstain when they don't support an answer. It writes a query analysis, source analysis, reasoning and a status before the answer.

## Setup

|           |                                                                                                                                                             |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model     | `occ-ai/OCC-RAG-0.6B-ONNX`, revision `1cb962b376d15f0b5266b669932209c2960c6c4d` (repo head, 2026-06-06), `q4f16` (`model_q4f16.onnx`, about 560 MB), WebGPU |
| Licence   | MIT                                                                                                                                                         |
| Library   | `@huggingface/transformers` 4.3.2                                                                                                                           |
| Browser   | Brave 1.100.59 (arm64), Chromium 158.0.8127.92 (same as the LFM2.5-350M tests; an update is pending a relaunch and was not applied)                         |
| Machine   | Same as 2026-12-02                                                                                                                                          |
| Content   | `public/api/bot.json` as of commit `4b15945` (the original content; the 2026-12-03 content tweaks reverted)                                                 |
| Questions | The same 13 questions and chunk ids as the LFM2.5-350M tests                                                                                                |

**Prompt.** No system message, as in the model card's examples. The question is the only user message. The chunks are passed through the chat template's `documents` argument, one document per chunk, in chunk id order:

```ts
const documents = cCopy.map((id) => ({
  text: chunks.find((chunk) => chunk.id === id)?.text ?? "",
}));
generator.tokenizer.apply_chat_template([{ role: "user", content: q }], {
  documents,
  add_generation_prompt: true,
  tokenize: false,
});
```

The template wraps the question in `<|query_start|>…<|query_end|>` and each document as `<|source_start|><|source_id|>N text<|source_end|>`.

**Decoding**, from the model card and the repo's `generation_config.json`:

| Setting          | Value            |
| ---------------- | ---------------- |
| `do_sample`      | `false` (greedy) |
| `max_new_tokens` | `512`            |

**Parsing.** The text-generation pipeline always decodes with `skip_special_tokens: true` ([text-generation.js:186-187](https://github.com/huggingface/transformers.js/blob/028721487d55aac3c7f6bad8d87d1b3511a1027c/packages/transformers/src/pipelines/text-generation.js#L186-L187)), which removes the section tags. The output is collected with a `TextStreamer` (`skip_prompt: true`, `skip_special_tokens: false`) instead, as in the model card's example. The status and answer are taken from `<|status_start|>…<|status_end|>` and `<|answer_start|>…<|answer_end|>`.

## Results

Browser cache cleared before the run, so both loads are cold.

| Step                                | Time        |
| ----------------------------------- | ----------- |
| Encoder cold load                   | ≈ 2,251 ms  |
| Embed 33 chunks                     | ≈ 2,784 ms  |
| Generator cold load (q4f16, WebGPU) | ≈ 10,645 ms |

Answers, verbatim:

| Index | Question                                                    | ms     | Status       | Answer                                                                                                      |
| ----- | ----------------------------------------------------------- | ------ | ------------ | ----------------------------------------------------------------------------------------------------------- |
| 0     | What kind of engineer is she?                               | 5,822  | ANSWERABLE   | full-stack engineer                                                                                         |
| 1     | What does she enjoy doing?                                  | 6,079  | ANSWERABLE   | Finding solutions to ambiguous problems and building something people actually want to use                  |
| 2     | What has she built before?                                  | 14,970 | —            | — (stopped at 512 tokens, in the reasoning)                                                                 |
| 4     | What position did Marissa play in soccer?                   | 3,090  | UNANSWERABLE | Not enough information                                                                                      |
| 5     | Does she know anything about AI?                            | 9,960  | UNANSWERABLE | Not enough information                                                                                      |
| 7     | Does she like to learn?                                     | 5,500  | ANSWERABLE   | Yes                                                                                                         |
| 10    | Did Marissa have a previous career?                         | 5,901  | UNANSWERABLE | Not enough information                                                                                      |
| 19    | What does she know about testing?                           | 5,990  | UNANSWERABLE | Not enough information                                                                                      |
| 21    | What was Claude's role for the browser bot?                 | 3,400  | ANSWERABLE   | Claude was the sole author who summarized and organized documents and research, providing hints when asked. |
| 24    | Did Claude play a role in the pixel pup project?            | 3,266  | ANSWERABLE   | Yes                                                                                                         |
| 27    | Did Claude play a role in the garment segmentation project? | 4,278  | UNANSWERABLE | Not enough information                                                                                      |
| 34    | Did she go to school for engineering or computer science?   | 11,493 | —            | — (stopped at 512 tokens, in the source analysis)                                                           |
| 36    | Does Marissa know Java?                                     | 4,623  | UNANSWERABLE | Not enough information                                                                                      |

Time per question: 3,090–14,970 ms. The first question took 5,822 ms.

#### Evaluating the answers:

- Supported by the text:
  - 0, 1, 7, 24
- Partially supported:
  - none
- Not supported:
  - 21 "Claude was the sole author". Obviously wrong.
- Abstained:
  - 27, 36 Correct abstentions; 36 without "No".
  - 4, 5, 10, 19 Abstained; the answer is in the text. It just seems like it wasn't made obvious to the model.
  - total of 6
- Not answered
  - 2, 34 No answer within 512 tokens.

#### Conclusion

It is encouraging that none of these are partially supported, and just one is wrong. I also like that more output is supplied to give more direction about what to tweak to try to get better answers. For example, even in the first question, while it gets the answer ultimately correct, it shows an analysis of each chunk and shows that some of the analysis is wrong, like in source 3 that states "this is a male engineer". It stands to reason that the content changes that were reverted in the last commit would be a good change here, as it seems very lost without the clear subject. I think the tweaks being made in the last model will continue to help with this one. Plus, it doesn't have the system message that the last model had to provide additional context. It wasn't obvious on the card how to add that, but I think figuring that out would be worthwhile.

I also like the reasoning this model provides, because it could be chosen to be shown to the user, or at least considered as thinking through the full design again.

And there were a couple that ran out of tokens. I can test to try to increase tokens, but I think more realistic will be to allow fewer chunks to pass, at least for the case of the 2nd question that runs out of tokens before it completes its reasoning. As for the school one, it seems to loop a bit. I think there might be other options to explore here, like the commented out `repetition_penalty`, and keep an eye out for this in any other questions in the larger design, as this question likely shouldn't make it to generation.

## Raw output

Verbatim, as logged. Each output starts inside the query analysis, because the template's generation prompt opens it.

<details>
<summary>0: What kind of engineer is she?</summary>

```
The question asks for the specific type or role of the engineer mentioned in the context. It requires identifying a specific description associated with an engineer in the provided text.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: States "She is a full-stack engineer". This directly answers the question regarding the type of engineer she is.
- <|source_id|>2: Mentions "ML and full-stack engineer" in the context of garment segmentation, but does not describe a specific female engineer's role as clearly as <|source_id|>1.
- <|source_id|>3: Describes a "Browser Bot" as "Engineer and product owner". This is a male engineer.
- <|source_id|>4: Describes a "Pixel Pup" as "Project Owner" and "Free and open source". This is a male engineer.<|source_analysis_end|>
<|reasoning_start|>
The question asks "What kind of engineer is she?". <|source_id|>1 explicitly states "She is a full-stack engineer". While other sources mention engineers (male or female) in different contexts, <|source_id|>1 provides a direct answer to the specific query about the engineer's type in the context of the provided text snippets. The most direct answer based on the text "She is a full-stack engineer" is "full-stack engineer".<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
full-stack engineer<|answer_end|>
```

</details>

<details>
<summary>1: What does she enjoy doing?</summary>

```
The question asks for the specific activities or experiences that "she" enjoys doing. The query requires identifying a specific subject (likely the one in <|source_id|>1) and extracting their stated preferences or enjoyment.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Contains a direct statement about what she likes doing. It mentions she "thoroughly enjoys finding solutions to ambiguous problems and building something people actually want to use."
- <|source_id|>2: Discusses her past activities (retail buyer, futebol player, marathon runner, digital nomad) and her current path (business school, design school, consulting, Flexa). While it mentions building things people want, it does not explicitly state what she "thoroughly enjoys" in the same direct manner as <|source_id|>1, though it implies building things people want. However, <|source_id|>1 provides a more explicit statement matching the phrasing "thoroughly enjoys".<|source_analysis_end|>
<|reasoning_start|>
<|source_id|>1 explicitly states: "She thoroughly enjoys finding solutions to ambiguous problems and building something people actually want to use." This directly answers the question regarding what she enjoys doing. <|source_id|>2 provides context on her past and current activities but <|source_id|>1 contains the specific answer to "what does she enjoy doing" in the context of her current state (or general state described). The answer is derived directly from the sentence in <|source_id|>1.<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
Finding solutions to ambiguous problems and building something people actually want to use<|answer_end|>
```

</details>

<details>
<summary>2: What has she built before?</summary>

```
The question asks "What has she built before?". The pronoun "she" implies a female subject mentioned in the context. I need to identify a specific object or entity that "she" has built, and check if there is information about what she built *before* or *before* a specific context mentioned in the sources.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Describes a person's preferences (owning products end-to-end, caring about building, finding solutions). It mentions she builds things people want. No specific object named as something she built *before* is mentioned here.
- <|source_id|>2: Describes a person's background (former retail buyer, futebol player, marathon runner, digital nomad). Mentions she builds things people want. No specific object named as something she built *before* is mentioned here.
- <|source_id|>3: Discusses Garment Segmentation, mentioning someone built a viewer over a schema. No specific object named as something she built *before* is mentioned here.
- <|source_id|>4: Discusses Garment Segmentation, mentioning someone built referential validators. No specific object named as something she built *before* is mentioned here.
- <|source_id|>5: Discusses Garment Segmentation, mentioning someone built a viewer serving originals. No specific object named as something she built *before* is mentioned here.
- <|source_id|>6: Describes Garment Segmentation (September 2026 - present), a ML engineer. No specific object named as something she built *before* is mentioned here.
- <|source_id|>7: Discusses Browser Bot (November 2026 - present), a chatbot. No specific object named as something she built *before* is mentioned here.
- <|source_id|>8: Discusses Pixel Pup Garmin Watchface (June 2026 - present), Project Owner. No specific object named as something she built *before* is mentioned here.

None of the sources explicitly state what specific object or entity "she" built *before* anything. The sources describe her general activities (building things, building systems, building viewers) and her background, but do not provide a specific answer to "What has she built before?" in a way that answers the question directly based on the provided text snippets.<|source_analysis_end|>
<|reasoning_start|>
The question asks for a specific fact: "What has she built before?". While the sources describe her as someone who builds things and has built systems, she has built things, but the specific object or entity she
```

</details>

<details>
<summary>4: What position did Marissa play in soccer?</summary>

```
The question asks for the specific soccer position(s) Marissa played. The key entity is "Marissa" and the required information is her playing position.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 mentions a person named "Marissa" and states she was awarded the designation "Utility Player" for being able to play any position on the field. However, this source does not mention any specific positions (e.g., forward, midfielder, goalkeeper) that she played in. It only describes the nature of her designation.<|source_analysis_end|>
<|reasoning_start|>
The source confirms that Marissa played any position, but it does not provide specific examples or list the positions she played. Therefore, the specific positions she played are not mentioned in the provided text.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

<details>
<summary>5: Does she know anything about AI?</summary>

```
The question asks whether "she" knows anything about AI. The key entity is "she" (likely a female subject mentioned in the context), and the required information is her knowledge or understanding of AI.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Describes a person (referred to as "She") as a "product-minded, AI-tinkering, polyglot builder and lifelong learner." This implies she is knowledgeable about AI (tinkering with it, having a polyglot build, lifelong learner). It does not explicitly state she knows *anything* about AI, but rather describes her capabilities.
- <|source_id|>2: Lists tools and methodologies (AI model research, etc.) but does not mention a specific person or their knowledge.
- <|source_id|>3: Describes a "Browser Bot" and a "small chatbot," but does not mention a person named "she" or her knowledge.
- <|source_id|>4: Describes a "Garment Segmentation" project, but does not mention a person named "she" or her knowledge.
- <|source_id|>5: Describes a "Pixel Pup" and a "Garmin Watchface," but does not mention a person named "she" or her knowledge.

None of the sources explicitly state that "she" knows anything about AI. <|source_id|>1 describes her as an "AI-tinkering" person, which implies knowledge, but the specific question "Does she know anything about AI?" is not directly answered by the text. The text in <|source_id|>1 is a description of her capabilities, not a statement of her knowledge.<|source_analysis_end|>
<|reasoning_start|>
The question presupposes that "she" knows something about AI. While <|source_id|>1 describes her as "AI-tinkering," this is a characteristic of her, not a statement of her knowledge. No other source provides information on her knowledge of AI. Therefore, the specific information required to answer "Does she know anything about AI?" is not present in the provided text.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

<details>
<summary>7: Does she like to learn?</summary>

```
The question asks whether "she" likes to learn. The key entity is "she" (likely a female subject mentioned in the context), and the required information is her attitude or behavior regarding learning.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Describes a person as "a product-minded, AI-tinkering, polyglot builder and lifelong learner." This directly addresses her attitude towards learning (lifelong learner, polyglot, etc.).
- <|source_id|>2: Discusses a "Browser Bot" and a "small chatbot." No mention of a female subject or her attitude towards learning.
- <|source_id|>3: Discusses a "Garment Segmentation" project and a "ML and full-stack engineer." No mention of a female subject or her attitude towards learning.
- <|source_id|>4: Discusses a "Pixel Pup Garmin Watchface" and a "Project Owner." No mention of a female subject or her attitude towards learning.<|source_analysis_end|>
<|reasoning_start|>
<|source_id|>1 explicitly states that the subject is a "lifelong learner" and describes her as a "polyglot builder." These attributes indicate that she is actively engaged in learning and is a lifelong learner. Therefore, the answer to whether she likes to learn is affirmative based on these descriptions.<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
Yes<|answer_end|>
```

</details>

<details>
<summary>10: Did Marissa have a previous career?</summary>

```
The question asks whether Marissa had a previous career. The key entity is 'Marissa' (likely Marissa Mayer based on context clues in the source, though the name isn't explicitly in the text, the source discusses her career path). The required information is whether she had a previous career before this one.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 discusses Marissa's (Marissa Mayer's) career path, listing her as a former retail buyer, futebol player, marathon runner, and digital nomad. It mentions her business school and consulting as teaching her to see a business as a system. It states she builds things people want and builds them so pieces hold together. However, the source does not explicitly state whether she had a previous career or not. It describes her current path (building things, consulting, etc.) but does not confirm or deny her prior career history.<|source_analysis_end|>
<|reasoning_start|>
The source provides a list of her current activities (retail buyer, futebol player, etc.) and her current business model (building things, consulting). While one could infer she has a current career, the source does not explicitly confirm if she had a previous career or not. Without an explicit statement confirming a previous career, the information is insufficient to answer the specific question of whether she had one. The source focuses on her current path, not on her past career status.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

<details>
<summary>19: What does she know about testing?</summary>

```
The question asks for specific information about what a 'she' knows about 'testing'. I need to identify a female subject (or female entity) in the provided sources and determine her knowledge or actions regarding testing.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Discusses Garment Segmentation, mutation testing, neutering, and security tests. No mention of a female subject or her knowledge.
- <|source_id|>2: Discusses Browser Bot, embedding models, and generative models. No mention of a female subject or her knowledge.
- <|source_id|>3: Discusses Garment Segmentation running tests against PostgreSQL. No mention of a female subject or her knowledge.
- <|source_id|>4: Discusses Pixel Pup, Claude, and testing code. No mention of a female subject or her knowledge.
- <|source_id|>5: Discusses Pixel Pup reviewing and testing implementation with Claude and by hand. No mention of a female subject or her knowledge.<|source_analysis_end|>
<|reasoning_start|>
None of the provided sources contain information about a 'she' or what she knows about testing. The sources focus on male subjects (Garment Segmentation, Browser Bot, Pixel Pup) and their actions regarding testing, but do not attribute knowledge or specific details about what a female knows to them. Therefore, the information is missing.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

<details>
<summary>21: What was Claude's role for the browser bot?</summary>

```
The question asks for the specific role of 'Claude' in relation to a 'browser bot'. It requires identifying the function Claude performed based on the provided text.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 contains the relevant information. It states that the browser bot was 'Sole author'. It further details that Claude assisted in 'summarizing and organizing documents and research' and served as a 'rubber duck that only provided hints when asked'.<|source_analysis_end|>
<|reasoning_start|>
By combining the facts from <|source_id|>1: The browser bot was the 'Sole author'. Claude assisted in summarizing and organizing documents/research, and provided hints. Therefore, Claude's role was that of a summarizer and organizer, specifically providing hints.<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
Claude was the sole author who summarized and organized documents and research, providing hints when asked.<|answer_end|>
```

</details>

<details>
<summary>24: Did Claude play a role in the pixel pup project?</summary>

```
The question asks whether Claude played a role in the pixel pup project. It requires verifying the involvement of Claude in the project described in the sources.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 states that "Pixel Pup: Designed and implemented a Garmin watchface with cute pixel dog animations using Claude to write most of the code...". This directly confirms Claude's involvement in writing most of the code. <|source_id|>2 mentions that they "carefully reviewed and tested the implementation with Claude and by hand," reinforcing the involvement.<|source_analysis_end|>
<|reasoning_start|>
<|source_id|>1 explicitly states that Claude was used to write most of the code for the project (Pixel Pup). <|source_id|>2 corroborates this by noting they reviewed and tested the implementation with Claude. Therefore, the answer is affirmative based on these sources.<|reasoning_end|>
<|status_start|>
ANSWERABLE<|status_end|>
<|answer_start|>
Yes<|answer_end|>
```

</details>

<details>
<summary>27: Did Claude play a role in the garment segmentation project?</summary>

```
The question asks whether 'Claude' played a role in the 'garment segmentation project'. It requires identifying a specific person (Claude) and their involvement with the project mentioned in the sources.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Describes the 'garment segmentation' project, listing the main author (implied to be the same person as <|source_id|>2, though <|source_id|>1 doesn't name the person). It states the main author designed the interface, ran baseline, wrote validators, and built the viewer. It does not mention a person named 'Claude'.
- <|source_id|>2: Lists tools and technologies used in the garment segmentation project (Image segmentation, Alpha matting, etc.). It does not mention a person named 'Claude'.<|source_analysis_end|>
<|reasoning_start|>
The sources describe the project's activities and tools but do not contain any information about a person named 'Claude' or their involvement in the project. Therefore, the question cannot be answered using the provided text.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

<details>
<summary>34: Did she go to school for engineering or computer science?</summary>

```
The question asks to identify which of two specific educational paths (engineering or computer science) the subject "she" attended or pursued. The key entity is "she" (implied by the context of the sources), and the required information is the specific field of study she attended.<|query_analysis_end|>
<|source_analysis_start|>
<|source_id|>1 contains biographical details about "she". It mentions:
- She is a former retail buyer, futebol player, marathon runner, and digital nomad.
- Her path wasn't a straight line, and she learned to see a business as a system.
- Design school taught her to start from the person using the thing.
- Consulting let her practice both (business and design).
- Building payments at Flexa sharpened the systems side.

The source mentions "Design school" and "Business school" (implied by "Business school and buying taught her to see a business as a system"). It does not explicitly state "she went to school for engineering" or "she went to school for computer science". It mentions "Design school" and "Business school". While "Design school" is a school for design, the text does not explicitly confirm she attended "engineering" or "computer science" as the specific paths she went to. It mentions "Business school" and "Design school". It does not explicitly state "she went to school for engineering" or "she went to school for computer science". The text describes her path as not being a straight line and mentioning "Design school" and "Business school". It does not explicitly confirm the specific fields of engineering or computer science she attended.

However, looking closely at the text: "Business school and buying taught her to see a business as a system. Design school taught her to start from the person using the thing. Consulting let her practice both, and building payments at Flexa sharpened the systems side." It mentions "Design school" and "Business school". It does not explicitly state "she went to school for engineering" or "she went to school for computer science". The text describes her path as not being a straight line and mentioning "Design school" and "Business school". It does not explicitly confirm the specific fields of engineering or computer science she attended.

Wait, let's re-read carefully. "Business school and buying taught her to see a business as a system. Design school taught her to start from the person using the thing. Consulting let her practice both...". It mentions "Design school" and "Business school". It does not explicitly state "she went to
```

</details>

<details>
<summary>36: Does Marissa know Java?</summary>

```
The question asks whether a specific entity named "Marissa" knows "Java". This requires finding information linking Marissa to Java knowledge or ability within the provided sources.<|query_analysis_end|>
<|source_analysis_start|>
- <|source_id|>1: Lists technologies and tools used in garment segmentation (e.g., Image segmentation, Alpha matting, AI models, etc.). It does not mention Marissa or Java.
- <|source_id|>2: Lists tools and processes (e.g., Claude, Monkey C, Pixel art). It does not mention Marissa or Java.
- <|source_id|>3: Lists technologies and tools for browser bots (e.g., TypeScript, React, Transformers.js). It does not mention Marissa or Java.

None of the provided sources contain the name "Marissa" or any information regarding her knowledge of Java.<|source_analysis_end|>
<|reasoning_start|>
The query requires specific information about Marissa's knowledge of Java. The provided sources discuss garment segmentation, pixel art, and browser bot technologies, but do not mention Marissa or Java. Therefore, the information required to answer the question is absent from the context.<|reasoning_end|>
<|status_start|>
UNANSWERABLE<|status_end|>
<|answer_start|>
Not enough information<|answer_end|>
```

</details>

## Observations

For the next rounds of tests, in no particular order:

- Add back the changes to the `bot.json` content
- Add in the system content
- Increase the token allowance
- Try setting `repetition_penalty`

The plan will be to test each piece and then try combining all or the most promising. I'm feeling really optimistic about this one and after the tweaks, next steps will probably be more apparent, but it might be a good time to take a step back and review the design as a whole.
