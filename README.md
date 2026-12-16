# Faculty Support Survey: Topic Modelling and Classification

This repository holds the notebooks used to clean, topic-model, cluster and classify the open-ended faculty-support survey responses. Each notebook is self-contained: it installs what it needs, loads one Excel file, and writes its results to new files.

## Quick start

1. Open the notebook you want in **Google Colab**.
2. Click the **folder icon** in the left sidebar and drag the notebook's **input Excel file** (listed below) into the `content` folder. The notebooks look for their input at `/content/<file name>`, so keep the file name exactly as it is.
3. **Once all necessary files are added, choose Runtime → Run all to run the code and get all the results.**
4. **Download the output files before closing the session.** Colab deletes everything in `content` when the session ends.

The first cell of every notebook installs any libraries that aren't already part of Colab, so you don't have to install anything separately.

> **Tip:** LDA, k-Means and LSA all save their results as `Results.xlsx`. If you run more than one of them in the same Colab session, download or rename `Results.xlsx` before running the next one, or it will be overwritten.

## Data files

| File | What it contains | Used by |
|---|---|---|
| `FacultySupportData_Oct30_2026.xlsx` | Raw survey responses (column `SA1`) | DataCleaning |
| `FacultySupportData_SpellCheck.xlsx` | Spell-checked responses (column `text`) plus preprocessing columns | k-Means, LDA, BERTopic |
| `Corpus_WeakRemoved.xlsx` | Spell-checked responses with weakly-assigned responses removed (column `text`); produced by LDA | NMF, LSA |
| `FacultySupportData_LDACleaned_SpellCheck_RecodedCodings.xlsx` | Responses (column `text`) with hand codes (column `Codings`) | Zero-Shot Classification |

## How the notebooks fit together

**Every input file is already in this repository, so you can run any notebook on its own, in any order.** You only need to run one notebook before another if you want to regenerate a file from scratch.

There is one place where a notebook's output becomes another notebook's input:

- **LDA** removes responses that don't clearly belong to any one topic and saves what's left as `Corpus_WeakRemoved.xlsx`. **NMF** and **LSA** use that file as their input. A copy is already included, so you only need to re-run LDA if you change something in LDA and want NMF and LSA to use the new version.

Which file to upload for each notebook:

| Notebook | Upload this file | Starting point |
|---|---|---|
| DataCleaning | `FacultySupportData_Oct30_2026.xlsx` | Raw survey responses |
| kMeans | `FacultySupportData_SpellCheck.xlsx` | Spell-checked responses |
| LDA | `FacultySupportData_SpellCheck.xlsx` | Spell-checked responses |
| BERTopic | `FacultySupportData_SpellCheck.xlsx` | Spell-checked responses |
| NMF | `Corpus_WeakRemoved.xlsx` | Output of LDA |
| LSA | `Corpus_WeakRemoved.xlsx` | Output of LDA |
| ZeroShotClassification | `FacultySupportData_LDACleaned_SpellCheck_RecodedCodings.xlsx` | Spell-checked responses with hand codes |

---

## Notebooks

### DataCleaning.ipynb
Cleans raw responses: removes blanks, duplicates and non-responses (e.g. "idk"), masks people's names as `[NAME]`, and corrects spelling and grammar with LanguageTool.

- **Input file:** `FacultySupportData_Oct30_2026.xlsx` (responses in column `SA1`)
- **Outputs:**
  - `FacultySupportData_Cleaned.xlsx`: the original data with a new `CleanedResponses` column added
  - Printed list of spelling and grammar issues with suggested corrections
- **Libraries installed by the notebook:** `contractions`, `nltk`, `language_tool_python` (LanguageTool also needs Java, which Colab has).

### kMeans.ipynb
Preprocesses the spell-checked responses, embeds them (TF-IDF or word counts) and groups them into clusters with k-means, using silhouette scores to choose the number of clusters.

- **Input file:** `FacultySupportData_SpellCheck.xlsx` (responses in column `text`)
- **Outputs:**
  - `Results.xlsx`: each response with its assigned cluster
  - Inline plots: silhouette scores and silhouette diagrams for choosing the number of clusters
- **Libraries installed by the notebook:** `contractions`, `nltk`. Also uses `spacy`, `scikit-learn` and `yellowbrick`, which come with Colab (if `yellowbrick` is missing, add `!pip install yellowbrick` to the first cell).

### LDA.ipynb
Preprocesses the spell-checked responses and models 5 topics with Latent Dirichlet Allocation. Reports top words per topic, topic coherence, and how strongly each response belongs to its topic, then removes the weakly-assigned responses to create a cleaner corpus.

- **Input file:** `FacultySupportData_SpellCheck.xlsx` (responses in column `text`)
- **Outputs:**
  - `Results.xlsx`: each response with its topic probabilities
  - `Corpus_WeakRemoved.xlsx`: the corpus with "weak" responses removed (margin between the top two topic probabilities ≤ 0.30). This is the input for NMF and LSA.
  - Inline plots and printouts: top words per topic, histogram of topic-assignment margins, and random samples of strong and weak responses
- **Libraries installed by the notebook:** `contractions`, `nltk`

### NMF.ipynb
Models topics with Non-Negative Matrix Factorization, using gensim coherence scores to help choose the number of topics.

- **Input file:** `Corpus_WeakRemoved.xlsx` (responses in column `text`)
- **Outputs:**
  - `HResults.xlsx`: the topic-word matrix (weight of every word in every topic)
  - `NMF_TopWords_BarChart.png`: bar charts of the top words per topic (downloads automatically in Colab)
  - Inline printouts: coherence by number of topics, top words, sample responses per topic, reconstruction error
- **Libraries installed by the notebook:** `contractions`, `nltk`, `gensim`

### LSA.ipynb
Models topics with Latent Semantic Analysis (truncated SVD).

- **Input file:** `Corpus_WeakRemoved.xlsx` (responses in column `text`)
- **Outputs:**
  - `Results.xlsx`: each response with its dominant topic
  - `LSA_TopWords_BarChart.png`: bar charts of the top 10 words per topic (downloads automatically in Colab)
  - Inline printouts: top words, sample responses per topic, number of responses per topic
- **Libraries installed by the notebook:** `contractions`, `nltk`, `gensim`

### BERTopic.ipynb
Finds topics with BERTopic, which clusters sentence embeddings (`all-MiniLM-L6-v2`). Preprocessing is kept light (lower case and expanded contractions only) because embeddings work best on natural text.

- **Input file:** `FacultySupportData_SpellCheck.xlsx` (responses in column `text`)
- **Outputs:**
  - `Topics.xlsx`: one row per topic with its size, top words and example responses
  - `TopicAssignments.xlsx`: each response with its assigned topic and probability
  - Inline interactive plots: intertopic distance map and hierarchical topic tree
  - Printed sample of outlier responses (topic −1)
- **Libraries installed by the notebook:** `bertopic`, `contractions`, `sentence-transformers`
- **Note:** this notebook downloads the embedding model on first run, so it needs an internet connection. A GPU runtime (Runtime → Change runtime type) makes it faster but isn't required.

### ZeroShotClassification.ipynb
Classifies each hand-coded response by finding the candidate label whose embedding is most similar to it, then scores the predictions against the hand codes with precision, recall and F1. Two label sets are compared: descriptive topic labels and the bare hand-code category names.

- **Input file:** `FacultySupportData_LDACleaned_SpellCheck_RecodedCodings.xlsx` (responses in column `text`, hand codes in column `Codings`). If the file isn't in `content`, the notebook shows an upload button when it reaches the load cell.
- **Before running:** check the `topic_labels` dictionary in the *Enter your topic-model labels* cell. Each key is a label describing a topic and each value must match a hand-code category exactly.
- **Outputs:**
  - `Method1_predictions_vs_hand_codes.csv`: every response with its hand code, predicted code, matched label and similarity score
  - Inline printouts: classification reports, per-category F1 table, and overall accuracy, macro F1 and weighted F1
  - Inline plots: F1 per category for both label sets, and a confusion matrix
- **Libraries installed by the notebook:** `sentence-transformers`

---

## Requirements summary

- **Google Colab** (recommended). The notebooks use `/content/...` file paths and Colab's file download helper. To run locally with Jupyter, change each `file_path` to point to the Excel file on your computer.
- **The input Excel file** for the notebook you are running, uploaded to `content`.
- **An internet connection**, so the notebooks can install libraries and download NLTK data, spaCy models and embedding models.
