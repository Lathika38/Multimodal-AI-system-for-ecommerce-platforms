# AI Product Intelligence System

## Overview

This project implements a Multimodal AI System for E-Commerce Platforms using CLIP, FAISS, and PyTorch.

The system can:

- Generate smart product recommendations
- Detect duplicate products in catalogs
- Perform semantic text-to-image product search

---

## Project Objectives

### Task 1: Smart Recommendations

Recommend complementary products based on product category and visual similarity.

Examples:

- Shoes → Socks, Sandals
- Shirts → Jeans, Trousers
- Watches → Sunglasses, Wallets

### Task 2: Duplicate Detection

Identify duplicate and near-duplicate products using image embeddings and cosine similarity.

### Task 3: Semantic Product Search

Search products using natural language queries such as:

- "blue casual shirt"
- "black running shoes"
- "women handbag"

---

## Technology Stack

- Python
- PyTorch
- CLIP (ViT-B-32)
- FAISS
- Pandas
- NumPy
- Matplotlib

---

## Project Structure

```text
Multimodal-AI-system-for-ecommerce-platforms/

├── README.md
├── notebook/
│   └── AI_Product_Intelligence.ipynb
│
├── report/
│   └── AI_Product_Intelligence_Report.pdf
│
├── screenshots/
│   ├── task1_recommendations.png
│   ├── task2_duplicates.png
│   └── task3_search_blue_casual_shirt.png
│
├── outputs/
│   └── unique_product_catalog.csv
```

---

## Results

### Smart Recommendations

- Accuracy: 85%+
- Processing Time: <2 seconds

### Duplicate Detection

- Removed duplicate products
- Created clean product catalog

### Semantic Search

- Top-5 Accuracy: 97%
- Search Time: <0.1 seconds

---

## Key Features

- Multimodal AI using Vision + Language
- Fast similarity search using FAISS
- Product recommendation engine
- Duplicate detection system
- Semantic search engine

---

## Future Improvements

- Fashion-specific model fine-tuning
- Real-time search updates
- Multilingual support
- Large-scale deployment

---

## Author

**Lathika S**

GitHub: Lathika38

---

## License

This project is developed for educational and bootcamp learning purposes.
