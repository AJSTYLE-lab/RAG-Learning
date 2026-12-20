# RAG Learning

A hands-on Retrieval-Augmented Generation (RAG) project built step by step in Jupyter notebooks. It covers loading documents, chunking, creating embeddings, storing them in a Qdrant vector database, and multimodal RAG.

## Project Structure

```
RAG-Learning/
├── data/                               # Sample documents (PDF, CSV, TXT)
├── notebooks/
│   ├── 01_Document_Loading.ipynb
│   ├── 02_Document_Chunking.ipynb
│   ├── 03_Embeddings_&_VectorStore.ipynb
│   └── 0.4_Multimodel_RAG.ipynb
├── requirements.txt                    # Python dependencies
├── .gitignore
└── README.md
```

## Prerequisites

- Python 3.10 or higher
- Git
- Docker Desktop (to run the Qdrant vector database)
- An API key for <your LLM/embedding provider, e.g. OpenAI / Google Gemini / Hugging Face>

## Setup Guide

### 1. Clone the repository

```bash
git clone https://github.com/AJSTYLE-lab/RAG-Learning.git
cd RAG-Learning
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv RAGEnv
.\RAGEnv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv RAGEnv
source RAGEnv/bin/activate
```

If PowerShell blocks the activation script, run this once and try again:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create the `.env` file (required)

API keys are not stored in this repository. Create a file named `.env` in the project root and add your keys:

```
<YOUR_API_KEY_NAME>=your_api_key_here
```

For example: `OPENAI_API_KEY=sk-...` or `GOOGLE_API_KEY=...`

Never commit this file. It is already listed in `.gitignore`.

### 5. Start Qdrant with Docker

Make sure Docker Desktop is running, then start Qdrant with persistent storage.

**Windows (PowerShell), single line:**
```powershell
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v "${PWD}/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

**macOS / Linux:**
```bash
docker run -d --name qdrant -p 6333:6333 -p 6334:6334 -v "$(pwd)/qdrant_storage:/qdrant/storage" qdrant/qdrant
```

The `qdrant_storage/` folder is created automatically and keeps your collections after the container restarts.

Verify it is running by opening http://localhost:6333/dashboard in your browser.

Later, to stop and start it again:
```bash
docker stop qdrant
docker start qdrant
```

### 6. Run the notebooks

```bash
pip install jupyter ipykernel
jupyter notebook
```

Or open the project in VS Code and select the `RAGEnv` kernel.

Run the notebooks in this order:

1. `01_Document_Loading.ipynb`: load PDF, CSV and text files from `data/`
2. `02_Document_Chunking.ipynb`: split documents into chunks
3. `03_Embeddings_&_VectorStore.ipynb`: create embeddings and store them in Qdrant
4. `0.4_Multimodel_RAG.ipynb`: multimodal RAG

Qdrant must be running (step 5) before you run notebook 03 and later.

## Troubleshooting

| Problem | Fix |
|---|---|
| Connection refused on port 6333 | Qdrant is not running. Run `docker ps` and start the container. |
| Collection missing after restart | Start Qdrant with the `-v` volume flag from the same folder each time. |
| `ModuleNotFoundError` | Activate the virtual environment and run `pip install -r requirements.txt`. |
| API key error | Check that `.env` exists in the project root and the key name matches the one used in the notebook. |
| Port already in use | Stop the other container with `docker stop <container_id>`. |

## Notes

- Do not commit `.env`, `RAGEnv/` or `qdrant_storage/`.
- Add your own documents to the `data/` folder to experiment with different sources.

## License

<Add a license, e.g. MIT, or remove this section>
