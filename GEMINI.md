# GEMINI.md - Project Context for AI Assistant

This document provides a comprehensive overview of the `ai-dial-rag-advanced` project, intended to serve as instructional context for AI assistants.

## Project Overview

The `ai-dial-rag-advanced` project is a Python implementation of a Retrieval-Augmented Generation (RAG) system. Its primary purpose is to provide assistance by answering questions related to a microwave manual. The system leverages PostgreSQL with the `pgvector` extension for efficient vector embeddings storage and similarity search, and integrates with the DIAL API for generating both text embeddings and chat completions.

The project demonstrates a complete RAG pipeline, encompassing:
1.  **Retrieval:** Finding relevant text chunks from a knowledge base using vector similarity.
2.  **Augmentation:** Combining retrieved context with user questions to form structured prompts.
3.  **Generation:** Utilizing a Large Language Model (LLM) via the DIAL API to generate accurate answers based on the provided context.

**Key Technologies:**
*   **Python 3.11+**: The core programming language.
*   **PostgreSQL with pgvector**: For storing text chunks and their vector embeddings, and performing similarity searches.
*   **DIAL API**: For generating embeddings (e.g., `text-embedding-005`) and chat completions (e.g., `gpt-4o`).
*   **Docker and Docker Compose**: For containerizing the PostgreSQL database.

## Building and Running

### Requirements
*   Python 3.11+
*   Docker and Docker Compose
*   pip

### Setup Instructions

1.  **Install Python Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Set DIAL API Key:**
    Obtain a DIAL API key from [https://support.epam.com/ess?id=sc_cat_item&table=sc_cat_item&sys_id=910603f1c3789e907509583bb001310c](https://support.epam.com/ess?id=sc_cat_item&table=sc_cat_item&sys_id=910603f1c3789e907509583bb001310c).
    Set the `DIAL_API_KEY` environment variable or update `task/_constants.py` directly.

3.  **Start PostgreSQL with pgvector:**
    ```bash
    docker-compose up -d
    ```
    This command starts a PostgreSQL instance on port `5433` with the `pgvector` extension enabled. The database is initialized using `init-scripts/init.sql`.

4.  **Run the Application:**
    Execute the main application file:
    ```bash
    python task/app.py
    ```
    The application will prompt you to load the microwave manual into the vector database.

## Development Conventions

### Application Architecture

The RAG system is structured around a three-step process:
1.  **Retrieval**: Utilizes vector similarity search (cosine or Euclidean distance) on stored embeddings to find relevant document chunks based on the user's query.
2.  **Augmentation**: Constructs a detailed prompt for the LLM by embedding the retrieved context alongside the user's original question.
3.  **Generation**: Sends the augmented prompt to the DIAL chat completion API to generate a coherent and contextually relevant answer.

### Database Schema

The `pgvector` enabled PostgreSQL database uses the following schema for the `vectors` table:

```sql
CREATE TABLE vectors (
    id SERIAL PRIMARY KEY,
    document_name VARCHAR(64),
    text TEXT NOT NULL,
    embedding VECTOR(1536)
);
```

### Similarity Search

The system supports two primary distance metrics for similarity search:
*   **Cosine Distance (`<=>` operator)**: Measures the angle between two vectors.
*   **Euclidean Distance (`<->` operator)**: Measures the straight-line distance between two vectors.

### Key Configuration Parameters

The following parameters, primarily found and configurable within `task/app.py` and `task/embeddings/text_processor.py`, are crucial for optimizing RAG performance:
*   `chunk_size`: Size of text chunks (default: 150, recommended: 300).
*   `overlap`: Character overlap between chunks (default: 40).
*   `top_k`: Number of top relevant chunks to retrieve during retrieval (default: 5).
*   `min_score`: Similarity threshold for filtering retrieved chunks (range: 0.1-0.99, default: 0.5).
*   `dimensions`: Dimensionality of the embeddings (1536 for OpenAI models, used by DIAL).

### Core Files and Their Responsibilities

*   `task/_constants.py`: Stores API keys and other global constants, primarily reading `DIAL_API_KEY` from environment variables.
*   `task/app.py`: The main entry point for the RAG application, coordinating the retrieval, augmentation, and generation steps. It initializes clients, handles user input, and manages the conversation flow.
*   `task/embeddings/embeddings_client.py`: Provides the `DialEmbeddingsClient` class for making requests to the DIAL embeddings API and parsing responses.
*   `task/embeddings/text_processor.py`: Contains the `TextProcessor` class responsible for managing the text processing pipeline, including chunking, embedding generation, database storage, and similarity search against the PostgreSQL `pgvector` database.
*   `task/chat/chat_completion_client.py`: Handles communication with the DIAL chat completion API.
*   `task/utils/text.py`: Contains utility functions, specifically for text chunking.
*   `init-scripts/init.sql`: SQL script for initializing the PostgreSQL database schema.
*   `docker-compose.yml`: Defines the Docker services, including the PostgreSQL database.

## Troubleshooting

Common issues and their resolutions are detailed in the `README.md`. These include database connection errors, missing API keys, LLM connection problems (VPN required), and embedding dimension mismatches.

This `GEMINI.md` provides a foundational understanding of the `ai-dial-rag-advanced` project, its components, and operational procedures, enabling effective interaction and task execution by an AI assistant.