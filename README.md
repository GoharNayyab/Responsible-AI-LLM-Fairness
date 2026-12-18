# Same Complaint, Different Decision
### LLM Triage of Spoken Urdu Banking Complaints

Responsible AI research project | AI630 | Lahore University of Management Sciences (LUMS)

Can voice-based AI customer support understand Urdu-speaking customers as reliably as English-speaking customers? This study evaluates multilingual reliability, accessibility and fairness in automated banking complaint triage.

## Research overview

- 429 spoken responses from 29 participants across 15 banking scenarios.
- 300 English Banking77 reference messages.
- Whisper large-v3 speech transcription, Urdu script and Roman Urdu transliteration.
- Evaluation of Claude Sonnet 5.5, Llama-3.1-8B-Instruct and Qalb-1.0-8B-Instruct.
- Intent classification, urgency detection, output validity and exploratory literacy analysis.

## Pipeline

Audio scenarios → participant responses → Whisper transcription → script representation → LLM triage → evaluation against gold labels.

## Key results

![Intent accuracy across input representations](figures/intent_accuracy.svg)

![Macro F1 across input representations](figures/macro_f1.svg)

## Experimental pipeline diagram

```mermaid
flowchart LR
 A[Spoken banking complaints] --> B[Whisper transcription]
 B --> C[Urdu script]
 B --> D[Roman Urdu]
 C --> E[LLM triage]
 D --> E
 F[English Banking77 reference] --> E
 E --> G[Intent and urgency evaluation]
```

### Accuracy summary

| Model | Spoken Urdu intent accuracy | English reference accuracy |
|---|---:|---:|
| Claude | 78.6% | 95.3% |
| Llama | 46.6% | 79.7% |
| Qalb | 27.3% | 77.3% |

Urdu-specific pretraining did not close the observed performance gap. Qalb produced invalid outputs in approximately 44% of cases and identified fewer than half of high-urgency complaints as urgent.

## Responsible AI considerations

The English reference messages are not paired translations of the spoken Urdu responses, so the observed differences cannot be attributed solely to language. Only three low-literacy participants were included, preventing a reliable estimate of literacy-related disparities. Participant recordings, identifiable transcripts and individual-level metadata are not intended for public release without appropriate consent.

## Supplementary analysis

Exploratory analyses investigate lexical overlap and response length as potential correlates of intent classification performance. These analyses reuse existing predictions rather than training new models.

## Research team

Gohar Nayyab, Ali Haider, Zainab Umar and Zain ul Abideen — LUMS.

## Repository contents

- [Main analysis notebook](AI630_Main_Analysis.ipynb)
- [Exploratory analysis notebook](AI630_Exploratory_Analysis.ipynb)
- [Evaluation prompt](prompts/triage_15_labels.txt)
- [Aggregate results](results/intent_accuracy.csv)
- [Methodology](methodology/README.md)
- [Data access](data/README.md)

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

The exploratory notebook includes Google Colab-specific upload utilities. Full reproduction requires the original restricted research inputs. Dependency versions are not pinned or execution-tested.
