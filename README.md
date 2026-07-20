<div align="center">

# ✨ Day 26 — UI Polish + File Upload
### The Complete Streamlit RAG Application

[![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-LCEL-green?style=for-the-badge&logo=langchain&logoColor=white)](https://python.langchain.com/)
[![Google Gemini](https://img.shields.io/badge/Google%20Gemini-3.5%20Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://aistudio.google.com/)
[![FAISS](https://img.shields.io/badge/FAISS-Vector%20DB-red?style=for-the-badge&logo=facebook&logoColor=white)](https://github.com/facebookresearch/faiss)

*The polished, production-ready UI — upload any PDF or TXT file and instantly chat with it.*

</div>

---

## 📖 Overview

Day 26 is the ultimate polish of our Streamlit chatbot. We upgraded from a simple chat interface into a **two-panel application** featuring:
- A **dark sidebar** for document management and file uploads.
- A **clean main panel** for the chat interface.
- **Live status pills** that show whether files are indexed and ready.
- **Auto-indexing** — the moment you upload a file, it is chunked, embedded, and injected into the live FAISS vector store without any server restart!

## ✨ Key Features

- **📤 PDF & TXT Upload:** An `st.file_uploader` widget in the sidebar that supports both `.pdf` and `.txt` files.
- **🔄 Automatic Live Indexing:** On upload, the file is parsed by LangChain's `PyPDFLoader` or `TextLoader`, chunked into 500-character segments, and added to the live in-memory FAISS vector store instantly.
- **🟢 Status Indicator:** A dynamic status pill at the top of the chat area shows "Ready" (green) when files are indexed, or "No files uploaded" (yellow) otherwise.
- **📋 Indexed File List:** The sidebar displays a list of all currently indexed files with a green dot indicator.
- **🗑️ Clear Chat:** A sidebar button to reset the conversation while keeping the indexed documents.

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Streamlit** | Frontend UI Framework |
| **PyPDF (pypdf)** | PDF text extraction |
| **FAISS** | Live vector database |
| **LangChain (LCEL)** | RAG pipeline |
| **Google Gemini API** | AI answer generation |
| **Inter Font** | Premium typography |

## 📁 Project Structure

```text
UnProf_Pyai_26/
├── app.py               # The complete Streamlit application
├── requirements.txt     # Python dependencies
├── README.md            # This file
└── documents/
    └── sample_notes.txt # Default knowledge base (pre-loaded)
```

## 🚀 Setup & Usage

### 1. Install Dependencies
```bash
pip install -U -r requirements.txt
```

### 2. Set the Gemini API Key (Windows PowerShell)
```powershell
$env:GEMINI_API_KEY="AIza..."
```

### 3. Run the Application
```bash
streamlit run app.py
```
*(Opens automatically at `http://localhost:8501`)*

### 4. Upload a PDF and Chat with It!
1. Find the **sidebar** on the left side of the screen.
2. Click **"Browse files"** and select any `.pdf` or `.txt` file from your computer.
3. Wait a few seconds while it says **"Indexing..."**.
4. Once the green status pill appears, ask a question about your file in the chat!

---
<div align="center">
<i>Built for the 100 Days of Code challenge. Phase 4 Capstone — UI & Deployment.</i>
</div>
