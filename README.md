# 🤖 AI ArXiv RAG Assistant

> **A Full-Stack RAG Application that allows users to search, download, and chat with research papers from ArXiv.**

## 📖 Overview
This project is an AI-powered research assistant designed to bridge the gap between complex research papers and students/developers. It uses **Retrieval-Augmented Generation (RAG)** to let you "talk" to scientific papers.

## 🚀 Features
* **🔍 Automated Research:** Search ArXiv.org by topic and automatically download PDFs.
* **🧠 Vector Indexing:** Splits documents into chunks and stores them in a local Vector Database (ChromaDB).
* **💬 Interactive Chat:** A Streamlit-based UI to chat with the papers.
* **🔗 Citation Support:** The AI tells you exactly which paper (and metadata) it used to answer your question.
* **🛠 Modular Architecture:** Separated Frontend (Streamlit) and Backend (FastAPI).

## 🛠️ Tech Stack
This project touches on all modern AI engineering concepts:

* Frontend:** [Streamlit](https://streamlit.io/) (UI & Chat Interface) [cite: 1]
* Backend:** [FastAPI](https://fastapi.tiangolo.com/) (API Endpoints) 
* Orchestration:** [LangChain](https://www.langchain.com/) (Connecting LLMs to Data) 
* Database:** [ChromaDB](https://www.trychroma.com/) (Vector Store for Embeddings) [cite: 2, 4]
* LLM Provider:** [OpenRouter](https://openrouter.ai/) (Accessing Llama-3.3-70b-instruct) 
* Data Source:** [ArXiv API](https://pypi.org/project/arxiv/) 

---

## 🏗️ Architecture
    A[User] -->|Interacts| B(Streamlit Frontend)
    B -->|Sends Requests| C(FastAPI Backend)
    C -->|1. Search & Download| D[ArXiv.org]
    C -->|2. Index Content| E[ChromaDB Vector Store]
    C -->|3. Query Context| F[OpenRouter LLM]
    F -->|Returns Answer| B
⚙️ Installation & Setup
Prerequisites
Python 3.9 or higher

An API Key from OpenRouter (Free/Paid tiers available)

Step 1: Clone the Repository
Bash

git clone 

Step 2: Install Dependencies
Bash

pip install -r requirements.txt



Step 3: Configure Environment
Create a file named .env in the root folder and add your API key:

Code snippet

OPENROUTER_API_KEY=sk-or-v1-your-key-here

(Note: Do not share this key publicly!) 



🏃‍♂️ How to Run
You need to run the Backend and Frontend in two separate terminals.

Terminal 1: Start the Backend (API)
This handles the logic, database, and downloading.

Bash

python api.py

You should see: Uvicorn running on http://0.0.0.0:8000 

Terminal 2: Start the Frontend (UI)
This opens the website in your browser.

Bash

streamlit run ui.py

Your browser will automatically open to the chat interface. 


📂 Project Structure
├── 📄 ui.py              # Frontend: The Streamlit dashboard
├── 📄 api.py             # Backend: The FastAPI server endpoints
├── 📄 arxiv_call.py      # Script to search & download PDFs from ArXiv
├── 📄 index.py           # Script to split text and save to Vector DB
├── 📄 conversation.py    # Logic for the RAG Chain and LLM interaction
├── 📄 config.py          # Configuration settings (Model names, Paths)
├── 📄 .env               # API Keys (GitIgnored - Do not upload!)
└── 📂 chroma_db/         # The local database files (Created automatically)

⚠️ Limitations & Tips

Page Limit: For best performance, try not to index more than 5-10 papers at once, as it requires significant processing power to create embeddings. 

Model: This project is configured to use meta-llama/llama-3.3-70b-instruct:free via OpenRouter. You can change this in conversation.py or config.py. 

🤝 Contributing
Feel free to open issues or submit pull requests if you have ideas for improvements!

📜 License
This project is open-source.