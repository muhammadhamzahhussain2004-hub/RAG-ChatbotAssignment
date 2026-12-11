# GitHub + Streamlit deployment

## Upload to GitHub
1. Extract this ZIP file.
2. Open the extracted `RAG-Chatbot-Assignment-READY` folder.
3. Upload its **contents** to the root of your new GitHub repository. Keep the `src` and `.streamlit` folders intact.
4. Confirm that GitHub shows `src/config.py`, `src/chunking.py`, etc. (not these Python files at the repository root).

## Deploy on Streamlit Community Cloud
- Repository: your new GitHub repository
- Branch: `main`
- Main file path: `app.py`

In Streamlit app settings → Secrets, add:

```toml
GROQ_API_KEY = "paste-your-real-groq-api-key-here"
GROQ_MODEL = "llama-3.3-70b-versatile"
```

Never upload your real `.env` file or API key to GitHub. `.env.example` is only a template.

## Notes
- Upload the project files and folders, not `.venv`, `__pycache__`, or `.env`.
- The app processes user-uploaded PDF and TXT documents.
- The FAISS index is held in session memory and is not permanent storage.
