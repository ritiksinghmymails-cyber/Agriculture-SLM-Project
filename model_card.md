# Model Card – Agriculture SLM Project

## 1. Model Overview
This project explores an agriculture-focused farmer query retrieval system using Kisan Call Centre (KCC) data.

## 2. Model Type
- TF-IDF-based information retrieval.
- Multilingual sentence embedding-based retrieval.
- No generative Small Language Model was trained.

## 3. Intended Use
- Retrieve relevant agricultural records for farmer queries.
- Experiment with Hindi and other language queries.
- Support research on agriculture-focused question retrieval.

## 4. Dataset
- Source: Kisan Call Centre (KCC) dataset.
- Original records: 25,566.
- Final records after preprocessing: 21,645.
- Incomplete calls were removed.

## 5. Technologies
- Python and Google Colab
- Pandas and NumPy
- Scikit-learn TF-IDF
- Sentence Transformers
- Cosine Similarity

## 6. Evaluation
- TF-IDF exact answer match: 12.36% on 4,329 test records.
- Multilingual retrieval was experimentally tested.
- Full-test multilingual accuracy was not calculated.

## 7. Limitations and Safety
- Similarity scores do not guarantee answer correctness.
- Retrieved records may contain unrelated or mixed agricultural issues.
- Historical pesticide recommendations must be verified by agricultural experts.
- The system may fail on unsupported or unfamiliar queries.
- It is not a validated farmer advisory system.

## 8. Future Improvements
- Improve crop and disease classification.
- Build a verified 100-item evaluation benchmark.
- Improve multilingual retrieval.
- Add reliable source-grounded answer generation and safety checks.
