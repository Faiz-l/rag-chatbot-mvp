# 🤖 RAG-Based Document Chatbot

**An AI-powered chatbot that answers questions using information retrieved from uploaded documents through Retrieval-Augmented Generation (RAG).**

## 📌 Project Overview

The RAG-Based Document Chatbot is an AI application designed to help users find information from documents without manually searching through multiple files.

Users can upload PDF documents, and the system automatically extracts text, divides it into smaller chunks, generates vector embeddings, and stores them in a FAISS vector database.

When a user asks a question, the system retrieves the most relevant document content and passes it to Google Gemini to generate a context-based answer.

Unlike a traditional chatbot that relies primarily on general AI knowledge, this system uses uploaded documents as its primary knowledge source.

## 🎯 Problem Statement

Finding specific information in large documents can be time-consuming.

Users typically need to:
- Open documents individually.
- Search for relevant pages.
- Read large sections to find specific information.
- Repeat the process across multiple documents.

This project automates that process by providing a conversational interface for document-based question answering.

## ✨ Key Features

### 1. PDF Document Upload
- Upload PDF documents through the application.
- Validate uploaded file formats.
- Automatically process uploaded documents.
- Add extracted content to the knowledge base.

### 2. Document Processing
- Extract text using PyPDF.
- Split documents into smaller chunks.
- Use overlapping chunks to preserve contextual information.
- Maintain document metadata, including filename and page number.

### 3. Vector Embeddings & Storage
- Generate embeddings using Google Generative AI.
- Store document embeddings using FAISS.
- Persist the vector index locally.
- Load previously stored vector indexes.

### 4. Semantic Search
- Search documents based on semantic similarity.
- Retrieve the top three relevant document chunks.
- Provide relevant context to the language model.

### 5. AI-Powered Answer Generation
- Generate answers using Google Gemini 1.5 Flash.
- Use retrieved document content as the primary context.
- Apply context-based prompting to reduce hallucinations.
- Support Urdu and English questions.

### 6. Source References
- Display source document names.
- Include page references when available.
- Help users verify answers against original documents.

### 7. Unknown Question Handling
If the answer cannot be found in the retrieved document context, the chatbot responds:

> Mujhe provided documents mein is question ka relevant answer nahi mila.

This helps reduce unsupported answers.

## 🏗️ System Architecture

The project follows a Retrieval-Augmented Generation architecture.

```mermaid
flowchart TD
    A["User"] --> B["PDF Upload"]
    B --> C["FastAPI Backend"]
    C --> D["PyPDF Document Loader"]
    D --> E["Text Extraction"]
    E --> F["Text Chunking"]
    F --> G["Google Embeddings"]
    G --> H[("FAISS Vector Store")]
    I["User Question"] --> J["Query Processing"]
    J --> K["Semantic Retrieval"]
    H --> K
    K --> L["Top 3 Relevant Chunks"]
    L --> M["Context + Question"]
    M --> N["Google Gemini 1.5 Flash"]
    N --> O["Generated Answer"]
    O --> P["Answer + Source References"]
    P --> Q["Chat Interface"]
```

## 🔄 How It Works

The application operates through two main workflows.

### Document Ingestion Pipeline

1. Admin uploads a PDF document.
2. FastAPI receives and validates the uploaded file.
3. PyPDFLoader extracts document text.
4. RecursiveCharacterTextSplitter divides the text into chunks.
5. Each chunk retains document metadata.
6. Google Generative AI generates embeddings.
7. FAISS stores the embeddings in a persistent local vector index.

<details>
<summary>Chunking Configuration</summary>

| Parameter | Value |
|---|---|
| Chunk Size | 800 characters |
| Chunk Overlap | 150 characters |
| Chunking Strategy | Recursive Character Text Splitting |

</details>

### Question Answering Pipeline

1. User submits a question through the chatbot.
2. The system converts the question into a semantic search query.
3. FAISS retrieves the three most relevant document chunks.
4. Retrieved content is combined with the user's question.
5. Google Gemini generates an answer using the retrieved context.
6. The system returns the answer and source references.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| FastAPI | Backend API framework |
| LangChain | RAG pipeline and LLM integration |
| Google Gemini 1.5 Flash | Answer generation |
| Google Generative AI Embeddings | Text embeddings |
| FAISS | Vector storage and similarity search |
| PyPDF | PDF text extraction |
| RecursiveCharacterTextSplitter | Document chunking |
| Jinja2 | HTML template rendering |
| Uvicorn | ASGI server |
| Python Dotenv | Environment variable management |

## 📡 API Endpoints

The application provides the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Serves the chatbot interface |
| POST | `/api/upload` | Uploads and processes PDF documents |
| POST | `/api/chat` | Accepts questions and returns RAG-generated answers |

### Example: Upload Document

Endpoint:

```http
POST /api/upload
```

Request: Multipart form data containing a PDF file.

Example successful response:

```json
{
    "status": "success",
    "message": "Document successfully processed and added to knowledge base.",
    "total_chunks": 15
}
```

### Example: Ask a Question

Endpoint:

```http
POST /api/chat
```

Request:

```json
{
    "question": "What is the company's annual leave policy?"
}
```

Example response:

```json
{
    "answer": "According to the uploaded document, employees receive annual leave...",
    "sources": [
        "HR Policy.pdf — Page 12"
    ]
}
```

*The response examples are illustrative.*

## 📁 Project Structure

```text
rag-chatbot-mvp/
│
├── data/
│   ├── uploads/
│   └── vectorstore/
│       └── faiss_index/
│
├── src/
│   ├── main.py
│   ├── config.py
│   ├── document_processor.py
│   ├── vector_store.py
│   └── rag_chain.py
│
├── templates/
│   └── index.html
│
├── requirements.txt
├── run.py
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10+
- Git
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/Faiz-l/rag-chatbot-mvp.git
```

```bash
cd rag-chatbot-mvp
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```powershell
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
VECTOR_STORE_DIR=./data/vectorstore
UPLOAD_DIR=./data/uploads
```

**Important:** Never commit your `.env` file or expose your API key on GitHub.

### 5. Run the Application

```bash
python run.py
```

The FastAPI server will start at:

```text
http://127.0.0.1:8000
```

### 6. Access the Application

- Chatbot Interface: http://127.0.0.1:8000
- Swagger API Documentation: http://127.0.0.1:8000/docs
- ReDoc API Documentation: http://127.0.0.1:8000/redoc

## 🧠 Engineering Concepts Demonstrated

This project demonstrates practical AI engineering concepts:

- Retrieval-Augmented Generation (RAG).
- Document ingestion pipelines.
- Text extraction and preprocessing.
- Recursive text chunking.
- Vector embeddings.
- Semantic similarity search.
- Vector database integration.
- Context-based prompt engineering.
- LLM integration using LangChain.
- Persistent vector storage.
- REST API development with FastAPI.
- Source attribution and metadata management.

## 🔮 Future Improvements

- Support for Word and text documents.
- Conversation history and memory.
- User authentication and authorization.
- Multi-user knowledge bases.
- Urdu and English language optimization.
- Hybrid search combining semantic and keyword retrieval.
- Reranking for improved retrieval accuracy.
- Advanced Agentic RAG architecture.
- Admin dashboard for document management.
- Document deletion and knowledge-base updates.
- Automated evaluation of retrieval quality.
- Cloud deployment and Docker integration.

## ⚠️ Limitations & Disclaimer

- The current document ingestion endpoint supports PDF files only.
- The current retrieval strategy uses similarity search with the top three chunks.
- Answer quality depends on document quality, retrieval relevance, and the language model.
- AI-generated answers should be verified against original documents.
- The system is an MVP and does not yet implement advanced authentication or multi-tenant access controls.

## 🚧 Project Status

**Minimum Viable Product (MVP) - In Development**

The initial version focuses on PDF ingestion, text extraction, chunking, embeddings, FAISS vector storage, semantic retrieval, and AI-generated answers with source references.

## 👨‍💻 Author

**Faiz Muhammad**

- GitHub: [@Faiz-l](https://github.com/Faiz-l)
- LinkedIn: [Faiz Muhammad](https://www.linkedin.com/in/faiz-muhammad-99bb9643a/)

---

⭐ If you find this project interesting, consider giving the repository a star!
