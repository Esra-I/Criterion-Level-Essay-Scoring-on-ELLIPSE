# Criterion-Level-Essay-Scoring-on-ELLIPSE

# LLM-as-a-Judge for ELLIPSE Essay Scoring

Does the content of a scoring rubric change how well an LLM agrees with human raters on English learner essays?

`Qwen/Qwen2.5-7B-Instruct` (4-bit, no fine-tuning) scores six criteria (cohesion, syntax, vocabulary, phraseology, grammar, conventions) under three conditions:

- A: full rubric
- B: criterion names only
- C: shuffled rubric

## Pipelines

- **Single call (planned primary experiment):** one prompt returns all six scores.
- **Agent pipeline (exploratory):** an analyst writes notes, a scorer scores the essay, and a Python script evaluates the results.

## Data

[Feedback Prize: English Language Learning](https://www.kaggle.com/competitions/feedback-prize-english-language-learning), `train.csv` only. The data is not included in this repository. The test set is 150 essays sampled with seed 42 after sorting by `text_id`.

## Running

1. Open the notebook on Kaggle with a GPU and internet enabled.
2. Attach the competition data and `Rubric.json`.
3. Install the one extra package: `pip install --no-deps "bitsandbytes>=0.46.1"`
4. Run the setup cells, then the scoring cells, then the evaluation cell.

## Results so far

Agent pipeline, 48 essays with valid scores in all three conditions:

| Condition | Macro QWK | Macro MAE |
|---|---|---|
| Full rubric | 0.231 | 0.816 |
| Names only | 0.151 | 0.983 |
| Shuffled rubric | 0.092 | 0.845 |
| Development-mean baseline | 0.000 | 0.448 |

- The full rubric had lower MAE than names only and higher QWK than the shuffled rubric (95% bootstrap intervals exclude zero). The other two differences were not clear.
- Agreement was weak in all conditions, and the model scored well below the human raters.
- The single-call comparison is incomplete: only condition A has been evaluated (QWK 0.118, MAE 1.023, 142 essays).

## Limitations

The results come from one small model, one prompt wording and a small exploratory sample. The public dataset may have been part of the model's pretraining data. Intervals are not corrected for multiple comparisons.

## AI assistance

AI tools (ChatGPT and Claude) were used to convert the rubric to JSON and to help with code and documentation.
