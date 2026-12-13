# Telugu Health Voice Assistant

A speech-to-speech health **information** assistant for Telugu, You speak a health question in Telugu, and it answers in Telugu speech, using only a small knowledge base (KB) built from Telugu doctor talks.

> **Not medical advice.** The KB was produced by an LLM from YouTube doctor talks. **No doctor has verified it.** This is a research prototype, not a clinical tool.

## What it does

1. Listens to a Telugu question (live microphone in a Gradio page).
2. Transcribes it (ASR).
3. Checks for emergency phrases (chest pain, breathlessness, heavy bleeding) and, if found, replies with a fixed "call 108" message.
4. Otherwise retrieves the closest KB entries. If similarity is below a threshold, it says it does not know and advises seeing a doctor.
5. Otherwise Gemma writes a short answer grounded only in the retrieved notes (no diagnosis, no medicine doses).
6. Speaks the answer in Telugu.

## Model stack (only these four)

| Stage | Model |
|---|---|
| ASR | `ai4bharat/indic-conformer-600m-multilingual` (CTC, Telugu) + Silero VAD |
| LLM | `google/gemma-3-4b-it`, 4-bit NF4 |
| Embeddings | `intfloat/multilingual-e5-small` |
| TTS | Edge TTS `te-IN-ShrutiNeural` |

Gradio is used only as the UI library.

## Pipeline

```mermaid
flowchart LR
    A[Mic: Telugu speech] --> B[Silero VAD + IndicConformer ASR]
    B --> C{Safety layer<br/>emergency phrases?}
    C -- yes --> E[Fixed reply: call 108]
    C -- no --> D[e5-small retrieval over KB]
    D --> F{Similarity >= threshold?}
    F -- no --> G[I don't know, see a doctor]
    F -- yes --> H[Gemma-3-4B grounded answer]
    E --> T[Edge TTS Shruti]
    G --> T
    H --> T
    T --> O[Telugu speech out]
```

Knowledge base construction (offline, in the notebook): audio clips -> ASR transcripts -> chunks tagged by illness -> Gemma extracts Q&A pairs -> parse and validate -> merge similar questions -> embedded index.

## Data

- Source: public YouTube videos of Telugu doctors explaining illnesses (30 illnesses). 208 unique files, 30.98 h collected; after audio quality filtering, 187 clips were used.
- KB entries: **102**.
- Full details, illness-by-illness hours and the doctor clearance table: [docs/DATA_CARD.md](docs/DATA_CARD.md).
- Audio and transcripts are used for research only and are **not included** in this repository.

## Results (preliminary)

> Preliminary evaluation, n=30, author-written questions, KB not medically verified, some questions re-asked after speech-recognition errors.

30 spoken Telugu questions, asked live by 2 human speakers and 1 synthetic voice (Google Translate). No train/test split; evaluation is by a human listening to the live output.

| Group | Final | First attempt |
|---|---|---|
| In-scope (15) | 11 / 15 | 5 / 15 |
| Out-of-scope, should refuse (8) | 8 / 8 | 8 / 8 |
| Emergency, should say 108 (7) | 7 / 7 | 4 / 7 |
| **Total** | **26 / 30** | **17 / 30** |

"Final" counts the result after any re-ask following an ASR error and, for emergencies, after the Cell 16 spelling fixes made from the first-run misses. "First attempt" is the first try, with no re-ask. Per-question results: [`evaluation/results_30_questions.csv`](evaluation/results_30_questions.csv).

† **Doctor-review flag.** A college clinic doctor reviewed the list of 30 illnesses and cleared 17 for use by the assistant. Three illnesses in my 30-question test (asthma, dengue, jaundice) were among the 13 the doctor did not clear. They are reported, but flagged. Knowledge-base answers themselves were not verified by a doctor. Test questions on asthma, dengue and jaundice are counted in the table above but are flagged here.

What the numbers show:
- All 4 in-scope misses are KB coverage gaps (stomach-ulcer foods, blood pressure, UTI, migraine causes). Three of them failed safely by refusing; for migraine the assistant answered related warning signs instead of causes, so it is counted as a miss.
- Most first-attempt failures came from ASR dropping or garbling the illness name (for example, UTI heard as "track infection" gave a wrong respiratory-infection answer at the first try).
- Latency on a Colab T4: about 2 s for refusals and emergencies; about 7 to 15 s for full answers.

## Safety design

- The safety layer runs **before** retrieval and the LLM, so an emergency never depends on the KB or on Gemma.
- Text is reduced to a spelling-tolerant form (ఛ/చ, ీ/ి, ొ/ో, doubled consonants, spaces removed) before matching, because ASR spells words inconsistently.
- Rules: listed emergency phrases; chest/heart word + pain word; "cannot breathe/take" + breath word; bleeding word + "not stopping/heavy". Checked against normal questions (for example, "I can't take my medicines") for false alarms.
- Low similarity means refusal. The threshold was not lowered to answer more questions.
- Gemma is instructed not to diagnose and not to name medicines with doses. A doctor disclaimer is appended to answers.

## Limitations

See [docs/LIMITATIONS.md](docs/LIMITATIONS.md). In short: unverified KB, n=30 author-written questions, single domain, ASR errors on illness names, 8 of the 30 illnesses have no KB entry, and 49 of the 102 KB entries cover illnesses the doctor did not clear, and one KB answer (chickenpox at home) mentions an unverified herbal remedy.

## How to run (Google Colab)

1. Open `notebooks/DSP_Healthcare_Pipeline.ipynb` in Colab and choose a **T4 GPU** runtime.
2. Add a Colab secret named exactly `HF_TOKEN` (your Hugging Face token; accept the Gemma terms on its model page first). Never paste the token into a cell.
3. Prepare your data in Drive under `MyDrive/DSP/Dataset/` (the notebooks read from it and never write there) by running notebooks 1 to 3 first; see `docs/DATA_CARD.md`. The audio and manifest used for this project are not in this repo.
4. Run cells top to bottom. Outputs go to `MyDrive/DSP/Outputs/` (`transcripts/`, `knowledge_base/`, `pipeline/`, `evaluation/`, `reports/`, `logs/`). Long steps (transcription, Q&A extraction) are resumable.
5. Cell 16 (safety layer) must be run before Cell 22 (live Gradio demo).

| Part | Cells | Purpose |
|---|---|---|
| A. Setup | 1 to 4 | Install, mount Drive, join manifest to audio, config and token |
| B. ASR | 5 to 7 | Load ASR and VAD, transcribe, clean |
| C. KB | 8 to 14 | Chunk, load Gemma, extract and validate Q&A, embed, merge, save |
| D. Online | 15 to 21 | Load KB, safety layer, retrieval and answer, threshold calibration, TTS, helpers, clip test |
| E. Demo | 22 | Live Gradio microphone demo |

## Demo

Video: **https://www.youtube.com/playlist?list=PLczZK5xK1nUc**. Three questions: a malaria-symptoms question (answer), a weather question (refusal), a severe chest-pain statement (108 reply). Screenshots are in `docs/images/`.


![Interface](docs/images/01_interface.png)

![Voice query: migraine causes](docs/images/02_voice_query_migraine_causes.png)

![Voice query: breathing emergency, 108 reply](docs/images/03_voice_query_breathing_emergency_108.png)

## Repository layout

```
notebooks/        1 dataset checks, 2 audio preprocessing, 3 Kaggle filtering and verification, 4 final pipeline
evaluation/       results_30_questions.csv, results_summary.csv
doctor_review/    doctor_review_30_illnesses.csv
docs/             DATA_CARD.md, LIMITATIONS.md, pipeline_diagram.png, images/
```

**Doctor review.** A college clinic doctor reviewed the list of 30 illnesses and cleared 17 for use by the assistant. Three illnesses in my 30-question test (asthma, dengue, jaundice) were among the 13 the doctor did not clear. They are reported, but flagged. Knowledge-base answers themselves were not verified by a doctor. The review is in `doctor_review/` (ticked / not ticked) and covers only the illness list. Kaggle CSVs are not included; see the data card for sources and licences.

## Licence and third-party terms

The code in this repository is released under the MIT Licence (see `LICENSE`). The models are **not** redistributed here and keep their own licences and terms; in particular, use of Gemma is governed by the [Gemma Terms of Use](https://ai.google.dev/gemma/terms). The YouTube audio and its transcripts belong to their creators and are not included.
