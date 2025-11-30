<!-- .github/copilot-instructions.md -->
# Copilot / AI agent instructions for this repository

Purpose
- Help an AI coding assistant be immediately productive in this small RAG project that processes PDFs, chunks text, generates embeddings, and stores vectors in a local ChromaDB-backed store.

Big picture (quick)
- Data flow: PDFs in `./data` -> `notebook/pdf_loder.ipynb` loads PDFs using `PyMuPDFLoader` -> chunks via `RecursiveCharacterTextSplitter` -> embeddings via `SentenceTransformer` -> vectors persisted to `../data/vectorstore/` using `chromadb.PersistentClient`.
- Key runtime pieces live in the notebook `notebook/pdf_loder.ipynb` (loader, chunker, embedding manager, VectorStore, RAG retriever). There is no separate package layout; edits are usually made directly in the notebook.

Key files & locations
- `requirements.txt` — project dependencies. Use the workspace venv at `.venv/` when running locally.
- `notebook/pdf_loder.ipynb` — central implementation to edit and run. Contains the loader, embedding manager, vector store, and retriever classes.
- `../data` — source PDFs and persistent ChromaDB storage (`../data/vectorstore/`).

Developer workflows (how to run)
- Create/activate the project's venv and install dependencies:
  - Windows PowerShell:
    ```powershell
    python -m venv .venv; .\.venv\Scripts\Activate.ps1; pip install -r requirements.txt
    ```
- Run the notebook cells in order (Restart kernel → Run All). Many objects are defined globally in cells, so top-to-bottom execution is required.
- To avoid downloading large models during quick tests, stub `EmbeddingManager.generate_embeddings` to return random vectors matching the expected embedding dimension.

Project-specific conventions & gotchas
- Notebook edits: preserve each existing code cell's `metadata.id` and `metadata.language` when programmatically editing the `.ipynb` JSON. New cells don't need an id but must include `metadata.language`.
- Jupyter magics: cells may contain `%pip` or `!` lines. These are valid in notebooks but will cause SyntaxError if the notebook is parsed as plain Python. When linting/compiling cells programmatically, strip or comment out magics first.
- Vector store persistence path: `VectorStore` uses `chromadb.PersistentClient(path=self.persist_directory)` where default `persist_directory` is `../data//vectorstore/` — don't change lightly; tests and existing data expect this path.

Patterns & common fixes (concrete examples discovered)
- Stray characters in notebook cells break execution. Example fix: change
  ```py
  splitted_content=[doc.page_content for doc in chunked_docs]"
  ```
  to
  ```py
  splitted_content = [doc.page_content for doc in chunked_docs]
  ```
- Do not shadow parameters: in `VectorStore.add_documents(self, documents, embeddings)` do not reassign `embeddings = []` inside the method. Use a fresh local name like `embedding_list`.
- Metadata handling: `metadatas` should be a list of dicts. Create a fresh `md = dict(getattr(doc, 'metadata', {}) or {})` per document, then set `md['docindex']=i` and append `md` to `metadatas`.
- When adding to chromadb, pass lists: `ids`, `metadatas`, `embeddings` (as lists), and `documents` (text list). Use `embedding.tolist()` if embeddings are numpy arrays.

Testing and verification
- Quick compile-check: programmatically parse each code cell with Python's `ast` after turning magics into comments to catch syntax errors.
- Small unit tests are not present. For local verification, run the notebook (Restart kernel -> Run All) and inspect prints. To test `add_documents` without model downloads, stub embeddings with `np.random.rand(n, dim)`.

Integration notes
- Model downloads: `SentenceTransformer(...)` downloads models on first load. Warn when running cells that construct `EmbeddingManager`.
- ChromaDB: running `VectorStore()` will create files under `../data/vectorstore`; avoid deleting this directory during development unless you intend to reset state.

Editing guidelines for AI agents
- Be conservative: prefer small, focused edits that preserve notebook cell structure and metadata.
- When fixing code inside the notebook, update only the `source` array for the affected cell(s). Do not reassign or delete `metadata.id` values for existing cells.
- For non-notebook Python files (if added later), match the project's simple, imperative style and avoid adding heavy frameworks.

Commit & PR guidance
- Keep commits small and focused (e.g., "Fix metadata handling in VectorStore.add_documents").
- If you change the persistent path or data schema, include migration steps in the PR description.

If anything here is unclear or you'd like me to add examples for other code parts (e.g., a patched `VectorStore.add_documents` implementation), tell me which file or cell number to patch next.
