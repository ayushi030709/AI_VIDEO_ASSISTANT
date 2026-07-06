# 🎬 AI Video Assistant

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![LangChain](https://img.shields.io/badge/LangChain-LCEL-green?style=for-the-badge)
![Whisper](https://img.shields.io/badge/OpenAI-Whisper-black?style=for-the-badge)
![Mistral](https://img.shields.io/badge/Mistral-AI-orange?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-blueviolet?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-red?style=for-the-badge&logo=streamlit)

</p>

---

# 📌 Overview

AI Video Assistant is an end-to-end **Meeting Intelligence System** that converts meeting videos or YouTube videos into structured knowledge.

The application automatically:

- 🎙️ Transcribes speech using OpenAI Whisper
- 📝 Generates concise meeting summaries
- 🏷️ Creates a meeting title
- ✅ Extracts action items
- 🔑 Identifies key decisions
- ❓ Finds unanswered questions
- 🧠 Builds a Retrieval-Augmented Generation (RAG) pipeline
- 💬 Allows users to chat with the meeting transcript

The project demonstrates practical implementation of:

- Speech-to-Text
- Large Language Models
- Vector Databases
- Retrieval-Augmented Generation
- Prompt Engineering
- LangChain Expression Language (LCEL)

---

# 🚀 Features

- YouTube Video Support
- Local Video/Audio Support
- Whisper Speech Recognition
- Meeting Summarization
- Automatic Meeting Title Generation
- Action Item Extraction
- Key Decision Detection
- Open Question Detection
- Chroma Vector Database
- Semantic Search
- RAG Chat
- Beautiful Streamlit UI

---

# 🏗️ System Architecture

```
                YouTube URL / Local Video
                          │
                          ▼
               Audio Extraction (yt-dlp)
                          │
                          ▼
                Audio Chunking (25 sec)
                          │
                          ▼
          Whisper Speech-to-Text Transcription
                          │
                          ▼
                  Complete Transcript
                          │
        ┌─────────────────┴─────────────────┐
        ▼                                   ▼
Meeting Intelligence                Vector Store
(Summary, Title,                    (Embeddings +
 Action Items etc.)                 ChromaDB)
        │                                   │
        └─────────────────┬─────────────────┘
                          ▼
                 Retrieval-Augmented Generation
                          │
                          ▼
                   Interactive Chat
```

---

# 📂 Project Structure

```
AI-Video-Assistant/

│
├── app.py                 # Streamlit UI
├── main.py                # CLI version
├── requirements.txt
├── .env
│
├── core/
│   ├── transcriber.py
│   ├── summarize.py
│   ├── extractor.py
│   ├── vector_store.py
│   └── rag_engine.py
│
├── utils/
│   └── audio_processor.py
│
└── README.md
```

---

# ⚙️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Backend |
| Streamlit | Frontend |
| Whisper | Speech Recognition |
| LangChain | LLM Orchestration |
| Mistral AI | Large Language Model |
| HuggingFace | Embeddings |
| ChromaDB | Vector Database |
| yt-dlp | Download YouTube Audio |
| FFmpeg | Audio Processing |

---

# 🧠 Theory

---

## 1. Speech-to-Text (Whisper)

Whisper is OpenAI's Automatic Speech Recognition (ASR) model.

It converts spoken language into text.

Workflow:

```
Audio
   │
   ▼
Whisper Model
   │
   ▼
Transcript
```

Advantages

- Supports multiple languages
- Handles noisy audio
- High transcription accuracy

---

## 2. Chunking

LLMs cannot process extremely large text in a single prompt.

Therefore the transcript is divided into smaller chunks.

Example

```
Transcript

↓

Chunk 1

↓

Chunk 2

↓

Chunk 3
```

Implemented using

```python
RecursiveCharacterTextSplitter
```

---

## 3. Embeddings

Embeddings convert text into numerical vectors.

Instead of storing words,

```
"Machine Learning"

↓

[-0.12,
 0.83,
 ...
]
```

These vectors capture semantic meaning.

Embedding Model

```
sentence-transformers/all-MiniLM-L6-v2
```

---

## 4. ChromaDB

Instead of searching through plain text,

Chroma stores embeddings.

Example

```
Transcript Chunk

↓

Embedding

↓

Stored in ChromaDB
```

During question answering,

the user's query is also converted into an embedding.

Nearest vectors are retrieved.

---

## 5. Retrieval-Augmented Generation (RAG)

Without RAG

```
Question

↓

LLM

↓

Hallucination possible
```

With RAG

```
Question

↓

Embedding

↓

Vector Search

↓

Relevant Transcript

↓

LLM

↓

Accurate Answer
```

This greatly reduces hallucinations.

---

## 6. LangChain

LangChain orchestrates the entire workflow.

Used Components

- ChatPromptTemplate
- RunnableLambda
- RunnablePassthrough
- StrOutputParser
- Chroma
- Retriever

---

## 7. Prompt Engineering

Each task uses a dedicated prompt.

Example

Summary Prompt

```
Summarize this meeting transcript into concise bullet points.
```

Action Item Prompt

```
Extract all action items along with owner and deadline.
```

Question Prompt

```
Extract unresolved questions.
```

---

# 🔄 Complete Pipeline

```
Input Video

↓

Extract Audio

↓

Chunk Audio

↓

Whisper

↓

Transcript

↓

Meeting Summary

↓

Meeting Title

↓

Action Items

↓

Key Decisions

↓

Open Questions

↓

Embeddings

↓

ChromaDB

↓

Retriever

↓

Mistral LLM

↓

Chat with Meeting
```

---

# 💻 Practical Implementation

---

## Audio Processing

Downloads YouTube videos or processes local files.

Libraries

- yt-dlp
- ffmpeg

---

## Transcription

Uses Whisper.

```python
whisper.load_model("small")
```

Outputs

- Complete transcript

---

## Summarization

Uses

```
Map Reduce Summarization
```

Each chunk is summarized independently.

Then summaries are combined into one final summary.

---

## Information Extraction

Extracts

- Action Items

- Key Decisions

- Open Questions

using separate prompts.

---

## Vector Database

Chunks

↓

Embeddings

↓

Stored inside ChromaDB

---

## RAG

Question

↓

Retriever

↓

Relevant Chunks

↓

Prompt

↓

Mistral AI

↓

Answer

---

# ▶️ Installation

Clone repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Video-Assistant.git
```

Go inside

```bash
cd AI-Video-Assistant
```

Create virtual environment

```bash
python -m venv .venv
```

Activate

Windows

```bash
.venv\Scripts\activate
```

Linux

```bash
source .venv/bin/activate
```

Install packages

```bash
pip install -r requirements.txt
```

---

# 🔑 Environment Variables

Create

```
.env
```

Add

```env
MISTRAL_API_KEY=your_api_key_here
```

---

# ▶️ Run Streamlit

```bash
streamlit run app.py
```

---

# ▶️ Run CLI Version

```bash
python main.py
```

---

# 📷 Screenshots

Add screenshots here

```
images/

home.png

summary.png

rag_chat.png
```

---

# 🎯 Future Improvements

- Speaker Diarization
- Meeting Timeline
- PDF Report Generation
- Email Summary
- Multi-language Translation
- Cloud Deployment
- Authentication
- Meeting Analytics Dashboard
- Live Meeting Support
- Azure/OpenAI Integration

---

# 📈 Skills Demonstrated

- Python
- LangChain
- LCEL
- Whisper
- ChromaDB
- Vector Search
- RAG
- Prompt Engineering
- Streamlit
- HuggingFace
- LLM Integration
- NLP
- Information Extraction

---

# 📚 Learning Outcomes

This project demonstrates practical understanding of:

- Automatic Speech Recognition
- Semantic Search
- Embedding Models
- Vector Databases
- Retrieval-Augmented Generation
- Large Language Models
- LangChain Pipelines
- Prompt Engineering
- End-to-End AI Application Development

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit changes

```bash
git commit -m "Added feature"
```

4. Push

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👩‍💻 Author

**Ayushi Mishra**

GitHub: https://github.com/ayushi030709

LinkedIn: *(Add your LinkedIn profile)*

Email: *(Add your email if you wish to share it)*

---

⭐ If you found this project useful, consider giving it a star!
