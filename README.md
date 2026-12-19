# Similarity Search Using Python and ChromaDB

## 📌 Project Overview
This lab demonstrates how to implement semantic similarity search using **Python, ChromaDB, and SentenceTransformers**. Text documents are converted into vector embeddings and stored in a ChromaDB collection. When a user enters a query, the system retrieves the most relevant documents based on semantic similarity.

## 🎯 Objectives
- Integrate ChromaDB with Python.
- Create and manage a ChromaDB collection.
- Generate text embeddings using SentenceTransformers.
- Store documents, IDs, and metadata in the collection.
- Perform similarity searches using query terms.
- Retrieve and display the top matching documents.

## 🛠️ Technologies Used
- Python
- ChromaDB
- SentenceTransformers
- NumPy

## ⚙️ Implementation

### 1. Import Required Libraries
Import the necessary ChromaDB modules and configure the SentenceTransformers embedding function.

### 2. Initialize ChromaDB
- Create a ChromaDB client instance.
- Configure the embedding function.
- Create a collection named `my_grocery_collection`.

### 3. Add Documents to the Collection
- Define sample text documents related to grocery items.
- Assign unique IDs and metadata to each document.
- Add the documents to the ChromaDB collection.
- Generate vector embeddings automatically using SentenceTransformers.

### 4. Perform Similarity Search
Create a function named `perform_similarity_search()` to retrieve documents similar to a given query.

**Example Query:** `apple`

The function retrieves the top three matching documents and displays the corresponding text and similarity/distance information returned by ChromaDB.

## 🔄 Workflow

1. Initialize the ChromaDB client.
2. Configure the SentenceTransformers embedding function.
3. Create the grocery collection.
4. Add grocery-related documents with IDs and metadata.
5. Generate and store vector embeddings.
6. Enter a search query.
7. Retrieve the top three similar documents.
8. Display the search results.

## 📚 Key Concepts Learned
- Vector Embeddings
- Semantic Similarity Search
- ChromaDB Collections
- SentenceTransformers
- Nearest Neighbor Retrieval
- Document Storage and Metadata

## 💡 Applications
- Grocery product search
- Semantic document retrieval
- Product recommendation systems
- Information retrieval
- AI-powered search applications

## 👩‍💻 Author
**Anuksha K**  
M.Tech Data Science  
SRM Institute of Science and Technology

## 📄 License
This project is created for educational and academic purposes.
