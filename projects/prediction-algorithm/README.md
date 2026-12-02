[Back to Project Portfolio](../../README.md)

# Prediction Algorithm

**Natural Language Processing & Interactive Data Product**

Academic Project · Natural Language Processing · R · Shiny

## Executive Summary

Prediction Algorithm is an interactive natural language processing project developed for the Coursera Data Science Capstone. It explores how statistical patterns in English text can support next-word suggestions, combining exploratory analysis of the SwiftKey corpus, frequency-based n-gram modelling and application development in R and Shiny.

The project progressed from a single-word prediction prototype to a configurable application offering one, two or three ranked suggestions.

## Quick Access

[Interactive Application — V2](https://img-mgt.shinyapps.io/prediction-algorithm-top-three/) · [Source Code](https://github.com/samuraiIsi/prediction-algorithm) · [Project Presentation](https://rpubs.com/Isi/prediction-top-three) · [Milestone Report](https://rpubs.com/Isi/milestone-report)

## Project Evolution

1. **Research & Exploratory Analysis** — Examined the SwiftKey text sources and documented word and sequence frequencies.
2. **Version 1 — Single Word Predictor** — Turned n-gram backoff into an interactive next-word suggestion.
3. **Version 2 — Configurable Top Three Predictor** — Added configurable ranked results and integrated guidance.

| Feature | V1 | V2 |
|---|---|---|
| Number of suggestions | 1 | 1–3 |
| Configurable output | No | Yes |
| Prediction strategy | Sequential backoff | Weighted candidate ranking |
| Duplicate removal | Not applicable | Yes |
| Displayed scores | Relative frequency | Normalised candidate scores |
| Results layout | Single prediction | Ranked cards |
| User guidance | Examples | Examples and instructions |
| Integrated help link | No | Yes |

## Project Metadata

| Project metadata | Details |
|---|---|
| Project type | Academic Project — Digital Product Prototype |
| Primary knowledge domain | Data Science & Machine Learning |
| Secondary knowledge domain | Interactive Data Products |
| Context | Coursera Data Science Capstone |
| Technologies | R, Shiny, R Markdown, NLP, HTML, CSS, Git |
| Project evolution | Single Word Predictor → Configurable Top Three Predictor |

## Context & Problem Statement

A partial phrase can have several plausible continuations. The challenge is to use patterns in word sequences to suggest a likely continuation, even when the phrase does not match a sequence the model has seen. Mobile keyboards, text editors, messaging platforms and writing assistance tools are potential applications. The capstone delivered academic prototypes.

## Project Objectives

- Explore linguistic patterns across English-language text sources.
- Investigate word frequencies, bigrams and trigrams.
- Implement an explainable frequency-based prediction model.
- Present predictions through an interactive Shiny application.
- Extend the initial solution with configurable ranked suggestions.

## Solution Overview

| Component | Purpose |
|---|---|
| Research & Exploratory Analysis | Profile English-language text and examine common words and sequences. |
| Predictive Modelling | Use observed frequencies to select likely next words and fall back to shorter contexts when needed. |
| Interactive Data Product | Let users enter a phrase and view next-word suggestions in Shiny. |

## My Role & Contributions

Individual contribution attribution is pending final confirmation. The documented project work includes:

- Preparing English-language text and conducting exploratory analysis.
- Developing frequency-based language models and interactive Shiny prototypes.
- Extending single-word output to a configurable set of ranked suggestions.
- Producing analytical reports and product presentations.

## Key Capabilities

- English-language phrase input, text normalisation and tokenisation.
- Context-based next-word prediction using unigram, bigram and trigram frequencies, with fallback mechanisms.
- Configurable output of up to three suggestions, with candidate ranking, duplicate removal and normalised scores in Version 2.
- Examples, instructions and linked supporting documentation in Version 2.

## Methodology & Implementation

### Research

The exploratory analysis uses blogs, news and Twitter text from the English SwiftKey corpus. It covers descriptive statistics, reproducible sampling, text cleaning, word frequencies, n-grams and data visualisation.

### Version 1

The single-word predictor uses sequential n-gram backoff. It first looks for a trigram match using the last two words, then backs off to a bigram using the last word, and finally to unigram frequencies when neither context matches.

### Version 2

The configurable predictor uses weighted candidate selection, removes duplicate suggestions, ranks the candidates and normalises the scores of the selected suggestions.

Both prototypes use a compact example corpus embedded in their source code. The complete SwiftKey corpus provides the source material for the exploratory research. The displayed percentages are relative frequency estimates in Version 1 and normalised candidate scores in Version 2. Neither score is calibrated as a probability of the actual next word.

## Project Resources

| Reference | Resource |
|---|---|
| P001-R01 | [Prediction Algorithm Repository](https://github.com/samuraiIsi/prediction-algorithm) |
| P001-R02 | [Single Word Predictor](https://img-mgt.shinyapps.io/prediction-algorithm/) |
| P001-R03 | [Next Word Predictor Presentation](https://rpubs.com/Isi/prediction-algorithm) |
| P001-R04 | [Configurable Top Three Predictor](https://img-mgt.shinyapps.io/prediction-algorithm-top-three/) |
| P001-R05 | [Top Three Next Word Predictor Presentation](https://rpubs.com/Isi/prediction-top-three) |
| P001-R06 | [SwiftKey Milestone Report](https://rpubs.com/Isi/milestone-report) |
| P001-R07 | [Milestone Report Repository](https://github.com/samuraiIsi/milestone-report) |

The project owner manually confirmed access to all five Shiny and RPubs resources on 2 December 2026.

## Results & Findings

The milestone report documents patterns in English-language text, and the two Shiny prototypes demonstrate how frequency-based modelling turns those patterns into an interactive next-word suggestion workflow. Version 1 returns a single suggestion. Version 2 lets users choose how many ranked suggestions to see and adds instructions and a help link.

## Skills Demonstrated

| Skill | Evidence |
|---|---|
| Exploratory Data Analysis | Descriptive statistics, frequency summaries and visualisations in the milestone report. |
| Data Preparation | Reproducible sampling, text cleaning, normalisation and tokenisation. |
| Natural Language Processing | Analysis of unigrams, bigrams and trigrams in English-language text. |
| Predictive Modelling | Frequency-based backoff and weighted candidate ranking across two prototypes. |
| Interactive Data Products | Shiny interfaces for phrase input and prediction output. |
| Product Evolution | Configurable ranked outputs and additional user guidance in Version 2. |
| Technical Communication | Milestone report, prototype presentations and in-app instructions. |
| Version Management | Git repositories for the prediction project and its milestone report. |

## Limitations & Future Improvements

The compact example corpus limits vocabulary and context coverage. Displayed scores describe the prototype's frequency estimates or candidate rankings and require calibration before they can be interpreted as probabilities. Future work could use larger training datasets, expand vocabulary, evaluate predictive accuracy independently, improve probability estimates and refine the interface and personalisation.

---

[Back to Project Portfolio](../../README.md)
