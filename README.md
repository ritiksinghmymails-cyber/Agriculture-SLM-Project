# Agriculture SLM Project

## Project Overview
This project explores an agriculture-focused farmer query retrieval system using Kisan Call Centre (KCC) data.

## Objectives
- Clean and preprocess farmer query data.
- Retrieve relevant agricultural information.
- Experiment with TF-IDF-based retrieval.
- Explore multilingual sentence embeddings.
- Evaluate retrieval results and identify limitations.

## Technologies Used
- Python
- Google Colab
- Pandas
- Scikit-learn
- Sentence Transformers
- TF-IDF
- Cosine Similarity

## Dataset
Kisan Call Centre (KCC) farmer query and answer records.

## Project Methodology
1. Dataset loading and preprocessing.
2. Removal of incomplete calls.
3. TF-IDF-based retrieval.
4. Multilingual embedding-based retrieval.
5. Rice/Paddy Blast retrieval experiment.
6. Evaluation and safety analysis.

## Important Note
This project implements and evaluates retrieval-based approaches. A generative Small Language Model has not been trained as part of this work.

## How to Run
1. Open `Agriculture_SLM_Project.ipynb` in Google Colab.
2. Upload the required dataset.
3. Run the notebook cells in sequence.

## Limitations
- Retrieval similarity does not guarantee answer correctness.
- Historical agricultural recommendations require expert verification.
- Multilingual retrieval needs further evaluation.
