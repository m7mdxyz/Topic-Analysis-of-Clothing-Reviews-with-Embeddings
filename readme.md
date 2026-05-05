# Topic Analysis of Clothing Reviews with Embeddings

## Project Overview
This project is part of the **Associate AI Engineer for Developers** Career Track on **DataCamp**. It focuses on analyzing customer feedback from the "Women's Clothing E-Commerce Reviews" dataset to gain deeper insights into customer sentiments.

By leveraging the **OpenAI API** and **Vector Databases**, the project demonstrates how to process text data, categorize feedback into key themes, and perform semantic similarity searches for practical business applications in the e-commerce industry.

## Key Objectives
The project follows a structured workflow to extract value from unstructured text:

*   **Generating Embeddings**: Converting raw customer review text into high-dimensional vector representations using OpenAI's `text-embedding-3-small` model.
*   **Dimensionality Reduction & Visualization**: Applying **t-SNE** to reduce complex embeddings into a 2D space, allowing for a visual map of review sentiments.
*   **Feedback Categorization**: Identifying specific themes like *quality*, *fit*, *style*, and *comfort* by measuring the distance between review embeddings and topic vectors.
*   **Similarity Search System**: Implementing a search function using **ChromaDB** to find the top 3 most similar reviews to a given input, enabling personalized customer service.

## Tech Stack
*   **Language**: Python
*   **AI/ML**: OpenAI API (Embeddings), Scikit-learn (t-SNE)
*   **Vector Database**: ChromaDB
*   **Data Analysis**: Pandas, NumPy
*   **Visualization**: Matplotlib

## Learning Outcomes
*   Understanding the transition from keyword-based search to **Semantic Search**.
*   Managing and querying data in a **Vector Database**.
*   Visualizing high-dimensional AI data to uncover underlying feedback themes.

---
*Note: This project was completed as part of professional training on DataCamp. The environment was pre-configured with the necessary API tokens and datasets.*