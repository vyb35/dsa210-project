# DSA 210 Term Project: WhatsApp Conversational Dynamics & Activity Analysis

## Project Overview
This repository contains the dataset, exploratory data analysis (EDA), and hypothesis testing for the **DSA 210 (Introduction to Data Science)** term project at Sabancı University.

The project investigates personal communication behaviors, conversational tempo, reciprocity, and circadian rhythms using anonymized WhatsApp messaging data spanning August 2024 to November 2026.

---

## Dataset Structure
All datasets are located in the [`whatsapp-data/`](./whatsapp-data/) directory:

| File | Description |
|---|---|
| [`wa_messages.csv`](./whatsapp-data/wa_messages.csv) | Message-level feature matrix (43,474 messages) with character counts, emoji counts, response latency, session and turn identifiers. |
| [`wa_chat_summary.csv`](./whatsapp-data/wa_chat_summary.csv) | Chat-level summary metrics (114 chats) with participant counts, message share, and median response latency. |
| [`wa_daily.csv`](./whatsapp-data/wa_daily.csv) | Daily time series (842 days) tracking message volume, character volume, and late-night activity ratios. |
| [`wa_hourly.csv`](./whatsapp-data/wa_hourly.csv) | Hourly activity matrix (20,208 bins) for circadian and weekday/weekend patterns. |
| [`data_dictionary.md`](./whatsapp-data/data_dictionary.md) | Comprehensive data dictionary with descriptions, data types, and visual mappings for all features. |

---

## Privacy & Anonymization
All data in this repository has been strictly anonymized and preprocessed in accordance with privacy guidelines:
* **Zero raw text:** Message bodies have been transformed into numerical attributes (length, word count, emoji count) and removed.
* **No personally identifiable information (PII):** Participant names, contact numbers, and chat titles have been replaced with anonymous identifiers (`c001`, `u01`, `self`, `other`).
* **Zero leaks:** Scanned and verified for zero external identifiers, emails, phone numbers, or URLs.

---

## Research Questions & Hypotheses
The six questions below are tested in [`statistical_tests.ipynb`](./statistical_tests.ipynb). "I" is the owner of the data (`self`).

| | Research question | Test |
|---|---|---|
| **H1** | Do I write longer replies after the other person's long turns than after their short ones? (one-to-one chats) | Paired Wilcoxon signed-rank over chats |
| **H2** | Does the length of my reply move together with the length of the other person's turn? (one-to-one chats) | Spearman per chat + one-sample Wilcoxon |
| **H3** | Tempo matching: when the other person takes longer to reply, does my next reply also take longer? (one-to-one chats) | Spearman per chat + one-sample Wilcoxon |
| **H4** | Does my reply delay differ between night (00:00-05:59) and day (10:00-17:59)? | Mann-Whitney U |
| **H5** | Is who starts a conversation (me or the other side) related to the chat type (one-to-one or group)? | Chi-square |
| **H6** | Does the number of messages I send per day depend on the weekday? | Kruskal-Wallis |

The test plan was written before the tests were run, but the hypotheses were chosen after exploring the data in [`EDA.ipynb`](./EDA.ipynb). The tests are therefore pre-specified, not an independent confirmation. The six p-values are corrected together with the Holm method (alpha = 0.05).

---

## Results

| | Effect size | Holm p | Result |
|---|---|---|---|
| **H1** | rank-biserial r = 0.788 | < 0.001 | Significant: replies are longer after long turns in 33 of 41 chats |
| **H2** | median rho = 0.162 | < 0.001 | Significant but weak |
| **H3** | median rho = 0.291 | < 0.001 | Significant: positive in 37 of 39 chats |
| **H4** | Cliff's delta = 0.055 | 0.507 | Not significant |
| **H5** | Cramer's V = 0.161 | < 0.001 | Significant: I start 44.1% of one-to-one sessions and 22.4% of group sessions |
| **H6** | epsilon-squared = 0.004 | 0.706 | Not significant |

**Limitations**
* The results show associations, not causes.
* Messages are clustered inside chats, so the p-values of H4 and H5 (message and session level) can be too small.
* H4 has little night data (125 replies), so "no difference found" does not mean there is none.
* Part of the H3 correlation comes from some sessions being faster overall than others. Shuffling the delays inside sessions still gives a median rho of about 0.21 (real data: 0.29, p = 0.001), so the reply-by-reply matching is real but smaller than 0.29 suggests.

---

## How to Run
Install the libraries, then open the notebooks from the repository root and run all cells:

```
pip install numpy pandas scipy matplotlib seaborn jupyter
jupyter notebook
```
