# Data card

## YouTube audio (main source for the knowledge base)

Telugu doctors explaining illnesses, from public YouTube videos. Used for research only. **Audio and transcripts are not redistributed.**

### How the set was built
- 222 files found (32.96 h); all decoded cleanly.
- 14 duplicates removed (13 byte-identical, 1 same-name copy): **208 unique files, 30.98 h**.
- 6 near-duplicates kept (loudness-envelope correlation >= 0.99, about 1.05 h).
- Audio quality filter: **187 WAV files kept** (16 kHz mono, 16-bit). Reasons for each removal are recorded in `removed_files.csv` (not included here).
- Final pipeline input: `Health_YT_filtered_16k.zip` (187 wavs + `filtered_manifest.csv` with illness tags). Not included here.
- All 30 illnesses have audio. There is no train/test split: evaluation is by live voice.
- The illness label comes from the file name (`tag_confidence` column): `title_match`, `multi_illness_title` (7 files, second tag kept), `thyroid_type_unclear` (4 to 5 files), `untagged_title` (11 to 14 files, tagged "General health (untagged)").
- Hours below are for the 208 unique files, **before** the audio quality filter.

### Illnesses: files, hours, meaning, doctor clearance
Doctor column: a college clinic doctor ticked the 30-illness list. **OK** = cleared for use, **NO** = not cleared. This review covers the illness list only; the knowledge-base answers were not verified by a doctor.

| Illness | Files | Hours | Doctor | Meaning |
|---|---|---|---|---|
| Arthritis | 6 | 1.85 | NO | Swollen, painful, stiff joints |
| Piles (hemorrhoids) | 12 | 1.80 | NO | Swollen veins around the anus/rectum; discomfort, bleeding |
| Psoriasis | 6 | 1.77 | OK | Skin condition with thick, red, scaly patches |
| Diabetes | 8 | 1.69 | NO | Blood sugar stays too high because of insulin problems |
| Allergy | 7 | 1.45 | OK | Immune over-reaction to a normally harmless thing |
| Pneumonia | 10 | 1.32 | NO | Lung infection: cough, fever, breathlessness |
| Cervical spondylosis | 8 | 1.27 | NO | Age-related wear of the neck spine |
| Hypothyroidism | 3 | 1.17 | NO | Underactive thyroid |
| Hypoglycemia | 8 | 1.15 | NO | Low blood sugar |
| Vertigo (BPPV) | 8 | 1.12 | OK | Spinning sensation triggered by head position |
| Chicken pox | 9 | 1.08 | OK | Viral illness with itchy blistering rash and fever |
| Typhoid | 7 | 1.08 | OK | Bacterial fever from contaminated food/water |
| Jaundice | 8 | 1.07 | NO | Yellow skin and eyes from raised bilirubin |
| GERD | 3 | 0.97 | OK | Acid reflux: heartburn, sour taste |
| Osteoarthritis | 6 | 0.94 | OK | Joint cartilage wear: pain and stiffness |
| Migraine | 7 | 0.93 | OK | Severe, often one-sided headache, nausea, light sensitivity |
| Dengue | 7 | 0.88 | NO | Mosquito-borne viral fever |
| Acne | 7 | 0.78 | OK | Blocked, inflamed skin pores causing pimples |
| Peptic ulcer disease | 5 | 0.75 | OK | Sore in the stomach or intestine lining |
| Fungal infection | 6 | 0.71 | OK | Fungus overgrowth, usually on skin or nails |
| Common cold | 8 | 0.68 | OK | Mild viral infection of nose and throat |
| Asthma | 7 | 0.59 | NO | Airways swell and narrow: wheeze, cough |
| Hepatitis A | 5 | 0.59 | NO | Contagious viral liver infection |
| Urinary tract infection | 7 | 0.57 | OK | Infection of the urinary system |
| Malaria | 5 | 0.53 | OK | Mosquito-borne parasite infection: fever, chills |
| Hypertension | 4 | 0.52 | OK | Blood pressure persistently high |
| Gastroenteritis | 3 | 0.43 | OK | Stomach/intestine inflammation: vomiting, diarrhoea |
| Impetigo | 3 | 0.42 | OK | Contagious bacterial skin infection |
| Varicose veins | 3 | 0.41 | NO | Enlarged, twisted veins, mostly in the legs |
| Hyperthyroidism | 6 | 0.40 | NO | Overactive thyroid |
| Thyroid (type unclear) | 5 | 0.58 | - | Not yet assigned to hypo- or hyperthyroidism |
| UNMATCHED | 11 | 1.49 | - | Kept as "General health (untagged)" |

**Doctor tally: 17 cleared (OK), 13 not cleared (NO).** Of the three not-cleared illnesses in the 30-question test (asthma, dengue, jaundice), results are reported but flagged.

Smallest classes: hyperthyroidism, varicose veins, impetigo, gastroenteritis (all under 0.45 h). Largest: arthritis, piles, psoriasis, diabetes (all over 1.6 h).

### Knowledge-base coverage (final KB, 102 entries)
The final KB covers 22 of the 30 illnesses, plus 6 untagged and 1 unclear-thyroid entry. **No KB entry** for: allergy, pneumonia, cervical spondylosis, osteoarthritis, common cold, hepatitis A, impetigo, hyperthyroidism (questions on these are refused). Diabetes, which failed in an earlier pilot run, has 6 entries in the final KB.

**Doctor clearance and the KB:** 49 of the 102 entries are about illnesses the doctor did not clear (arthritis 13, jaundice 9, diabetes 6, piles 6, asthma 4, dengue 3, hypothyroidism 3, varicose veins 3, hypoglycemia 2). The assistant still answers on these, so treat those answers as unreviewed.

## Kaggle tables (secondary source, lower trust)
Six files, cleaned: `dataset.csv` (4920 -> 304 rows), `Symptom-severity` (133 -> 131), `Symptom2Disease` (1200 -> 1153), `medical_data` (407), `symptom_Description` (41), `symptom_precaution` (41). Join key with YouTube: `illness_canonical` (30 illnesses). ICD-10 code assigned to all 30 illnesses; MeSH lookup found all 31 terms.

**The Kaggle files are not included in this repository.** They belong to their original authors; download them from the links below and check each licence on its Kaggle page.

| Files used | Kaggle dataset | Link |
|---|---|---|
| `dataset.csv`, `Symptom-severity.csv`, `symptom_Description.csv`, `symptom_precaution.csv` | Disease Symptom Prediction (itachi9604) | https://www.kaggle.com/datasets/itachi9604/disease-symptom-description-dataset |
| `Symptom2Disease.csv` | Symptom2Disease (niyarrbarman) | https://www.kaggle.com/datasets/niyarrbarman/symptom2disease |
| `medical_data.csv` | Medical Data (adilmohammed) | https://www.kaggle.com/datasets/adilmohammed/medical-data |

Licences: see the licence shown on each dataset's Kaggle page.

## Other data
A separate call-centre dataset was explored earlier and is not used in this project.
