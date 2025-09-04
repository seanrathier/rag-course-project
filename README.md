# RAG (Retrieval-Augmented Generation) Course Project

A comprehensive implementation of Retrieval-Augmented Generation (RAG) systems using LangChain, ChromaDB, and various advanced techniques for document processing, embeddings, and query enhancement.

## 🚀 Features

- **Data Ingestion & Parsing**: Document loading and text processing
- **Vector Embeddings**: Multiple embedding models and vector storage solutions
- **Vector Stores**: ChromaDB, FAISS implementations
- **Advanced Chunking**: Semantic chunking strategies
- **Hybrid Search**: Dense, sparse search, reranking, and Maximum Marginal Relevance (MMR)
- **Query Enhancement**: Query expansion, decomposition, and HyDE (Hypothetical Document Embeddings)
- **Multi-Modal**: Support for various document types including PDFs
- **LangGraph**: State management and workflow orchestration
- **Elasticsearch**: Full-text search capabilities

## 📁 Project Structure

```
├── 0-DataIngestParsing/           # Document loading and text processing
├── 1-VectorEmbeddingsAndDatabase/ # Embedding models and vector databases
├── 2-VectorStore/                 # ChromaDB and FAISS implementations
├── 3-AdvancedChunking/           # Semantic chunking techniques
├── 4-HybridSearchStrategies/     # Dense/sparse search and reranking
├── 5-QueryEnhancements/          # Query optimization techniques
├── 6-MultiModel/                 # Multi-modal document processing
├── 7-LangGraphBasics/            # Workflow orchestration
├── Elastic/                      # Elasticsearch integration
├── sample_data/                  # Sample documents for testing
├── requirements.txt              # Python dependencies
└── main.py                       # Main application entry point
```

## 🛠️ Installation

### Prerequisites

- Python 3.11+
- Git

### Setup

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd Rag
   ```

2. **Create and activate virtual environment**

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env file with your API keys
   ```

### Required Environment Variables

Create a `.env` file with the following variables:

```env
OPENAI_API_KEY=your_openai_api_key_here
# Add other API keys as needed
```

## 🚦 Quick Start

### 1. Data Ingestion

```python
# Load and process documents
from langchain.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

loader = TextLoader("sample_data/doc_0.txt")
documents = loader.load()

splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = splitter.split_documents(documents)
```

### 2. Create Vector Store

```python
from langchain_community.vectorstores import Chroma
from langchain_huggingface import HuggingFaceEmbeddings

embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
vectorstore = Chroma.from_documents(chunks, embeddings)
```

### 3. Query the System

```python
query = "What is machine learning?"
docs = vectorstore.similarity_search(query, k=3)
for doc in docs:
    print(doc.page_content)
```

## 📚 Notebooks Overview

### Core Components

- **`0-DataIngestParsing/1-dataingestion.ipynb`**: Document loading and preprocessing
- **`1-VectorEmbeddingsAndDatabase/embedding.ipynb`**: Embedding models setup
- **`2-VectorStore/1-chromadb.ipynb`**: ChromaDB integration
- **`2-VectorStore/2-faiss.ipynb`**: FAISS vector store

### Advanced Techniques

- **`3-AdvancedChunking/semantic_chunking.ipynb`**: Semantic text chunking
- **`4-HybridSearchStrategies/1-densesparse.ipynb`**: Hybrid search implementation
- **`4-HybridSearchStrategies/2-reranking.ipynb`**: Result reranking
- **`4-HybridSearchStrategies/3-maximum_marginal_relevance.ipynb`**: MMR implementation

### Query Enhancement

- **`5-QueryEnhancements/query_expansion.ipynb`**: Query expansion techniques
- **`5-QueryEnhancements/query_decomposition.ipynb`**: Complex query decomposition
- **`5-QueryEnhancements/HyDE.ipynb`**: Hypothetical Document Embeddings

### Specialized Features

- **`6-MultiModel/multi_model.ipynb`**: Multi-modal document processing
- **`7-LangGraphBasics/`**: Workflow orchestration with LangGraph
- **`Elastic/basic_search.ipynb`**: Elasticsearch integration

## 🔧 Configuration

### Embedding Models

The project supports various embedding models:

- **HuggingFace**: `all-MiniLM-L6-v2`, `all-mpnet-base-v2`
- **OpenAI**: `text-embedding-ada-002`

### Vector Stores

- **ChromaDB**: Persistent vector storage with metadata
- **FAISS**: High-performance similarity search
- **Elasticsearch**: Full-text and vector search

## 🚨 Troubleshooting

### Common Issues

1. **OpenAI API Key not found**

   - Ensure `.env` file is in the root directory
   - Check that `python-dotenv` is installed

2. **ChromaDB dimension mismatch**

   - Delete existing `chroma_db` directories
   - Ensure consistent embedding models

3. **Package deprecation warnings**
   - Update to latest package versions
   - Use warning filters for development

### Dependencies

If you encounter package conflicts:

```bash
pip install --upgrade langchain-community langchain-chroma
pip install ddgs  # For DuckDuckGo search
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- LangChain community for the excellent framework
- HuggingFace for pre-trained models
- ChromaDB for vector storage solutions
- OpenAI for embedding and language models

## 📞 Support

If you encounter any issues or have questions:

1. Check the troubleshooting section
2. Review the notebook examples
3. Open an issue on GitHub

---

**Happy coding! 🚀**
