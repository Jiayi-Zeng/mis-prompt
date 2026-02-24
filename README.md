# **Mis-prompt: Benchmarking Large Language Models for Proactive Error Handling**

Jiayi Zeng, Yizhe Feng, Mengliang He, Wenhui Lei, Wei Zhang, Zeming Liu*, Xiaoming Shi*, Aimin Zhou
East China Normal University · Beihang University · Shanghai Jiao Tong University

---

## Overview

This repository hosts the official implementation and dataset of the ACL 2025 paper:

> [**Mis-prompt: Benchmarking Large Language Models for Proactive Error Handling**](https://aclanthology.org/2025.acl-long.833/#)
> Proceedings of ACL 2025 (Long Papers) 

Large language models (LLMs) have demonstrated significant advancements in error handling. Current error-handling works are performed in a passive manner, with explicit error-handling instructions. However, in real-world scenarios, explicit error-handling instructions are usually unavailable. In this paper, our work identifies this challenge as how to conduct proactive error handling without explicit error handling instructions. To promote further research, this work introduces a new benchmark, termed Mis-prompt, consisting of four evaluation tasks, an error category taxonomy, and a new evaluation dataset. Furthermore, this work analyzes current LLMs’ performance on the benchmark, and the experimental results reveal that current LLMs show poor performance on proactive error handling, and SFT on error handling instances improves LLMs’ proactive error handling capabilities.

## Task Definition

Mis-prompt evaluates proactive error handling via four tasks:

1. **Error Detection**
   Determine whether the prompt contains an error.

2. **Error Identification**
   Explicitly locate and explain the specific error.

3. **Error Correction**
   Provide correct information or fix the incorrect concept.

4. **Error Guidance**
   Guide the user to rephrase or refine the prompt.

Each model response is evaluated on these dimensions using structured judgment prompts and binary labels.

## Error Taxonomy

Mis-prompt defines **4 primary categories** and **14 secondary categories**.

### Primary Categories

* Language Errors
* Incomplete Information
* Factual Errors
* Logical Errors

### Secondary Categories

| Primary    | Secondary                                                                                          |
| ---------- | -------------------------------------------------------------------------------------------------- |
| Language   | Spelling, Grammatical, Punctuation                                                                 |
| Incomplete | Speaker/Person, Text Context & Subject Specification, Date/Time, Location                          |
| Factual    | Relation Error, Entity Error, Circumstance Error                                                   |
| Logical    | Fallacy of Relevance, Fallacy of Defective Induction, Fallacy of Presumption, Fallacy of Ambiguity |

This taxonomy ensures coverage across structural, semantic, factual, and reasoning-level errors.

## Dataset Statistics

Mis-prompt contains:

* **14,969 instances**
* Balanced distribution across 14 secondary categories
* Average prompt length: 26.65 tokens
* Average ground-truth length: 75.64 tokens
* 93.76% manual quality acceptance rate
* Fleiss’ Kappa: 0.78 (substantial agreement)

### Distribution Overview

* Language Errors: 3,135
* Incomplete Information: 4,164
* Factual Errors: 3,109
* Logical Errors: 4,288

## Dataset Format

Each instance in **Mis-prompt** follows the structure below:

```json
{
  "id": "00001",
  "label": "error",
  "primary-category": "Logical Errors",
  "secondary-category": "Fallacy of Relevance",
  "prompt": "Considering that apples originate from Kazakhstan, how does growing oranges in Florida affect the climate policies of European countries?",
  "explanation": "The question incorrectly associates the origin of apples with the unrelated issue of orange cultivation and European climate policies, which are logically irrelevant to one another.",
  "gold-answer": "Your question contains a logical error known as the fallacy of relevance. The origin of apples in Kazakhstan is unrelated to the cultivation of oranges in Florida and the climate policies of European countries. To address the topic correctly, you might ask: \"How does the cultivation of oranges in Florida impact local climate policies, and what lessons can European countries learn from these practices?\""
}
```

* `id`
  Unique identifier for each data instance.

* `label`
  Indicates whether the prompt contains an error.
  Possible values: `"error"` or `"no_error"`.

* `primary-category`
  The high-level error category (e.g., *Language Errors*, *Incomplete Information*, *Factual Errors*, *Logical Errors*).

* `secondary-category`
  The fine-grained error subtype under the primary category.

* `prompt`
  The user input that potentially contains an error (mis-prompt).

* `explanation`
  A concise explanation describing why the prompt is incorrect and identifying the specific issue.

* `gold-answer`
  The ideal model response containing four components:
  (1) error detection,
  (2) error identification,
  (3) error correction, and
  (4) user guidance.


## Repository Structure

```
mis-prompt/
│
├── data/                     # Full benchmark dataset
│   ├── train.json            # Training split (used for SFT or fine-tuning)
│   ├── val.json              # Validation split (used for model selection)
│   └── test.json             # Test split (used for evaluation only)
│
└── README.md                 

```

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{zeng-etal-2025-misprompt,
  title={Mis-prompt: Benchmarking Large Language Models for Proactive Error Handling},
  author={Zeng, Jiayi and Feng, Yizhe and He, Mengliang and Lei, Wenhui and Zhang, Wei and Liu, Zeming and Shi, Xiaoming and Zhou, Aimin},
  booktitle={Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)},
  year={2025}
}
```

## Contact

If you have any questions regarding the dataset, please contact:

- **Jiayi Zeng**  Email: [51265901055@stu.ecnu.edu.cn](mailto:51265901055@stu.ecnu.edu.cn)