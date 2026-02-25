# RAG Pipeline using Gemini 2.5 Flash + Pinecone

## Overview
This project implements a Retrieval-Augmented Generation (RAG) system using:
- Gemini 2.5 Flash (LLM)
- Pinecone (Vector Database)
- LangChain
- PDF document ingestion

## Features
- PDF document loading
- Text chunking
- Embedding generation
- Vector storage in Pinecone
- Semantic retrieval
- Context-aware answer generation

## Tech Stack
- Python
- LangChain
- Pinecone
- Google Gemini API

## Architecture
1. Load PDF
2. Split into chunks
3. Generate embeddings
4. Store in Pinecone
5. Retrieve relevant context
6. Generate response using Gemini