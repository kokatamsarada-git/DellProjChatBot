# Dell Laptop RAG Assistant

A Retrieval-Augmented Generation (RAG) chatbot for Dell laptop recommendations and specifications, built with LangChain, LangGraph, FastAPI, and Streamlit.

## Features

- **PDF Document Processing**: Extracts text and tables from Dell laptop PDFs for accurate information retrieval.
- **Vector Search**: Uses ChromaDB with AWS Bedrock embeddings for semantic search.
- **Reranking**: Integrates Cohere reranking for improved result relevance.
- **Agent-Based Responses**: Powered by LangGraph agents with custom tools for recommendations and specs.
- **Web Interface**: Streamlit frontend for easy interaction.
- **REST API**: FastAPI backend for scalable deployment.

## Project Structure

```
dell-rag-assistant/
├── backend/
│   ├── main.py              # FastAPI server
│   ├── rag_pipeline.py      # RAG pipeline components
│   ├── requirements.txt     # Python dependencies
│   └── .env                 # Environment variables
├── frontend/
│   └── streamlit_app.py     # Streamlit UI
├── pdfs/                    # PDF documents folder
├── chroma_db/               # Vector database storage
└── README.md                # This file
```

## Installation

### Prerequisites

- Python 3.8+
- AWS Account with Bedrock access
- Cohere API key
- PDF files containing Dell laptop information

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Configure environment variables in `.env`:
   ```env
   AWS_ACCESS_KEY_ID=your_aws_access_key
   AWS_SECRET_ACCESS_KEY=your_aws_secret_key
   AWS_DEFAULT_REGION=ap-south-1
   COHERE_API_KEY=your_cohere_api_key
   PDF_FOLDER=pdfs  # or absolute path to PDF folder
   ```

4. Place your Dell laptop PDFs in the `pdfs/` folder (or set `PDF_FOLDER` to a different path).

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install Streamlit:
   ```bash
   pip install streamlit
   ```

## Usage

### Running the Application

1. Start the backend server:
   ```bash
   cd backend
   uvicorn main:app --port 8000
   ```

2. In a new terminal, start the frontend:
   ```bash
   cd frontend
   streamlit run streamlit_app.py
   ```

3. Open your browser to `http://localhost:8501` for the Streamlit interface.

### API Usage

The backend provides a REST API endpoint:

- **POST** `/ask`: Send a question about Dell laptops
  - Body: `{"question": "Your question here"}`
  - Response: `{"question": "...", "answer": "..."}`

Example using curl:
```bash
curl -X POST "http://localhost:8000/ask" \
     -H "Content-Type: application/json" \
     -d '{"question": "Recommend a laptop with 16GB RAM"}'
```

## Configuration

### Environment Variables

- `AWS_ACCESS_KEY_ID`: Your AWS access key
- `AWS_SECRET_ACCESS_KEY`: Your AWS secret key
- `AWS_DEFAULT_REGION`: AWS region (default: ap-south-1)
- `COHERE_API_KEY`: Cohere API key for reranking
- `PDF_FOLDER`: Path to the folder containing PDF files (default: `pdfs`)

### PDF Folder

The application looks for PDFs in the following order:
1. Path specified in `PDF_FOLDER` environment variable
2. `pdfs/` folder in the backend directory

Ensure your PDF files are placed in the configured folder before starting the application.

## Development

### Adding New Tools

To extend the agent's capabilities, add new tools in `rag_pipeline.py`:

```python
@tool(response_format="content_and_artifact")
def new_tool(query: str):
    # Tool implementation
    pass
```

### Customizing the Prompt

Modify the `prompt` variable in `create_rag_agent()` to change the agent's behavior.

## Troubleshooting

### Common Issues

1. **PDF folder not found**: Ensure the `PDF_FOLDER` is set correctly and the folder exists.
2. **AWS Bedrock access denied**: Verify your AWS credentials and region settings.
3. **Cohere API errors**: Check your Cohere API key.
4. **Vector store errors**: Delete the `chroma_db/` folder to reset the database.

### Logs

Check the backend console for detailed error messages and logs.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.