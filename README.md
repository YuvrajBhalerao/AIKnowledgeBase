# AIML Hackathon Project

This repository contains a simple retrieval-augmented generation (RAG) workflow built in a Jupyter notebook.

## What is included
- rag_1.ipynb: notebook that loads the HR policy document, splits it into chunks, and prepares it for downstream embedding or retrieval tasks.
- Hr_policy.txt: source document used by the notebook.
- .env: local environment file for secrets such as the Groq API key. It is ignored by Git.

## Setup
1. Create a Python environment and install the required packages listed in the notebook.
2. Add your Groq API key to the local .env file as:
   ```bash
   GROQ_API_KEY=your_key_here
   ```
3. Open and run the notebook cells in order.

## Notes
- The repository intentionally ignores .env to avoid accidentally committing secrets.
- The notebook was adjusted to use the local HR policy text file so it runs correctly in this workspace.
