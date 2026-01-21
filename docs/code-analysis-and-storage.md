# Code Analysis and Vector Storage Documentation

This document outlines how the application analyzes source code and stores it in a vector database for semantic search and retrieval.

## Overview

The code analysis system is designed to index a codebase by breaking it down into manageable chunks, generating embeddings for those chunks, and storing them in a vector database. This allows for efficient semantic search and context retrieval.

The process consists of the following main stages:
1.  **Scanning**: Traversing the directory structure to find relevant files.
2.  **Parsing**: Analyzing file content and splitting it into code blocks.
3.  **Embedding**: Converting text blocks into vector representations.
4.  **Storage**: Persisting vectors and metadata in a vector database.

## 1. Scanning (`DirectoryScanner`)

The `DirectoryScanner` service is responsible for discovering files to be indexed.

*   **Recursion**: It recursively traverses the workspace directory.
*   **Filtering**:
    *   **Ignore Patterns**: Uses `.rooignore` (and standard `.gitignore` logic) to exclude files and directories.
    *   **Extensions**: Only files with supported extensions (defined in `scannerExtensions`) are processed.
    *   **File Size**: Large files (exceeding `MAX_FILE_SIZE_BYTES`) are skipped.
*   **Change Detection**: It calculates SHA-256 hashes of file contents and compares them with a cache (`CacheManager`). Only new or modified files are re-processed. Unchanged files are skipped to save resources.
*   **Concurrency**: Uses `p-limit` to manage concurrent file processing, preventing system overload.

## 2. Parsing (`CodeParser`)

The `CodeParser` service transforms raw file content into structured `CodeBlock` objects.

*   **Tree-sitter**: It utilizes `web-tree-sitter` for robust, language-aware parsing. This ensures that code is split along logical boundaries (e.g., functions, classes) rather than arbitrary lines.
*   **Language Support**: Dynamically loads `tree-sitter` parsers based on file extensions.
*   **Chunking Strategy**:
    *   **Semantic Chunking**: Attempts to create blocks based on syntax tree nodes (e.g., function definitions).
    *   **Size Constraints**: Enforces minimum (`MIN_BLOCK_CHARS`) and maximum (`MAX_BLOCK_CHARS`) block sizes.
    *   **Refinement**: If a node is too large, it recursively processes its children. If leaf nodes are still too large, it falls back to line-based chunking.
    *   **Markdown Handling**: Has specialized logic for parsing Markdown files, splitting by headers and sections.
*   **Output**: Produces `CodeBlock` objects containing:
    *   `content`: The code snippet.
    *   `start_line` / `end_line`: Location in the file.
    *   `type`: Type of the block (e.g., "function_definition").
    *   `identifier`: Name of the entity (if applicable).
    *   `segmentHash`: Unique hash for the block.

## 3. Embedding (`IEmbedder`)

The embedding stage converts text into high-dimensional vectors.

*   **Providers**: The system supports multiple embedding providers via the `IEmbedder` interface:
    *   OpenAI
    *   Ollama
    *   OpenAI Compatible
    *   Gemini
    *   Mistral
    *   Bedrock
    *   Vertex AI
*   **Batching**: Requests are batched to optimize network usage and comply with rate limits.

## 4. Vector Storage (`IVectorStore`)

The vectors and associated metadata are stored in a vector database. The system supports pluggable vector stores via the `IVectorStore` interface.

### Supported Stores

1.  **LanceDB (Local)**:
    *   Used as the default local storage.
    *   Runs embedded within the application.
    *   Stores data in the user's global storage directory.
    *   Uses a `vector` table for data and a `metadata` table for configuration.
2.  **Qdrant**:
    *   Can be used as a remote or local vector database server.
    *   Requires a URL and optional API key.

### Schema

The data is stored with the following schema (exemplified for LanceDB):

| Field | Type | Description |
| :--- | :--- | :--- |
| `id` | String | Unique identifier for the point (UUID v5 based on content hash). |
| `vector` | Float[] | The embedding vector. |
| `filePath` | String | Relative path to the source file. |
| `codeChunk` | String | The actual text content of the code block. |
| `startLine` | Integer | Starting line number (1-based). |
| `endLine` | Integer | Ending line number (1-based). |

### Operations

*   **Upsert**: Inserts new vectors or updates existing ones. It ensures idempotency by using deterministic IDs.
*   **Search**: Performs K-Nearest Neighbors (KNN) search using cosine similarity. Supports filtering by `filePath`.
*   **Delete**: Removes vectors associated with specific files (used when files are deleted or modified).

## 5. Orchestration (`CodeIndexManager` & `CodeIndexOrchestrator`)

The entire process is managed by a high-level orchestration layer.

*   **`CodeIndexManager`**: The main entry point and singleton manager. It handles:
    *   Service lifecycle (initialization, disposal).
    *   Configuration updates.
    *   Error recovery.
    *   Coordination between indexing and search services.
*   **`CodeIndexOrchestrator`**: Manages the actual indexing workflow. It coordinates the `DirectoryScanner`, `FileWatcher` (for real-time updates), and `VectorStore`.
*   **`CodeIndexSearchService`**: Handles search queries, abstracting the underlying vector store and embedding generation.

## Architecture Flow

```mermaid
graph TD
    Start[Start Indexing] --> Manager[CodeIndexManager]
    Manager --> Orchestrator[CodeIndexOrchestrator]
    Orchestrator --> Scanner[DirectoryScanner]
    Scanner --> Filter{File Filtered?}
    C -- Yes --> D[Skip]
    C -- No --> E{Changed?}
    E -- No --> D
    E -- Yes --> F[CodeParser]
    F --> G[Tree-sitter Parse]
    G --> H[Chunking]
    H --> I[Batch Blocks]
    I --> J[Embedder]
    J --> K[Generate Vectors]
    K --> L[Vector Store (LanceDB/Qdrant)]
    L --> M[Upsert Vectors]
    M --> N[Update Cache]
```
