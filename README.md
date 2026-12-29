VectorDB — C++ Vector Search Engine with HNSW, RAG & Web UI
A lightweight vector database built with C++17 that combines approximate nearest-neighbor search, multiple indexing strategies, vector similarity metrics, benchmarking, visualization, and Retrieval-Augmented Generation (RAG) through Ollama.

The project provides a browser-based interface and a REST API for inserting vectors, searching for similar items, comparing index performance, and asking questions over ingested documents.
Highlights
- Multiple search strategies
  - HNSW (Hierarchical Navigable Small World) for approximate nearest-neighbor search.
  - KD-Tree for spatial indexing.
  - Brute-force search as a baseline.
- Multiple distance metrics
  - Cosine similarity
  - Euclidean distance
  - Manhattan distance
- Interactive web interface served alongside the C++ backend.
- PCA visualization to explore high-dimensional vectors in a lower-dimensional view.
- Benchmarking to compare search strategies.
- Ollama-powered RAG for document ingestion and question answering.
- REST API for vector and document operations.
Tech Stack
Component	Technology
Core implementation	C++17
HTTP server	httplib.h
Frontend	HTML, CSS, JavaScript
Approximate nearest-neighbor index	HNSW
Other indexing strategies	KD-Tree, Brute Force
Embeddings	Ollama nomic-embed-text
RAG language model	Ollama llama3.2
Project Structure
VectorDB/
├── main.cpp       # C++ backend, vector search and REST API
├── httplib.h      # Header-only HTTP library
├── index.html     # Browser-based user interface
├── README.md      # Project documentation
└── .gitignore
Getting Started
Prerequisites
- A C++17-compatible compiler (GCC, Clang, or MinGW-w64).
- Git.
- Ollama for the RAG features.
Check that your compiler is available:
g++ --version
1. Clone the repository
git clone https://github.com/HrithiKKY/VectorDB.git
cd VectorDB
2. Build the application
With GCC or MinGW-w64:
g++ -std=c++17 -O2 -pthread main.cpp -o vectordb
On Windows with MinGW-w64, you can use:
g++ -std=c++17 -O2 -pthread main.cpp -o vectordb.exe
If your compiler reports a missing system dependency, install the dependency required by your platform and compiler, then rebuild.
3. Run the server
Linux/macOS:
./vectordb
Windows PowerShell:
.\vectordb.exe
Check the application output for the host and port, then open the displayed address in your browser. The default port is determined by the server configuration in main.cpp.
Enable RAG with Ollama
The vector-search API and core indexing features can be explored independently. To use document ingestion and question answering, install and run Ollama.

Pull the embedding and language models:
ollama pull nomic-embed-text
ollama pull llama3.2
Start Ollama if it is not already running, then launch VectorDB. The RAG workflow uses nomic-embed-text to create document embeddings and llama3.2 to generate answers from retrieved context.

The configured embedding model produces 768-dimensional embeddings. Documents are split into overlapping chunks (approximately 250 words), and the RAG flow retrieves the top 3 relevant chunks for question answering.
API Reference
The backend exposes the following REST endpoints:
Method	Endpoint	Purpose
GET	/search	Search for similar vectors
POST	/insert	Insert a vector
DELETE	/delete/:id	Delete a vector by ID
GET	/benchmark	Run search benchmarks
GET	/hnsw-info	Retrieve HNSW index information
POST	/doc/insert	Ingest a document for RAG
GET	/doc/list	List ingested documents
POST	/doc/ask	Ask a question over ingested documents
Example requests
The exact JSON fields expected by each endpoint are defined in main.cpp. Use the browser interface or inspect the route handlers there when constructing API requests.

Search endpoint:
curl "http://localhost:<port>/search"
For endpoints that accept a request body, send JSON with Content-Type: application/json and the fields expected by the corresponding handler in main.cpp.
How It Works
Vector search
Vectors are stored and searched using different indexing approaches:
1. HNSW builds a navigable graph to find approximate nearest neighbors efficiently.
2. KD-Tree partitions the vector space to support spatial search.
3. Brute Force compares the query against every stored vector and provides a baseline for evaluating other methods.
Similarity and distance
The project supports cosine, Euclidean, and Manhattan metrics. The selected metric determines how query and stored vectors are compared.
RAG pipeline
1. A document is submitted through the document-ingestion endpoint.
2. The document is split into overlapping chunks.
3. Ollama's nomic-embed-text model converts chunks into embeddings.
4. Relevant chunks are retrieved for a user's question.
5. The top 3 retrieved chunks are supplied as context to llama3.2.
6. The model generates a context-grounded response.
Benchmarking & Visualization
Use the web interface and /benchmark endpoint to compare the available search approaches. PCA visualization provides a lower-dimensional representation of vectors to make their distribution easier to inspect.

Actual performance depends on dataset size, vector dimensionality, hardware, index configuration, and distance metric.
Configuration Notes
- Check main.cpp for the server's host, port, index parameters, and API request/response formats.
- Ensure Ollama is running and both required models are available before using RAG endpoints.
- Keep embedding dimensions consistent between inserted vectors and query vectors.
- Do not expose the server publicly without adding appropriate authentication and network protections.
Current Scope
This repository is a project implementation intended for experimentation with vector indexing, similarity search, benchmarking, and local RAG workflows. It should not be assumed to provide production-grade persistence, distributed replication, authentication, or high-availability guarantees unless those capabilities are explicitly implemented.
Future Improvements
- Persistent storage and index recovery.
- Configurable HNSW parameters.
- Batch vector insertion and deletion.
- Expanded automated tests.
- API validation, authentication, and observability.
- More detailed benchmark reports.
Contributing
Contributions, bug reports, and suggestions are welcome.
1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request describing the changes.
Author
HrithiKKY

GitHub: https://github.com/HrithiKKY
License
No license has been specified in this repository. Unless a license is added, the project is not explicitly offered for reuse, modification, or distribution under an open-source license.