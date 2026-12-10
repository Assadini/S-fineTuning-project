# French tutor fine-tuning

This project adapts `google/gemma-2-2b-it` to answer educational questions in French. Fine-tuning uses Unsloth, TRL and LoRA in Google Colab.

## Run the notebook

Open `gemma2_2b_it_unsloth_colab_ultimate.ipynb` in Colab, choose a GPU runtime, sign in to Hugging Face, and run the cells in order. Upload `train.jsonl`, `train_supplement.jsonl`, `validation.jsonl` and `test.jsonl` from `datasets/`.

The original 300 conversations are retained and augmented with 50 targeted correction conversations, giving 400 tutor-turn prompt/completion examples. The notebook sets `completion_only_loss=True`, so prompt tokens do not contribute to training loss. It trains for up to three epochs, evaluates after each epoch, uses early stopping, and loads the checkpoint with the lowest validation loss. The base-vs-adapter comparison uses all 50 held-out prompts; the output JSON also records answers from each completed epoch checkpoint for the first 10 prompts. Both models use greedy decoding and the same 512-token generation limit. Results download as `base_vs_finetuned_test_error_correction_results.json`.

The Gemma model is downloaded separately; it is not included here. Accept Google's model terms on Hugging Face before running the notebook. The LoRA adapter and tokenizer are saved to Google Drive. The fresh-runtime reload check has now succeeded after downloading the adapter folder as a ZIP and uploading it to a new Colab runtime, without mounting Drive. The runtime loaded the adapter and tokenizer on the Gemma base model and generated a non-empty answer.

## Data and evaluation

| File | Examples | Use |
|---|---:|---|
| `datasets/train.jsonl` | 300 conversations / 350 tutor completions | Full original training set, including all multi-turn conversations |
| `datasets/train_supplement.jsonl` | 50 conversations / 50 tutor completions | Targeted examples for misconception correction, coherent reasoning, clarification and supportive tutoring |
| `datasets/validation.jsonl` | 50 | Newly authored validation examples, used after each epoch |
| `datasets/test.jsonl` | 50 | Held out for the comparison; now inspected and diagnostic only, never for training or checkpoint selection |

The supplement was written to address observed failures in arithmetic order, fractions, percentages, averages, geometry, science misconceptions, unsupported guesses, and discouraging or circular tutoring. It preserves the original 300 conversations. The new training, validation and test prompts are unique and have no exact normalized overlap. The new 50-question test is still small and mainly covers mathematics and science; it does not support broad claims about other subjects or student populations. Evaluation data measures behavior but cannot guarantee correctness or non-repetition.

### Current training and evaluation

The run completed all three epochs: 400 training prompt/completion examples, 150 optimizer steps, and aggregate training loss 0.9379. Per-epoch training losses were 1.1570 / 0.8797 / 0.5223; validation losses were 0.7722 / 0.7307 / 0.7837. The lowest validation loss was at epoch 2, step 100, so `checkpoint-100` was selected for the comparison. Validation loss rose in epoch 3 even as training loss continued to fall.

The saved adapter and tokenizer were then reloaded successfully in a fresh Colab runtime from an uploaded ZIP (`/content/adapter_upload`), without Google Drive. The check printed `Fresh-runtime adapter reload succeeded.` and generated a French answer. Colab logged a PyTorch deprecation notice, an xformers fallback to PyTorch attention, and a `max_new_tokens`/`max_length` precedence warning; none prevented the reload or generation. This confirms the artifacts can load and generate, not that the answers are always correct.

The comparison used all 50 prompts with greedy decoding (`max_new_tokens=512`). The manual rubric gave the base model a mean of 6.14/10 and the fine-tuned model 6.16/10; the fine-tuned answers scored higher on 25 prompts, tied on 5, and lower on 20. Material-error or contradiction flags were recorded for 21 base answers and 22 fine-tuned answers. These retrospective scores are subjective and do not show a meaningful overall improvement. The outputs have now been inspected, so `test.jsonl` is diagnostic for future work, not a blind test. Full per-prompt scores and notes are in `EVALUATION-RUBRIC.md`.

`tests.md` now contains the base and fine-tuned outputs for the 50-question comparison described above. These outputs have been inspected, so they are useful for diagnosing this run but are not blind test evidence. The separate original 10-question comparison is historical: nine prompts overlapped with training or validation after stripping labels, and its base answers were cut off at 300 new tokens. Score comparisons with `EVALUATION-RUBRIC.md`; inspect reference answers and generated outputs rather than relying on loss alone.

The earlier one-epoch run (38 steps; aggregate training loss about 1.787 and validation loss about 1.783) did not use the current evaluation sets or completion-only loss. A three-epoch run on the original 300 conversations completed with training loss 1.1834 / 0.9442 / 0.6796 and validation loss 0.8269 / 0.8292 / 0.9171; its best checkpoint was epoch 1 (step 44). Two validation prompts in that run matched training prompts after removing level labels; they have since been replaced in `validation.jsonl`, so those old validation losses are diagnostic and not directly comparable to the corrected set.

## Files

- `gemma2_2b_it_unsloth_colab_ultimate.ipynb` — split loading, completion-only training, comparison and reload check
- `datasets/` — original training data, targeted supplement, validation and held-out test sets
- `EVALUATION-RUBRIC.md` — response-scoring rubric and comparison procedure
- `tests.md` — comparison outputs
