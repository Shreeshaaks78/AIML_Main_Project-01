# AIML_Main_Project-01 — Intelligent Invoice Processing System

An invoice processing and document automation mini project developed in **Python** and **Google Colab** to extract invoice details, categorize bills, detect duplicates, and validate totals.

## Project Overview
This notebook builds an automated workflow for handling invoice records—extracting key fields, classifying invoice categories, flagging duplicate entries, and checking arithmetic/total consistency.

## Key Capabilities & Techniques
- **Optical Character Recognition (OCR):** Extracts text from invoice images/documents using Tesseract OCR.
- **Information Extraction:** Combines regular expressions and `spaCy` Named Entity Recognition (NER) to parse invoice fields.
- **Category Classification:** Uses `TF-IDF` vectorization with **Logistic Regression** to classify invoice categories.
- **Validation & Duplicate Detection:** Checks for duplicate invoices and validates line-item/total amounts.

## Tech Stack & Tools
- **Language:** Python
- **Environment:** Google Colab
- **Libraries & Tools:** Tesseract OCR, `spaCy`, `scikit-learn` (TF-IDF, Logistic Regression), regular expressions

## How to Run in Google Colab
1. Open `Invoice_Processing_System.ipynb` in **Google Colab**.
2. Make sure any sample invoice files/datasets are uploaded to the Colab session or mounted via Google Drive (and update paths if needed).
3. Run the cells sequentially from top to bottom (**Runtime** → **Run all**).

## Notes
- Created as part of hands-on AI/ML upskilling and mini-project development.
