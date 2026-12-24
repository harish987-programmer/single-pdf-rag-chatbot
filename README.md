# 🤖 Single PDF RAG Chatbot

A document-based AI chatbot built using **Retrieval-Augmented Generation (RAG)** that allows users to upload a PDF document and ask questions about its content.

The application combines semantic search using ChromaDB with Google Gemini to generate context-grounded responses through an interactive Streamlit interface.

## 🚀 Features

- Upload and process PDF documents.
- Extract document text using PyPDF.
- Perform recursive character-based text chunking.
- Generate and store document embeddings using ChromaDB.
- Retrieve relevant document chunks using semantic similarity search.
- Generate context-grounded answers using Google Gemini.
- Adjust LLM temperature and the number of retrieved chunks.
- Display retrieved context alongside generated answers.
- Maintain chat history within the Streamlit session.
- Store vector data locally using persistent ChromaDB storage.

## 🏗️ System Architecture

```text
                 PDF Document
                      │
                      ▼
              Text Extraction
                  (PyPDF)
                      │
                      ▼
               Text Chunking
      (RecursiveCharacterTextSplitter)
                      │
                      ▼
            Embedding Generation
                      │
                      ▼
              ChromaDB Vector Store
                      │
                      │
User Question ───────► Semantic Retrieval
                      │
                      ▼
               Retrieved Context
                      │
                      ▼
              Prompt Augmentation
                      │
                      ▼
                 Google Gemini
                      │
                      ▼
               Generated Answer
```

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | Interactive web interface |
| Google Gemini | Answer generation |
| ChromaDB | Vector storage and semantic retrieval |
| PyPDF | PDF text extraction |
| LangChain Text Splitters | Recursive text chunking |
| Python-dotenv | Environment variable management |

## 🧠 RAG Implementation

This project implements **Naive RAG** with two primary pipelines.

### 1. Document Indexing Pipeline

- Upload a PDF document.
- Extract textual content.
- Split the text into smaller chunks.
- Generate embeddings using ChromaDB's embedding function.
- Store documents, embeddings, IDs and source metadata.

### 2. Retrieval and Generation Pipeline

- Accept a user question.
- Perform semantic similarity search.
- Retrieve the top-k relevant document chunks.
- Combine retrieved chunks into a context.
- Pass the context and question to Gemini.
- Generate and display the answer.

The retrieval and generation pipeline is implemented manually without relying on LangChain's high-level RAG chains.

## ⚙️ Configuration

| Parameter | Default Value |
|---|---|
| Chunk size | 500 characters |
| Chunk overlap | 100 characters |
| Retrieval top-k | 3 |
| Temperature | 0.5 |
| Retrieval method | Dense vector similarity search |
| Vector database | ChromaDB |
| Storage | Persistent local storage |
| LLM | Gemini 3.5 Flash Lite |

The temperature and retrieval top-k can be adjusted directly from the application's sidebar.

## 📁 Project Structure

```text
single-pdf-rag-chatbot/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env                 # Local environment variables
└── chroma_db/           # Generated vector storage
```

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/harish987-programmer/single-pdf-rag-chatbot.git
cd single-pdf-rag-chatbot
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Gemini API key

Create a `.env` file in the project directory.

```dotenv
GEMINI_API=your_gemini_api_key
```

You can obtain an API key from [Google AI Studio](https://aistudio.google.com/).

Never commit your API key or `.env` file to GitHub.

### 5. Run the application

```bash
streamlit run main.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## 📖 How to Use

1. Upload a PDF document using the sidebar.
2. Configure the temperature and number of retrieved chunks.
3. Enter a question related to the uploaded document.
4. View the retrieved context and AI-generated answer.
5. Continue asking questions through the chat interface.

## ☁️ Deployment

The application can be deployed using Streamlit Community Cloud.

1. Fork or upload the project to GitHub.
2. Sign in to [Streamlit Community Cloud](https://share.streamlit.io/).
3. Select the GitHub repository and main branch.
4. Set `main.py` as the entry point.
5. Configure the API key in Streamlit Secrets.

```toml
GEMINI_API = "your_gemini_api_key"
```

6. Deploy the application.

## ⚠️ Current Limitations

- Designed to process a single PDF at a time.
- Scanned and image-based PDFs require additional OCR support.
- Documents are processed again during Streamlit reruns.
- The current vector collection is not isolated between different PDFs or user sessions.
- Chat history is displayed but is not incorporated into follow-up question retrieval.
- Retrieval quality depends on document extraction, chunking and embedding quality.
- LLM-generated responses may not always be accurate.

The current version is intended as an educational RAG prototype rather than a production-ready multi-user application.

## 🔮 Future Improvements

- [ ] Prevent repeated document indexing using file hashing.
- [ ] Implement session-based vector collection isolation.
- [ ] Add page-level source citations.
- [ ] Support multiple PDF documents.
- [ ] Implement conversational query rewriting.
- [ ] Introduce hybrid search using BM25 and dense retrieval.
- [ ] Integrate reranking for improved retrieval accuracy.
- [ ] Add RAG evaluation metrics.
- [ ] Implement OCR for scanned documents.
- [ ] Improve error handling and performance.

## 🎯 Learning Objectives

This project explores the fundamental concepts of Retrieval-Augmented Generation:

- Document ingestion and preprocessing
- Text chunking and overlap
- Text embeddings
- Vector databases
- Semantic similarity search
- Prompt engineering
- Context-grounded answer generation
- AI application development and deployment

## 👨‍💻 Author

**Harish**

AI and RAG application developer — learning and building practical Generative AI projects.

GitHub: [@harish987-programmer](https://github.com/harish987-programmer)

---

⭐ If you find this project useful, consider starring the repository.
