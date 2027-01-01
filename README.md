# News Summarization from Scratch

<img align="right" width="235" src="News_Summarization.png" alt="News Summarization from Scratch cover">

**Team Neural Nexus · BUET BK-IAC · Batch 33**

[Combined presentation (PDF)](https://github.com/joydhon/ForecastGPT/blob/main/Team_Neural_Nexus_Projects.pdf) · [Assignment 1 report (PDF)](News_Summarization_Assignment_1.pdf)

Can a generated news brief save an editor time? We checked whether models kept the people, events and numbers that readers need.

Team Neural Nexus trained recurrent models on [CNN/DailyMail](https://www.kaggle.com/datasets/gowrishankarp/newspaper-text-summarization-cnn-dailymail) articles and human-written highlights. We wanted to know whether an editor could use the generated text as a reliable first draft.

## Assignment 2
[Submission ZIP](Team_Neural_Nexus_Assignment_2.zip) · [Editable Word report](News_Summarization_Assignment_2.docx) · [PDF report](News_Summarization_Assignment_2.pdf)

The updated report supersedes the earlier business report for model scores. It uses the saved three-model test table. The ZIP includes the PDF and focused Python and Colab versions of the experiments.

## Run the updated Assignment 1 project

[Executed Colab notebook](News_Summarization.ipynb) · [Python export](News_Summarization.py)

1. Obtain the CNN/DailyMail CSV files from the dataset link above. Place train.csv, validation.csv and test.csv in the same Google Drive folder.
2. Open the notebook in Colab, mount your Drive and set `data_path` to that folder. The Python export also uses Colab APIs.
3. Skip the optional Drive listing cell if you share your screen. It prints personal filenames. The shared notebook omits that output.
4. Run the model setup and training cells before comparing experiments. If a cell asks for exp_a and exp_b, rerun both experiments in the same runtime.

### Saved context experiment

| Maximum source tokens | Validation loss | Test loss | Test known-token accuracy |
| ---: | ---: | ---: | ---: |
| 100 | 6.14 | 6.045 | 14.10% |
| 250 | 6.41 | 6.252 | 13.75% |

In the notebook’s final table, the shorter input led by 0.35 percentage points in known-token accuracy. These results describe token prediction. The saved output still contains repeated phrases. The following report covers a separate comparison.

## Project history

| Stage | What we tested | Evidence |
| --- | --- | --- |
| Assignment 1 | RNN and LSTM baselines, revised tokenization and an attention experiment | [Original project presentation](News_Summarization_Baseline.pptx) |
| Assignment 2 | A larger vocabulary, longer inputs, dropout and a comparison of RNN, GRU and LSTM | [Business report](News_Summarization_Assignment_2.pdf) |

The two rounds used 1,000 training, 50 validation and 50 test examples for the comparison. The updated notebook also records a separate input-length test with 2,000 training examples.

## What changed

The initial 4,000-word vocabulary left 24.85% of reference words unknown. In the first project's revised run, that share fell to 12.67%. Repetition remained a problem.

In the second comparison, LSTM had the lowest validation loss (5.879), LSTM the lowest test loss (6.065 versus 6.121 for GRU), and RNN the highest known-word accuracy (10.193%). These measures describe different aspects of prediction. The three examples still missed the main events, so editors should check the original articles.

## Project files

The updated notebook includes the saved experimental outputs. We omitted a personal Drive listing from the notebook output and a Drive URL from the Python header. Model weights and the full dataset are not included.

## Team

Joy Dhon Chakma (165020) and Md Abu Yousuf (164913) · BUET BK-IAC · Batch 33

[ForecastGPT](https://github.com/joydhon/ForecastGPT) is our separate monthly forecasting project.
