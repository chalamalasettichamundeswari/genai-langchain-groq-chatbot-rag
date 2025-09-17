# GenAI LangChain Groq Chatbot RAG

This project demonstrates a GenAI chatbot using LangChain and Groq LLM, featuring multi-turn conversational memory and retrieval-augmented generation (RAG) with semantic search over custom documents.

🚀 **Features**
- Stateful multi-turn chat with memory
- Uses Groq LLM for responses
- Retrieval-augmented generation (RAG) with vector store
- Semantic search over custom documents
- Prompt engineering and message trimming

📄 **How It Works**
- Loads environment variables for API keys
- Sets up Groq and HuggingFace embeddings
- Defines prompt templates for the assistant
- Uses LangChain’s chaining and retriever abstractions
- Supports semantic document search and context injection
- Chains prompt → retriever → LLM → output

🛠️ **Usage**
Install dependencies:
```bash
pip install -r requirements.txt
# If you need to manually install missing packages:
pip install langchain langchain-community langchain-groq langchain-huggingface chromadb python-dotenv
```

Configure environment variables:

Create a `.env` file in the project root with the following content:
```
GROQ_API_KEY=your-groq-api-key
HUGGINGFACEHUB_API_KEY=your-huggingface-api-key
```

Run the notebook or Python script:
```bash
jupyter notebook chatbots.ipynb
# or
python chatbots.py
```

🔎 **Tech Stack**
- Python 3.10+
- LangChain
- Groq LLM
- HuggingFace Embeddings
- ChromaDB (vector store)
- dotenv (environment management)

🚀 **Progress**
- Environment setup and dependencies installed
- LangChain and Groq integration tested
- Vector store and retriever implemented
- Stateful chat and RAG workflow verified

✍️ **Author**
Chamundeswari – Software Engineer exploring GenAI, LLMs, and RAG frameworks.
