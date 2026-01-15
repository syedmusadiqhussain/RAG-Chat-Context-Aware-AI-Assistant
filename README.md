# RAG Chat - Context-Aware AI Assistant

A sophisticated AI-powered chatbot application that uses RAG (Retrieval-Augmented Generation) technology to answer questions based on document content, specifically designed to process and query the Universal Declaration of Human Rights.

## 🚀 Features

- **Document Processing**: Automatically loads and processes PDF documents
- **Vector Storage**: Uses FAISS for efficient similarity search
- **RAG Pipeline**: Implements Retrieval-Augmented Generation for accurate, context-based responses
- **Modern UI**: Built with Streamlit for an intuitive user interface
- **Powered by LangChain**: Leverages LangChain for orchestrating the RAG workflow
- **Ollama Integration**: Uses local Ollama embeddings and LLM for privacy and performance

## 🛠️ Technology Stack

- **Python 3.x**
- **Streamlit**: Web application framework
- **LangChain**: LLM application framework
- **FAISS**: Vector similarity search
- **Ollama**: Local LLM and embeddings (nomic-embed-text model)
- **PyPDF**: PDF document processing

## 📋 Prerequisites

- Python 3.8 or higher
- Ollama installed locally with the `nomic-embed-text` model

## 🔧 Installation

1. **Clone the repository**
```bash
git clone https://github.com/syedmusadiqhussain/RAG-Chat-Context-Aware-AI-Assistant.git
cd RAG-Chat-Context-Aware-AI-Assistant
```

2. **Create a virtual environment**
```bash
python -m venv .env
source .env/bin/activate  # On Windows: .env\Scripts\activate
```

3. **Install dependencies**
```bash
pip install streamlit langchain-community langchain-ollama langchain-core langchain-text-splitters
```

4. **Install and setup Ollama**
- Download Ollama from [ollama.ai](https://ollama.ai)
- Pull the required model:
```bash
ollama pull nomic-embed-text:latest
```

## 📁 Project Structure
```
RAG-Chat-Context-Aware-AI-Assistant/
├── main.py                                      # Main application file
├── frontend.py                                  # Streamlit UI components
├── rag_pipeline.py                             # RAG pipeline implementation
├── vector_database.py                          # Vector database operations
├── universal_declaration_of_human_rights.pdf   # Sample document
├── vectorstore/                                # FAISS vector database storage
├── __pycache__/                                # Python cache files
└── README.md                                   # Project documentation
```

## 🚀 Usage

1. **Start the application**
```bash
streamlit run main.py
```

2. **Access the application**
- Open your browser and navigate to `http://localhost:8501`
- The application will automatically load and process the PDF document

3. **Ask questions**
- Type your question in the chat interface
- The chatbot will retrieve relevant context from the document and provide accurate answers

## 💡 How It Works

### RAG Pipeline Flow

1. **Document Loading**: PDF documents are loaded using PDFPlumberLoader
2. **Text Splitting**: Documents are split into chunks using RecursiveCharacterTextSplitter
3. **Embedding Generation**: Text chunks are converted to embeddings using Ollama's nomic-embed-text model
4. **Vector Storage**: Embeddings are stored in FAISS for efficient retrieval
5. **Query Processing**: User questions are embedded and similar document chunks are retrieved
6. **Answer Generation**: Retrieved context is used to generate accurate, contextual answers

### Custom Prompt Template

The application uses a custom prompt template that:
- Instructs the model to use only provided context
- Prevents hallucination by requiring honesty when information is unknown
- Ensures answers stay within the scope of the document

## 🔑 Key Components

### `main.py`
Entry point of the application that initializes the RAG pipeline and Streamlit interface.

### `rag_pipeline.py`
Implements the core RAG functionality:
- Document loading and processing
- Vector database creation
- Query handling with context retrieval

### `vector_database.py`
Manages FAISS vector database operations for storing and retrieving embeddings.

### `frontend.py`
Handles the Streamlit user interface and chat functionality.

## 🎯 Example Questions

Try asking questions like:
- "What are the fundamental human rights?"
- "What does Article 1 say?"
- "What rights do people have according to this document?"

## 📝 Configuration

The application uses the following default settings:

- **Ollama Model**: `nomic-embed-text:latest`
- **Chunk Size**: 1000 characters
- **Chunk Overlap**: 200 characters
- **Vector Store**: FAISS

You can modify these settings in the respective Python files.

## 🐛 Troubleshooting

### Common Issues

1. **Ollama connection error**
   - Ensure Ollama is running: `ollama serve`
   - Verify the model is installed: `ollama list`

2. **Port already in use**
   - Stop other Streamlit instances or change the port:
```bash
   streamlit run main.py --server.port 8502
```

3. **Vector database not found**
   - The application will automatically create it on first run
   - Ensure the `vectorstore/` directory has write permissions

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

**Syed Musadiq Hussain**

## 🙏 Acknowledgments

- LangChain community for excellent documentation
- Ollama team for local LLM capabilities
- Streamlit for the amazing web framework

## 📞 Support

For issues, questions, or contributions, please open an issue in the GitHub repository.

---

**Note**: This chatbot is designed for educational purposes and demonstrates RAG implementation using local LLMs.
