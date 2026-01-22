# NLP Lab 4: Core NLP Tasks

## Overview
This project implements fundamental Natural Language Processing tasks as part of a university NLP course lab assignment. The lab explores linguistic patterns in different text domains through POS tagging, Named Entity Recognition, similarity analysis, and dimensionality reduction.

## Features
- **POS Tagging**: Analyze grammatical patterns in Nike marketing copy
- **Named Entity Recognition**: Compare entities in product descriptions vs legal contracts
- **Document Similarity**: TF-IDF + cosine similarity for product recommendations
- **PCA Visualization**: 2D visualization of text data clusters
- **Comparative Analysis**: Marketing language vs legal language

## Dataset
1. **Nike Product Descriptions**: Real product data from Nike
2. **Legal Contracts**: Synthetic legal text for NER practice

## Installation
```bash
pip install spacy scikit-learn pandas numpy matplotlib seaborn
python -m spacy download en_core_web_sm
