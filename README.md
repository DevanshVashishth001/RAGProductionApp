📄 PDF-RAG — Ask Your PDF Anything

A production-grade Retrieval-Augmented Generation (RAG) application that lets you upload a PDF and ask questions about its content in natural language. Built with a focus on real-world reliability: event-driven ingestion, vector search, and a clean chat interface.

What It Does
- Upload a PDF through the Streamlit UI.
- The document is parsed, chunked, and embedded.
- Embeddings are stored in Qdrant (vector database).
- Ask a question — the app retrieves the most relevant chunks and generates a grounded answer.
- Background processing (parsing, chunking, embedding) is orchestrated reliably via Inngest, so large PDFs or slow steps don't block the UI or fail silently.

TECH STACK:
- Frontend/UI : Streamlit
- Backend : Python
- VectorDB : Qdrant
- Orchestration : Inngest
- Embeddings/LLMs : OpenAI

Images Below:

<img width="1920" height="1080" alt="RAG Ingest PDF - Google Chrome 17-07-2026 16_08_05" src="https://github.com/user-attachments/assets/6d955a59-6c72-43e9-9dc9-306bd9982912" />
<img width="1920" height="1080" alt="RAG Ingest PDF - Google Chrome 17-07-2026 16_07_40" src="https://github.com/user-attachments/assets/996bed3b-021f-4e95-a85d-a33d163e9409" />
<img width="1920" height="1080" alt="RAG Ingest PDF - Google Chrome 17-07-2026 16_07_10" src="https://github.com/user-attachments/assets/8db343e2-19ce-4e36-a638-c31400aff137" />
