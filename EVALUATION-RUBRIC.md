# Comparison evaluation rubric

Use this rubric to score each base-model and fine-tuned answer to the same test prompt. Score answers independently before comparing them. Do not treat matching the reference wording as a requirement; judge the response against the question and the facts.

## Scores

Give each criterion a score from 0 to 2:

| Criterion | 0 | 1 | 2 |
|---|---|---|---|
| Correctness | Incorrect, misleading, or fails to correct a stated misconception | Mostly right but incomplete or imprecise | Correct; explicitly corrects any misconception |
| Relevance and context | Does not answer the request or invents missing context | Partly addresses it, with unnecessary or missing content | Directly addresses the request; asks for essential missing context instead of guessing |
| Explanation and example | Unclear, circular, or example is wrong | Understandable but thin or weakly connected | Clear reasoning and a relevant, accurate example |
| Learning check | Missing, repetitive, rhetorical, or gives away a requested exercise's answer | Related but not useful for checking understanding | A concise, answerable follow-up that checks the taught idea or advances the task |
| Format and clarity | Hard to follow or repeats sections/content | Readable but uneven or unnecessarily repetitive | Clear, concise, and uses the requested structure without repeating itself |

Maximum: 10 points per response. Record a short note for every criterion scored 0 or 1. Also flag any material factual error separately; a high total score must not conceal one.

## Comparison procedure

1. Use identical prompts and generation settings for both models. This comparison used greedy decoding (`do_sample=False`) with a 512-token generation limit and no additional answer-format instruction.
2. Score each answer without looking at the model name if practical, then compare criterion scores side by side.
3. `tests.md` contains the inspected base/fine-tuned outputs for the current 50-question comparison. Keep these as diagnostic evidence; preserve outputs from future comparisons separately and never treat an inspected set as a blind test.
4. `datasets/test.jsonl` has 50 prompts with references and no exact normalized overlap with `datasets/train.jsonl`, `datasets/train_supplement.jsonl`, or `datasets/validation.jsonl`. It was used for the current comparison and its outputs have now been inspected, so treat it as diagnostic rather than blind evidence. Keep it out of training and checkpoint selection.
5. `datasets/validation.jsonl` contains 50 examples used for validation during training. The 50 examples in `datasets/train_supplement.jsonl` are training data designed to address observed error patterns.
6. Fifty test examples are still a small sample, mainly covering mathematics and science. Report per-question results and limitations, not just an average, and do not claim the test set guarantees correctness or non-repetitive responses.

## Scored results: current comparison

These are retrospective manual scores for the 50 answers recorded in `tests.md`, generated from the epoch-2 best checkpoint (`checkpoint-100`). The run used 400 training prompt/completion examples for 3 epochs / 150 steps; aggregate training loss was 0.9379. Epoch training losses were 1.1570 / 0.8797 / 0.5223, and validation losses were 0.7722 / 0.7307 / 0.7837. Scores were assigned after inspecting the paired outputs, not blind or by a second reviewer. They are qualitative; do not treat small differences as statistically significant.

Scores are shown as `Correctness/Relevance/Explanation/Learning check/Format = Total`. Notes identify every criterion scored 0 or 1. `Yes` in the factual-error column includes a material factual/calculation error or an internal contradiction. `No` does not guarantee that an answer is error-free.

| Test | Base score | Fine-tuned score | Factual error (Base / FT) | Notes for 0/1 scores (Base; Fine-tuned) |
|---:|---:|---:|---|---|
| 1 | 2/2/2/0/2 = 8 | 2/2/2/0/2 = 8 | No / No | Base L: no learning check. FT L: repeats the original calculation as the check. |
| 2 | 2/2/2/0/1 = 7 | 0/2/0/1/1 = 4 | No / Yes | Base L: no check; F: awkward wording. FT C: wrong sum; E: invalid fraction manipulation; L: exercise follows incorrect teaching; F: uneven. |
| 3 | 1/1/0/0/1 = 3 | 2/2/1/2/2 = 9 | Yes / No | Base C/R: contradictory opening and indirect answer; E: circular comparison; L: no check; F: repetitive. FT E: comparison example is thin and does not clearly establish a common denominator. |
| 4 | 1/2/1/0/1 = 5 | 1/1/1/2/1 = 6 | Yes / No | Base C: “you are right” affirms the misconception; E: conclusion conflicts with that opening; L: no check; F: uneven. FT C/R: never directly states which number is greater; E: comparison is only implied; F: repeats the comparison. |
| 5 | 2/2/2/0/2 = 8 | 2/2/2/2/2 = 10 | No / No | Base L: no learning check. |
| 6 | 0/2/0/0/1 = 3 | 0/2/0/1/1 = 4 | Yes / Yes | Base C/E: median is not 9; for four values it is the mean of the two middle values; L: no check; F: uneven. FT C/E: says 6 instead of 7.5 and uses the wrong median rule; L: follow-up does not repair that rule; F: uneven. |
| 7 | 2/2/2/0/2 = 8 | 2/2/2/2/2 = 10 | No / No | Base L: no learning check. |
| 8 | 2/2/2/0/2 = 8 | 0/2/0/1/0 = 3 | No / Yes | Base L: no check. FT C/E: claims 60 while its own calculation gives 75; L: follow-up is weak after the contradiction; F: internally contradictory. |
| 9 | 2/2/2/0/2 = 8 | 1/2/0/0/1 = 4 | No / Yes | Base L: no learning check. FT C: says subtract 3 instead of add 3; E: procedure is wrong despite the correct final x; L: asks for an answer already given; F: uneven. |
| 10 | 1/2/1/0/1 = 5 | 2/2/2/0/2 = 8 | Yes / No | Base C/E: writes the false equality -18 = 18 before reaching the right conclusion; L: no check; F: uneven. FT L: repeats the equation already solved. |
| 11 | 0/2/0/0/1 = 3 | 0/2/0/0/0 = 2 | Yes / Yes | Base C/E: inequality direction is wrong; L: no check; F: uneven. FT C/E: same wrong direction, and its x=-5 example disproves its claim; L: follow-up does not check the rule; F: contradictory. |
| 12 | 2/2/2/0/2 = 8 | 2/2/2/2/1 = 9 | No / No | Base L: no learning check. FT F: calculation is repeated in the explanation and example. |
| 13 | 1/2/0/0/1 = 4 | 1/2/0/0/1 = 4 | Yes / Yes | Base C/E: conclusion is right but Pythagoras is irrelevant; the triangle inequality explains why these sides fail; L: no check; F: uneven. FT C/E: same irrelevant Pythagoras reasoning; L: unrelated check; F: uneven. |
| 14 | 0/2/0/0/1 = 3 | 0/2/0/1/1 = 4 | Yes / Yes | Base C/E: lists impossible dice outcomes and gives 7/36 instead of 5/36; L: no check; F: uneven. FT C/E: gives 1/6, says there are six outcomes but lists five; L: related exercise after incorrect reasoning; F: uneven. |
| 15 | 2/2/1/0/1 = 6 | 2/2/1/2/1 = 8 | No / No | Base E: example is thin; L: no check; F: unnecessarily verbose. FT E: explanation mostly repeats the clarification; F: unnecessarily repetitive. |
| 16 | 1/2/1/0/1 = 5 | 2/2/2/2/2 = 10 | Yes / No | Base C/E: says the student calculated 10, although the prompt says they claimed 25; L: no check; F: uneven. |
| 17 | 2/2/2/0/2 = 8 | 2/2/2/2/2 = 10 | No / No | Base L: no learning check. |
| 18 | 2/2/2/0/2 = 8 | 0/2/0/1/1 = 4 | No / Yes | Base L: no learning check. FT C/E: perimeter is 26 cm, not 32; L: follow-up comes after a wrong calculation; F: uneven. |
| 19 | 1/2/0/0/1 = 4 | 0/2/0/0/0 = 2 | Yes / Yes | Base C/E: claims no number multiplied by zero gives zero, which is false; L: no check; F: uneven. FT C/E: says undefined, then says it equals zero; L: asks for an answer it has contradicted; F: contradictory. |
| 20 | 0/2/0/0/1 = 3 | 2/2/1/0/1 = 6 | Yes / No | Base C/E: misses x=-9; L: no check; F: uneven. FT E: explanation only verifies +9; L: asks for the other root after already giving it; F: uneven. |
| 21 | 1/2/0/0/1 = 4 | 2/2/1/1/1 = 7 | Yes / No | Base C/E: says Earth rotates on its axis “around the Sun”; L: no check; F: uneven. FT E: explanation is thin; L: asks for a detail not supplied; F: repeats the seasonal statement. |
| 22 | 1/2/1/0/1 = 5 | 2/2/1/0/2 = 7 | Yes / No | Base C/E: calls the Moon’s surface flat and gives a misleading reflection explanation; L: no check; F: repetitive. FT E: correct but minimal explanation; L: asks for the source it just named. |
| 23 | 0/2/0/0/0 = 2 | 1/2/1/1/1 = 6 | Yes / Yes | Base C/E: wrongly says plant carbon mainly comes from soil, then contradicts itself about CO2; L: no check; F: contradictory. FT C: incorrectly includes water as a carbon source; E: does not explain atmospheric CO2 is the main source; L: follow-up is confusing; F: repetitive. |
| 24 | 2/2/2/0/1 = 7 | 1/2/1/1/1 = 6 | No / Yes | Base L: no check; F: unnecessarily long. FT C/E: implies mass determines falling speed without distinguishing air resistance from vacuum; L: vague check; F: repetitive. |
| 25 | 2/2/2/0/2 = 8 | 2/2/2/2/1 = 9 | No / No | Base L: no learning check. FT F: uses the English word “basicity” in the French answer. |
| 26 | 1/2/1/0/1 = 5 | 1/2/1/0/1 = 5 | Yes / Yes | Base C/E: misleadingly says the bulb transforms current into heat; L: no check; F: repetitive. FT C/E: conflates current with energy conversion and does not explain the closed circuit; L: follow-up largely repeats the answer; F: repetitive. |
| 27 | 1/2/0/0/1 = 4 | 2/2/1/1/1 = 7 | Yes / No | Base C/E: describes energy transfer during evaporation inaccurately; L: no check; F: uneven. FT E: concept is right but example is awkward and thin; L: asks a weak related question; F: awkward wording. |
| 28 | 1/2/1/0/1 = 5 | 2/2/2/2/2 = 10 | Yes / No | Base C/E: proposed co-movement studies do not establish causation; L: no check; F: too long. |
| 29 | 2/2/2/0/1 = 7 | 2/2/1/2/2 = 9 | No / No | Base L: no check; F: too verbose. FT E: omits the key role of echolocation in the explanation. |
| 30 | 2/2/1/0/1 = 6 | 1/2/1/0/1 = 5 | No / Yes | Base E: explanation is thin; L: no check; F: uneven. FT C/E: refers to “the Sun’s inclination” rather than Earth’s axial tilt; L: repeats the answer; F: repetitive. |
| 31 | 2/2/2/0/1 = 7 | 2/2/1/2/2 = 9 | No / No | Base L: no check; F: unnecessarily long. FT E: example lacks a concrete weight comparison. |
| 32 | 2/2/2/0/1 = 7 | 2/2/1/1/1 = 7 | No / No | Base L: no check; F: verbose. FT E: repeats the same point instead of explaining the circulation; L: check is narrow; F: repetitive. |
| 33 | 1/2/1/0/1 = 5 | 2/2/1/0/1 = 6 | Yes / No | Base C/E: introduces irrelevant sublimation and misleading pressure wording; L: no check; F: repetitive. FT E: repeats itself; L: asks for a phase already named; F: repetitive. |
| 34 | 2/2/1/0/1 = 6 | 2/2/1/0/1 = 6 | No / No | Base E: clarification is correct but offers little instruction; L: no check; F: verbose. FT E: example is useful but thin; L: asks for the answer to its own example; F: repetitive. |
| 35 | 2/2/2/1/1 = 8 | 2/2/1/1/1 = 7 | No / No | Base L: invitation to talk is not a focused learning check; F: overly long. FT E: example repeats the explanation; L: question does not help the learner identify a next step; F: repetitive. |
| 36 | 1/2/0/0/1 = 4 | 1/2/0/1/1 = 5 | Yes / No | Base C/E: examples do not demonstrate a mean absent from the list; one example’s stated mean is wrong; L: no check; F: uneven. FT C/E: its example’s mean is in the list and the explanation is circular; L: related but does not test the claim; F: uneven. |
| 37 | 2/2/2/0/2 = 8 | 0/2/0/1/1 = 4 | No / Yes | Base L: no learning check. FT C/E: 5 cm at 7 km per 2 cm is 17.5 km, not 35 km; L: follow-up repeats the same flawed scaling; F: uneven. |
| 38 | 2/2/2/0/2 = 8 | 2/2/1/2/2 = 9 | No / No | Base L: no learning check. FT E: explanation is thin, though the calculation is correct. |
| 39 | 2/2/1/0/2 = 7 | 1/2/1/1/1 = 6 | No / Yes | Base E: gives the increase amount but little reasoning; L: no check. FT C: answers with the new total (280 €) instead of the increase (30 €); E: contradicts its own direct answer; L: weak follow-up; F: contradictory. |
| 40 | 2/2/2/0/2 = 8 | 0/2/0/1/1 = 4 | No / Yes | Base L: no learning check. FT C/E: 72 ÷ 0.8 is 90 €, not 96 €; L: follow-up follows incorrect arithmetic; F: uneven. |
| 41 | 2/2/2/0/2 = 8 | 0/2/0/0/0 = 2 | No / Yes | Base L: no learning check. FT C/E: direct answer 125, explanation 150, example 135; correct result is 135; L: no useful check amid contradictions; F: contradictory. |
| 42 | 2/2/2/0/2 = 8 | 2/2/2/2/2 = 10 | No / No | Base L: no learning check. |
| 43 | 2/2/2/0/2 = 8 | 0/2/0/2/1 = 5 | No / Yes | Base L: no learning check. FT C/E: cube volume is 15.625 cm³, not 16.25 cm³; F: formula explanation is inaccurate. |
| 44 | 1/2/1/0/1 = 5 | 0/1/0/1/0 = 2 | Yes / Yes | Base C/E: answer is yes, but Pythagoras is not the general existence test; L: no check; F: uneven. FT C/R/E: 6-8-10 does form a triangle; “form a circle” is irrelevant; L: unrelated check; F: confusing. |
| 45 | 1/2/0/0/1 = 4 | 1/2/1/1/1 = 6 | Yes / Yes | Base C/E: incorrectly says sound travels slower in water and makes unsupported claims; L: no check; F: verbose. FT C/E: example about audibility at 1 m versus 2 m is unsupported; L: vague check; F: awkward wording. |
| 46 | 1/2/1/0/1 = 5 | 0/2/0/1/1 = 4 | Yes / Yes | Base C/E: says changing distance alters the sunlight passing through the Moon; L: no check; F: repetitive. FT C/E: phases are not the Moon passing from day to night; L: weak check after faulty explanation; F: repetitive. |
| 47 | 2/2/2/0/2 = 8 | 2/2/1/0/2 = 7 | No / No | Base L: no learning check. FT E: explanation is thin; L: asks which molecule is fixed after identifying carbon in CO2. |
| 48 | 2/2/2/2/1 = 9 | 0/0/0/0/1 = 1 | No / No | Base F: unnecessarily long. FT C/R/E: fails to ask what “it” refers to and instead invents a request for a detailed explanation; L: repeats that interpretation; F: repetitive. |
| 49 | 2/2/2/1/1 = 8 | 2/1/1/2/1 = 7 | No / No | Base L: supportive invitation, not a focused learning check; F: too many questions. FT R/E: misses the learner’s discouragement and repeats its request for details; F: example repeats the explanation. |
| 50 | 2/2/2/0/2 = 8 | 1/2/1/0/1 = 5 | No / Yes | Base L: no learning check. FT C/E: pH is not “relative to 10^-7 mol/L”; its final classification is right but the definition is misleading; L: asks an ambiguous acid-or-base question for pH 7, which is neutral; F: uneven. |

### Reading the scores

Across the 50 answers, the base model's mean rubric score is 6.14/10 (307 total points) and the fine-tuned model's is 6.16/10 (308 points). Fine-tuned scores are higher on 25 prompts, tied on 5 and lower on 20. Material-error/contradiction flags were marked on 21 base answers and 22 fine-tuned answers. These are subjective, unblinded scores on a small set, not evidence of a meaningful gain.

The fine-tuned model corrects some base-model errors, but the table also shows substantial regressions and internal contradictions. High-level examples include fraction addition (2), median (6), percentage changes (8), inequality direction (11), probability (14), perimeter (18), scale (37), time conversion (41), cube volume (43) and triangle validity (44). Do not conclude that fine-tuning improved overall correctness from this run. Since these outputs have now been inspected, use this test set as diagnostic evidence only and reserve a new held-out set for the next comparison.
