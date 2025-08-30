# Purchase Order Item Categorization Challenge

**Aajil Accelerate - Data Science & AI Internship**

---

## Table of Contents
1. [Project Overview](#project-overview)  
2.  
3. [Problem Statement](#problem-statement)  
4. [Dataset](#dataset)  
5. [Thought Process & First Approach](#thought-process--first-approach)  
6. [Approach & Methodology](#approach--methodology)  
   - [Approach 1: Translation + Preprocessing](#approach-1-translation--preprocessing)  
   - [Approach 2: Multilingual Preprocessing + Semantic Embeddings](#approach-2-multilingual-preprocessing--semantic-embeddings)  
7. [Categorization](#categorization)  
8. [Analysis & Visualization](#analysis--visualization)  
9. [Challenges & Lessons Learned](#challenges--lessons-learned)  
10. [Future Improvements](#future-improvements)  
11. [Installation & Setup](#installation--setup)  
12. [Usage](#usage)  

---

## Project Overview
This project focuses on categorizing purchase order items from a **messy, multilingual dataset** (English & Arabic) to understand spending patterns and help Aajil optimize credit offerings and risk management.  

The main goals were:  
- Clean and preprocess the data  
- Categorize items accurately  
- Generate insights on spend distribution and patterns  

---



---

## Problem Statement
- Data contains unstructured item names in English and Arabic  
- Task is to categorize items into meaningful groups  
- Explore spend patterns and visualize insights  
- Document thought process, failed attempts, and learnings  

---

## Dataset
- File: `purchase-order-items.xlsx`  
- Columns include `Item Name`, `Quantity`, `Sub Total Bcy`, `Tax ID`, and more  
- Challenges: Missing values, multilingual text, inconsistent formatting  

---

## Thought Process & First Approach

**What was your first approach and why?**  

1. **Understanding the requirements:**  
   - Carefully read the PDF multiple times to fully understand the problem statement, dataset, and expected outputs.  

2. **Initial exploration:**  
   - Opened the Excel file to examine all columns and entries. This helped quickly spot missing data and confusing columns.  

3. **Column analysis:**  
   - **Item Name:** Some entries were missing.  
   - **Item ID vs Product ID:** Initially confusing, I investigated which column was associated with `Item Name`.  
     - Observation: `Item ID` is unique for each purchase order item.  
     - Update: Missing values in `Product ID` and `Item Name` aligned, confirming that `Product ID` is associated with `Item Name`.  

4. **Other columns:**  
   - `Account ID` was identical for all rows, which seemed unusual.  
   - `Tax ID` had mostly identical values but 65 missing entries; I decided to impute these with the most frequent value.  
   - `Project ID` was mostly missing, so I dropped it as it added little value for categorization.  

5. **Handling missing Item Names:**  
   - Initially, I did not drop null values in `Item Name`. My plan was to use other features to support categorization and later decide whether to include or exclude these rows.  

**Summary:**  
This step helped me understand the structure, missing values, and relationships in the dataset, guiding my next steps in preprocessing, multilingual handling, and categorization.

---

## Approach & Methodology

### Approach 1: Translation + Preprocessing
- **Idea:** Translate Arabic item names to English to simplify preprocessing  
- **Implementation:** Used Google Translate API (initial attempt), then DeepL API  
- **Challenges:**  
  - API limits on thousands of rows  
  - Async translation errors  
  - DeepL free plan restricted requests  
- **Conclusion:** Translation approach is not scalable for large datasets  

---

### Approach 2: Multilingual Preprocessing + Semantic Embeddings
- **Idea:** Avoid translation, handle both English & Arabic natively  
- **Preprocessing:**  
  - Normalize English text (lowercase, punctuation removal)  
  - Normalize Arabic text using `arabic_reshaper` + Bidi algorithm (`get_display`)  
  - Tokenize English using NLTK and Arabic using CAMeL Tools  

- **Categorization:**  
  - Rule-based approach initially tried but failed for scalability & Arabic  
  - **Final approach:** Semantic embeddings using `SentenceTransformer` (multilingual model `distiluse-base-multilingual-cased-v1`)  
  - Cluster embeddings using KMeans to generate logical groups  

- **Reasoning:**  
  - Multilingual model handles English & Arabic without translation  
  - Avoids manual tokenization and keyword dictionary limitations  

---

## Categorization
- **Rule-based:** Simple keyword matching (cement, steel, pipes, wood, paint)  
- **Limitation:** Not scalable, fails on Arabic & spelling errors  
- **Semantic Embedding + Clustering:**  
  - Generates embeddings for item names  
  - KMeans clustering groups items into 8 clusters  
  - Produces more accurate and scalable categorization  

---

## Analysis & Visualization
- **t-SNE 2D plot:** Visualized clusters  
- **WordCloud:** Identified repetitive words per cluster  
- Observations: Some clusters with Arabic text need further fine-tuning for better separation  

---

## Challenges & Lessons Learned
- Translating Arabic text at scale is limited by API restrictions  
- Rule-based methods are simple but not scalable  
- Semantic embeddings handle multilingual text more effectively  
- Preprocessing Arabic text requires reshaping and Bidi handling  
- Iterative approach helped identify practical trade-offs  

---

## Future Improvements
- Implement **LLM-based classification** for more accurate categorization  
- Enhance Arabic WordCloud visualization  
- Build a **production-ready pipeline** for large datasets  
- Automate cluster labeling based on item names  

---

## Installation & Setup
```bash
# Clone the repository
git clone <repo-link>

# Navigate to project folder
cd PurchaseOrderCategorization

# Install dependencies
pip install -r requirements.txt

