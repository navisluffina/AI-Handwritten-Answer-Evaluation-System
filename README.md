# AI-Based Handwritten Answer Evaluation System

## Overview

The AI-Based Handwritten Answer Evaluation System is an intelligent assessment platform that automatically evaluates handwritten student answers using Optical Character Recognition (OCR) and Natural Language Processing (NLP).

The system extracts handwritten text from answer sheets using Microsoft's TrOCR model and compares it with the reference answer using Sentence Transformers and Cosine Similarity. Based on semantic similarity, marks are generated automatically along with feedback.

---

## Problem Statement

Manual evaluation of handwritten answer sheets is time-consuming, subjective, and prone to inconsistencies.

This project aims to automate the evaluation process by:

- Extracting handwritten text accurately
- Understanding answer semantics
- Comparing student answers with model answers
- Generating marks automatically
- Providing meaningful feedback

---

## Features

✅ Handwritten Text Recognition

✅ OCR using TrOCR Transformer Model

✅ Semantic Answer Evaluation

✅ Cosine Similarity-Based Scoring

✅ Automated Mark Generation

✅ Feedback Generation

✅ User-Friendly Evaluation Workflow

---

## System Architecture

Student Answer Image
          │
          ▼
Image Preprocessing
          │
          ▼
      TrOCR OCR
          │
          ▼
   Extracted Text
          │
          ▼
Sentence Transformer
          │
          ▼
 Cosine Similarity
          │
          ▼
 Marks Generation
          │
          ▼
 Feedback Output


## Technology Stack

| Component | Technology |
|------------|------------|
| Programming Language | Python |
| OCR Model | TrOCR |
| NLP Model | Sentence Transformers |
| Similarity Metric | Cosine Similarity |
| Image Processing | OpenCV |
| Deep Learning | PyTorch |
| Development Platform | Google Colab |

---

## Workflow

1. Upload handwritten answer sheet
2. Perform image preprocessing
3. Extract text using TrOCR
4. Generate sentence embeddings
5. Compare with reference answer
6. Calculate cosine similarity score
7. Generate marks
8. Provide feedback

---

## Sample Output

### OCR Output


Machine Learning is a subset of Artificial Intelligence that enables systems to learn from data.


### Similarity Score

Similarity Score : 0.84

### Marks Awarded

Marks : 8.4 / 10

### Feedback

Good answer.
Key concepts are covered.
Additional examples could improve the score.


## Results

- Accurate handwritten text extraction using TrOCR
- Semantic answer comparison using Sentence Transformers
- Automated scoring mechanism
- Reduced manual evaluation effort
- Improved consistency in assessment

---

## Future Enhancements

- Multi-page answer sheet support
- Subject-specific evaluation models
- Rubric-based assessment
- Teacher dashboard
- Student performance analytics
- Cloud deployment


---

## License

This project is developed for educational and research purposes.
