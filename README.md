
# VectorDB — A Vector Database Built from Scratch in C++

A hands-on C++ implementation of a vector database with a browser-based dashboard. It combines three nearest-neighbour search algorithms — **HNSW, KD-Tree, and Brute Force** — with a document embedding and Retrieval-Augmented Generation (RAG) pipeline powered by local AI models through Ollama.

## 🚀 Features

- **Three Search Algorithms:** HNSW, KD-Tree, and Brute Force.
- **Three Distance Metrics:** Cosine Similarity, Euclidean Distance, and Manhattan Distance.
- **Demo Dataset:** 20 semantic vectors with 16 dimensions across CS, Math, Food, and Sports.
- **PCA Visualization:** Visualize semantic vector clusters in a 2D scatter plot.
- **Real Document Embeddings:** Generate 768-dimensional embeddings using `nomic-embed-text`.
- **Document Chunking:** Automatically split long documents into overlapping 250-word chunks.
- **RAG Pipeline:** Retrieve relevant document chunks and generate answers using a local LLM.
- **REST API:** Insert, delete, search, benchmark, and manage documents.
- **Local AI:** Run embedding and text-generation models through Ollama.

## 🏗️ Architecture

### Document Embedding Pipeline

```text
       Input Document
             |
             v
      Text Chunking
             |
             v
    Ollama Embedding Model
      (nomic-embed-text)
             |
             v
      768D Embeddings
             |
             v
        HNSW Index
             |
             v
       Stored Vectors
```

### RAG Pipeline

```text
       User Question
             |
             v
    Generate Question Embedding
             |
             v
       HNSW Search
             |
             v
    Retrieve Relevant Chunks
             |
             v
      Ollama LLM
        (llama3.2)
             |
             v
       AI Generated Answer
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| C++17 | Backend and search algorithms |
| HNSW | Approximate nearest-neighbour search |
| KD-Tree | Spatial partitioning and search |
| Brute Force | Exact vector search |
| Ollama | Local AI model execution |
| nomic-embed-text | Text embeddings |
| llama3.2 | Answer generation |
| HTML, CSS, JavaScript | Frontend dashboard |
| cpp-httplib | HTTP server and REST API |

## 📋 Requirements

- Windows 10/11
- MSYS2 with GCC compiler
- Git
- Ollama
- Recommended: 8 GB RAM or more

## ⚙️ Installation and Setup

### 1. Install MSYS2

Download MSYS2:

https://www.msys2.org/

Open the **MSYS2 UCRT64** terminal and execute:

```bash
pacman -Syu
```

If required, reopen the terminal and install GCC:

```bash
pacman -S mingw-w64-ucrt-x86_64-gcc
```

Add this directory to Windows Environment Variables → Path:

```text
C:\msys64\ucrt64\bin
```

Verify installation in PowerShell:

```powershell
g++ --version
```

### 2. Install Git

Download:

https://git-scm.com/download/win

Verify:

```powershell
git --version
```

### 3. Install Ollama

Download:

https://ollama.com/

Pull the required AI models:

```powershell
ollama pull nomic-embed-text
ollama pull llama3.2
```

Verify:

```powershell
ollama list
```

### 4. Clone the Repository

```powershell
git clone https://github.com/HrithiKKY/VectorDB
cd VectorDB
```


### 5. Compile the C++ Server

```powershell
g++ -std=c++17 -O2 main.cpp -o db -lws2_32
```

This generates `db.exe`.

### 6. Run the Application

Start Ollama if it is not already running:

```powershell
ollama serve
```

Open another PowerShell terminal inside the project folder:

```powershell
.\db.exe
```

Open your browser:

```text
http://localhost:8080
```

## 💻 Dashboard Features

### 1. Vector Search

- Search semantic concepts such as `binary tree`, `sushi`, `basketball`, and `calculus`.
- Select HNSW, KD-Tree, or Brute Force.
- Choose a distance metric.
- View nearest-neighbour search results.
- Compare execution performance across all three algorithms.

### 2. Document Embedding

- Enter a document title.
- Paste document text.
- Generate real 768-dimensional embeddings.
- Automatically split long documents into overlapping chunks.
- Store embeddings in the document HNSW index.

### 3. AI Question Answering

- Ask questions about uploaded documents.
- Convert questions into embeddings.
- Retrieve the three most relevant chunks by default.
- Pass retrieved context to the local LLM.
- Generate answers using RAG.
- Inspect retrieved context through context chips.

## 🔌 REST API Reference

Base URL:

```text
http://localhost:8080
```

### Demo Vector Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/search` | Search nearest vectors |
| POST | `/insert` | Insert a vector |
| DELETE | `/delete/:id` | Delete a vector |
| GET | `/items` | List vectors |
| GET | `/benchmark` | Compare algorithms |
| GET | `/hnsw-info` | View HNSW graph statistics |
| GET | `/stats` | Database statistics |

### Document and RAG Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/doc/insert` | Embed and store documents |
| GET | `/doc/list` | List stored documents |
| DELETE | `/doc/delete/:id` | Delete a document chunk |
| POST | `/doc/ask` | Retrieve context and generate an answer |
| GET | `/status` | Check Ollama status |

### Example: Vector Search

```bash
curl "http://localhost:8080/search?v=0.9,0.8,0.7,0.6,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1,0.1&k=3&metric=cosine&algo=hnsw"
```

### Example: Ask AI

```powershell
curl.exe -X POST http://localhost:8080/doc/ask `
  -H "Content-Type: application/json" `
  -d '{"question":"What is dynamic programming?","k":3}'
```

## 🧠 Search Algorithms Explained

### 1. HNSW (Hierarchical Navigable Small World)

HNSW uses a multilayer graph structure for approximate nearest-neighbour search.

- Nodes are organized into multiple layers.
- Upper layers contain fewer connections.
- Lower layers contain more connections.
- Search starts at the top and progressively moves towards the nearest candidates.
- Uses graph traversal and priority queues.

### 2. KD-Tree (K-Dimensional Tree)

KD-Tree recursively divides multidimensional space into smaller regions.

- Each node splits data along a particular dimension.
- Searches use distance-based pruning.
- Works particularly well for lower-dimensional data.
- Performance can degrade as dimensionality increases.

### 3. Brute Force Search

Brute Force compares the query vector against every stored vector.

- Calculates distances for all vectors.
- Provides exact nearest-neighbour results.
- Simple and reliable baseline.
- Computational cost increases with dataset size.

### Algorithm Comparison

| Algorithm | Search Type | Main Advantage |
|---|---|---|
| HNSW | Approximate | Fast graph-based search |
| KD-Tree | Exact | Efficient spatial partitioning in suitable dimensions |
| Brute Force | Exact | Simple and accurate baseline |

Actual performance depends on dataset size, dimensions, parameters, and hardware.

## 📁 Project Structure

```text
VectorDB/
│
├── main.cpp
│   └── C++ backend, search algorithms, REST API and RAG
│
├── httplib.h
│   └── HTTP server library
│
├── index.html
│   └── Frontend dashboard and visualizations
│
└── README.md
    └── Project documentation
```

## 🔧 Troubleshooting

| Problem | Solution |
|---|---|
| `g++: command not found` | Add MSYS2 UCRT64 bin to Windows Path |
| Undefined reference to WSA | Compile with `-lws2_32` |
| Ollama OFFLINE | Start Ollama using `ollama serve` |
| Embedding is slow | Allow the model to load on first use |
| Port 8080 already in use | Check the process using `netstat -ano \| findstr 8080` |
| LLM responses are slow | Consider using the smaller `llama3.2:1b` model |

### Optional: Smaller LLM

```powershell
ollama pull llama3.2:1b
```

Change the generation model in `main.cpp`:

```cpp
std::string genModel = "llama3.2:1b";
```

Recompile and restart the application.

## 🎯 Learning Objectives

This project demonstrates practical concepts in:

- Data Structures and Algorithms
- Graph-based search
- Multidimensional indexing
- Vector embeddings
- Approximate Nearest Neighbour (ANN) search
- REST API development
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Local AI deployment

## 📜 License

MIT License.
