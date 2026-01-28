# MCQ Creator App

An AI-powered MCQ generator built using **LangChain**, **OpenAI**, **Hugging Face**, and **Pinecone**.  
The app processes PDF documents, retrieves relevant content using vector search, and generates multiple-choice questions automatically.

---

## Features

- Load and process PDF documents  
- Text chunking and embeddings  
- Semantic search using Pinecone  
- MCQ generation using LLMs  
- Structured output (question, options, answer)

---

## Tech Stack

- Python  
- LangChain  
- OpenAI API  
- Hugging Face  
- Pinecone  
- Sentence Transformers  

---

## How It Works

1. Load PDF documents  
2. Split text into chunks  
3. Generate embeddings  
4. Store vectors in Pinecone  
5. Retrieve relevant content  
6. Generate MCQs using an LLM  

---

## Setup

```bash
pip install openai langchain pinecone-client sentence-transformers pypdf
```

## License

Open-source for learning and experimentation.