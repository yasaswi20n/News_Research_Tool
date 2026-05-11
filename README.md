# NewsBot: News Research Tool 📈

A Streamlit-based application that processes financial news articles and answers questions about them using RAG (Retrieval-Augmented Generation) technology.

## Overview

NewsBot allows you to input multiple news article URLs, process their content, and perform intelligent queries on the data using OpenAI's language models and FAISS vector database.

## Features

- **Multi-URL Processing**: Input up to 3 news article URLs simultaneously
- **Smart Text Splitting**: Recursively splits content into optimized chunks
- **Vector Embeddings**: Uses OpenAI embeddings for semantic understanding
- **FAISS Storage**: Efficiently stores and retrieves embeddings
- **Question Answering**: Retrieve answers with source citations
- **Real-time Status**: Live progress updates during processing

## Tech Stack

- **Streamlit**: Web UI framework
- **LangChain**: LLM orchestration and chains
- **OpenAI**: Language model and embeddings
- **FAISS**: Vector database for semantic search
- **UnstructuredURLLoader**: Web content extraction

## Prerequisites

- Python 3.8+
- OpenAI API key
- Required dependencies (see requirements.txt)

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Create a `.env` file in the root directory:
```
OPENAI_API_KEY=your_api_key_here
```

## Usage

Run the Streamlit application:
```bash
streamlit run main.py
```

### Steps:
1. Open the app in your browser (typically http://localhost:8501)
2. Paste news article URLs in the sidebar (URL 1, URL 2, URL 3)
3. Click "Process URLs" button
4. Wait for embeddings to be created and stored
5. Ask questions about the processed articles

## Output

- Processed embeddings are saved to `faiss_store_openai.pkl`
- The FAISS index can be reused for future queries

## Configuration

- **Temperature**: 0.9 (controls creativity of responses)
- **Max Tokens**: 500 (limits response length)
- **Chunk Size**: 1000 characters (text splitting size)
- **Chunk Overlap**: Handled by separators (\n\n, \n, ., ,)

## Notes

- First run takes time due to embedding generation
- Ensure URLs are accessible and contain text content
- API costs depend on token usage and embedding requests

## Future Enhancements

- Support for more than 3 URLs
- Persistent FAISS index management
- Query history and caching
- Advanced filtering and sorting options
