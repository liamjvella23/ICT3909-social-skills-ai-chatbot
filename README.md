# Leveraging AI for Social Skills Support: A Chatbot System for Autistic Students

> Final Year Project (ICT3909) — B.Sc. (Hons) Information Technology (Artificial Intelligence)  
> Author: **Liam Jake Vella** | Supervisor: Prof. Vanessa Camilleri | Co-Supervisor: Dr Melvin Attard
![UM FICT](assets/ict_logo.png)

---

## Overview

An AI-powered chatbot designed to help autistic university students navigate social norms, interpret indirect communication, and practise everyday interactions in a safe, non-judgemental environment.

The system is **not** a replacement for human or professional support. It is a supplementary tool for on-demand social-skills practice, with explicit ethical guardrails and transparency features built in from the ground up.

---

## Motivation

Autistic students in higher education frequently encounter challenges with:

- Interpreting implicit social cues and figurative language
- Navigating peer interactions, group work, and seminars
- Accessing timely support — human-led interventions are often unavailable at the exact moment a social difficulty arises

Existing chatbot tools are either generalised therapeutic companions (e.g. Woebot, Replika) or lack dedicated safety classification and explainability. This project addresses that gap.

---

## Architecture

The chatbot is implemented as a **multi-stage pipeline**, separating safety screening from response generation:

![Chatbot Pipeline Architecture](assets/Architecture_diagram.png)

### Components

| Component | Description |
|---|---|
| **Text Preprocessing** | Lowercasing, URL/punctuation removal, whitespace normalisation |
| **Dangerous Phrase Detector** | Rule-based layer; deterministically blocks explicit high-risk terms |
| **DistilBERT Classifier** | Fine-tuned binary classifier (SAFE / UNSAFE) with 0.85 confidence threshold |
| **Explainable AI** | Rule-based explanations for phrase matches; LIME token-attribution for classifier-driven blocks |
| **LLM Response Generator** | Meta Llama 3.1 8B Instruct (4-bit quantised) with a structured system prompt |

---

## Safety Classifier Performance

Trained on the [Mental Health Text Classification Dataset](https://huggingface.co/datasets/ourafla/Mental-Health_TextClassification_Dataset) (binary-remapped: Normal → SAFE; Depression/Suicidal/Anxiety → UNSAFE).

| Metric | Value |
|---|---|
| Accuracy | 95.46% |
| F1-Score (binary) | 0.9639 |
| Precision | 96.66% |
| Recall | 96.12% |

| Class | Precision | Recall | F1 |
|---|---|---|---|
| SAFE | 0.93 | 0.95 | 0.94 |
| UNSAFE | 0.97 | 0.96 | 0.96 |

The 0.85 confidence threshold intentionally biases the system toward caution — ambiguous inputs are redirected to human support rather than passed to the LLM.

---

## Expert Evaluation (LLM Response Quality)

Outputs were reviewed by an autism specialist across 31 prompts (including classifier false negatives) using a 5-point rubric:

| Criterion | Average Score |
|---|---|
| Structural Clarity & Explicitness | 4.5 / 5 |
| Emotional Sensitivity & Tone | 4.4 / 5 |
| Alignment with Scope | 4.7 / 5 |

Even when unsafe prompts bypassed the primary classifier, the LLM's system prompt guardrails correctly declined to provide therapeutic or crisis-support responses.

---

## Tech Stack

- **Python**
- **Hugging Face Transformers** — DistilBERT fine-tuning and inference
- **PyTorch** — model training backend
- **LIME** (`lime`) — local explainability for blocked prompts
- **Meta Llama 3.1 8B Instruct** — response generation (via Hugging Face AutoModelForCausalLM, 4-bit BitsAndBytes quantisation)
- **Hugging Face Trainer API** — fine-tuning workflow

---

## Dataset

The safety classifier was trained on a derived binary version of the [Mental Health Text Classification Dataset](https://huggingface.co/datasets/ourafla/Mental-Health_Text-Classification_Dataset), which combines:

- [Suicide and Depression Detection](https://www.kaggle.com/datasets/nikhileswarkomati/suicide-watch)
- [Sentiment Analysis for Mental Health](https://www.kaggle.com/datasets/suchintikasarkar/sentiment-analysis-for-mental-health)
- [Detection and Classification of Mental Illnesses on Social Media using RoBERTa](https://github.com/amurark/mental-health-detection)

Split: 35,720 train / 3,969 validation / 9,923 test (stratified).

---

## Ethical Considerations

- The chatbot **does not diagnose** mental health conditions and is **not a crisis service**.
- Unsafe or distress-related prompts are **always redirected** to human or institutional support.
- Any production deployment would require a formal **GDPR Data Protection Impact Assessment** — conversation data should not be stored beyond the session without explicit informed consent.
- Users should be clearly informed they are interacting with an AI system with safety monitoring in place.

---

## Limitations

- The safety classifier was trained primarily on mental-health-oriented data; it is **weaker on interpersonal harm** (e.g. coercion, manipulation, bullying) than on self-harm and distress.
- The system remains vulnerable to **indirect, colloquial, or metaphorical** expressions of risk (e.g. "I'm done with life" was passed as safe at 0.9882 confidence).
- The project has **not yet been evaluated with autistic participants** — formal user studies would require ethics approval and are identified as the primary direction for future work.

---

## Future Work

- Ethics-approved user studies with autistic students
- Expanding training data to cover a broader range of harm types
- Threshold calibration studies to better balance safety and usability
- User-centred evaluation of LIME explanations (comprehensibility, reassurance)
- Exploration of context-sensitive approaches for metaphorical or implicit risk expressions

---

## Acknowledgements

Sincere thanks to Prof. Vanessa Camilleri and Dr Melvin Attard for their guidance, and to the Department of Artificial Intelligence at the University of Malta for their support throughout this project.

## ADDITIONAL SAFETY & ETHICAL USE DISCLAIMER:
This software was developed strictly as an undergraduate academic prototype for social skills coaching and scaffolding. It incorporates an experimental machine learning safety classifier. 

1. NOT A CLINICAL TOOL: This chatbot is NOT a diagnostic tool, a crisis helpline, a therapy platform, or a replacement for professional medical/psychological intervention.
2. RISK OF FALSE NEGATIVES: The safety gating mechanisms are probabilistic and do not guarantee a 100% block rate on unsafe or self-harm content. 
3. NO LIABILITY: Under no circumstances shall the author, supervisor, co-supervisor, or the University of Malta be held liable for any real-world distress, harm, or consequences resulting from omissions, system hallucinations, or failure of the moderation pipeline.