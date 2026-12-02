# Requirements AI Model

Sorts software requirements into **functional** and **non-functional**, with a theme and a confidence score for each one, so a business expert only has to review the ambiguous cases.

Master's project (first year of the Master's in Computer Science at École Nationale d'Informatique, Fianarantsoa, Madagascar). I built it end to end: dataset, fine-tuning, evaluation, extraction app and report.

## The problem

Requirements are scattered across specifications, documents and meeting recordings. Sorting them by hand takes days on a modest corpus, and it is inconsistent: functional and non-functional needs get mixed up, duplicates pile up, and every reviewer uses a different format.

## Approach

- **Extraction**: requirements are pulled from PDF, Word, plain text and audio (transcribed with Whisper).
- **Golden dataset**: sentences annotated by hand with their type and theme, exported as structured JSON.
- **Model**: Qwen2-1.5B fine-tuned with **LoRA** (Hugging Face Transformers, PEFT, Unsloth, PyTorch). Only small adapter matrices are trained, so it runs on a single consumer GPU. It learns three tasks at once: functional or non-functional, theme, and confidence.
- **Evaluation**: accuracy, F1-score and confusion matrices on a held-out 20% test split.
- **Validation interface**: import a corpus, review each prediction with its confidence, correct it, and save the annotations for the next training round.

## Where the code is

| Part | Repository | Stack |
| --- | --- | --- |
| Back end: file upload, audio transcription, requirement extraction | [Noumss26/ProjetM1-Back](https://github.com/Noumss26/ProjetM1-Back) | Python, FastAPI, Whisper |
| Front end: the VocaNeed interface | [Noumss26/ProjetM1-Front](https://github.com/Noumss26/ProjetM1-Front) | React, TypeScript, Vite |

Both repositories were pushed from a relative's GitHub account at the time. The fine-tuning notebook and the LoRA adapters are not published yet.

## Limits and next steps

- The dataset is small: the target is 2,000 to 5,000 annotated sentences.
- Most errors come from sentences that mix a functional and a non-functional need, and from rare themes.
- Next: weight the three tasks in the loss, deduplicate and normalise the input, and add domain vocabulary to the labels.
