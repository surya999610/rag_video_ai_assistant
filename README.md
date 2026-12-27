# 🎬 AI Video Assistant — RAG-Based Video Understanding & Meeting Intelligence

An AI-powered **Retrieval-Augmented Generation (RAG) Video Assistant** that transforms video and audio content into structured, searchable, and conversational knowledge.

The application processes video or audio sources, extracts audio, generates transcripts, and uses Generative AI to produce meaningful summaries, meeting titles, action items, key decisions, and open questions. Its RAG-powered conversational interface allows users to ask questions and retrieve context-aware answers directly from the processed transcript.

Built using **Python, Streamlit, LangChain, Google Gemini, ChromaDB, Hugging Face, OpenAI Whisper, and Sarvam AI**.

\<p align="center">   \<a href="[https://ragvideoaiassistant-fdmdtvcddjodm9twnwyrfw.streamlit.app/](https://ragvideoaiassistant-fdmdtvcddjodm9twnwyrfw.streamlit.app/)">     \<img src="[https://img.shields.io/badge/🚀\_Live_Demo-Streamlit-red?style=for-the-badge](https://img.shields.io/badge/🚀_Live_Demo-Streamlit-red?style=for-the-badge)" alt="Live Demo">   \</a>   \<a href="[https://github.com/surya999610/rag_video_ai_assistant](https://github.com/surya999610/rag_video_ai_assistant)">     \<img src="[https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge\&logo=github)" alt="GitHub Repository">   \</a> \</p>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Environment Variables](#-environment-variables)
- [How to Use](#-how-to-use)
- [RAG Implementation](#-rag-implementation)
- [Deployment](#-deployment)
- [Limitations and Troubleshooting](#-limitations-and-troubleshooting)
- [Future Enhancements](#-future-enhancements)
- [Author](#-author)

---

## 🚀 Overview

The AI Video Assistant is designed to make long-form video and meeting content easier to understand, analyze, and interact with.

Instead of manually watching an entire video or searching through lengthy transcripts, users can process a video or audio source and receive an AI-generated analysis.

The application combines speech recognition, Large Language Models (LLMs), vector embeddings, semantic retrieval, and Retrieval-Augmented Generation to create an intelligent meeting assistant.

### What does it do?

- Converts video and audio content into text.
- Generates a professional session title.
- Produces concise AI-generated summaries.
- Extracts important action items and responsibilities.
- Identifies key decisions made during discussions.
- Highlights unanswered or open questions.
- Enables natural-language conversations with the transcript.
- Retrieves relevant transcript context to generate grounded answers.

---

## 🎯 Problem Statement

Long meetings, educational videos, interviews, and recorded discussions often contain valuable information that is difficult to review manually.

Finding a particular discussion, identifying decisions, and remembering assigned tasks can consume significant time.

This project addresses these challenges by combining automated transcription, AI-powered analysis, and semantic search into a single application.

The goal is to transform unstructured audio and video content into structured information that users can easily explore through natural-language questions.

---

## ✨ Key Features

### 1. Video and Audio Processing

- Accepts a YouTube video URL or a local file path.
- Uses yt-dlp to retrieve audio from supported online videos.
- Uses FFmpeg and Pydub for audio conversion and processing.
- Converts audio into WAV format.
- Resamples audio to mono, 16 kHz.
- Divides long audio into smaller chunks for processing.

### 2. Multilingual Speech Transcription

Supports two transcription modes:

| Language Mode | Technology     | Description                                                                                       |
| ------------- | -------------- | ------------------------------------------------------------------------------------------------- |
| English       | OpenAI Whisper | Generates English transcripts using a locally loaded Whisper model.                               |
| Hinglish      | Sarvam AI      | Uses Sarvam's speech-to-text translation API to generate English transcripts from Hinglish audio. |

The audio is divided into smaller segments before being sent to Sarvam AI to comply with the synchronous API's audio-duration limit.

### 3. AI-Powered Summarization

Uses Google Gemini through LangChain to generate:

- Professional meeting titles.
- Concise meeting summaries.
- Structured summaries from long transcripts.

The summarization pipeline uses a map-and-combine approach to process large transcripts in smaller sections.

### 4. Action Item Extraction

Automatically identifies actionable tasks from the transcript.

The generated output can include:

- Task descriptions.
- Responsible owners.
- Relevant deadlines or timelines when mentioned.

### 5. Key Decision Extraction

Identifies important decisions and conclusions discussed during the meeting.

### 6. Open Question Detection

Extracts unanswered questions and topics that may require further discussion.

### 7. RAG-Based Conversational Chat

Interact with the processed meeting transcript through a conversational interface.

Users can ask questions such as:

- What were the main topics discussed?
- What decisions were made?
- What tasks were assigned?
- Who is responsible for a particular task?
- What questions remain unanswered?
- Explain a particular discussion in simple terms.

The system retrieves relevant transcript chunks using semantic similarity and provides context-aware responses through Google Gemini.

### 8. Interactive Streamlit Dashboard

A dark-themed interface provides:

- Pipeline execution status.
- Generated session title.
- AI-generated meeting summary.
- Full transcript.
- Action items.
- Key decisions.
- Open questions.
- Interactive meeting chat.

---

## ⚙️ How It Works

The application follows a sequential processing pipeline.

### Step 1: Input Processing

The user provides a YouTube URL or a local file path and selects a transcription language.

The application identifies the source and begins processing.

### Step 2: Audio Extraction

For online video sources, yt-dlp retrieves the audio.

For local audio/video files, Pydub and FFmpeg handle conversion.

### Step 3: Audio Preprocessing

The extracted audio is:

1. Converted into WAV format.
2. Converted to mono channel.
3. Resampled to 16 kHz.
4. Divided into smaller audio chunks.

The chunks make long recordings easier to process.

### Step 4: Speech-to-Text Transcription

The application selects a transcription engine based on the selected language:

- English → OpenAI Whisper.
- Hinglish → Sarvam AI.

The resulting text is combined into a complete transcript.

### Step 5: AI Title Generation

Google Gemini analyzes the transcript and generates a short, professional title representing the meeting or video.

### Step 6: Transcript Summarization

The transcript is divided into smaller text sections using `RecursiveCharacterTextSplitter`.

Each section is summarized individually. The partial summaries are then combined into a final professional summary.

### Step 7: Information Extraction

Google Gemini analyzes the transcript to identify:

- Action items.
- Key decisions.
- Open questions.

### Step 8: Vector Database Creation

The transcript is divided into smaller text chunks.

Hugging Face embeddings using `all-MiniLM-L6-v2` convert these chunks into numerical vector representations.

The resulting vectors and their associated text are stored in ChromaDB.

### Step 9: RAG Pipeline Creation

A retriever is configured to find the four most relevant transcript chunks for a user's question.

LangChain combines the retrieved context, user question, prompt, and Gemini model to generate an answer.

### Step 10: Conversational Interaction

Users can continue asking questions about the processed meeting.

The assistant uses the transcript context to generate concise, relevant answers. If the information is unavailable in the transcript, it is instructed to say so rather than invent an answer.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Video URL / Local File Path"] --> B["Input Processing"]
    B --> C["Audio Extraction"]
    C --> D["FFmpeg + Pydub"]
    D --> E["Audio Conversion & Chunking"]

    E --> F{"Language Selection"}

    F -->|"English"| G["OpenAI Whisper"]
    F -->|"Hinglish"| H["Sarvam AI"]

    G --> I["Complete Transcript"]
    H --> I

    I --> J["Google Gemini"]

    J --> K["Title Generation"]
    J --> L["Transcript Summarization"]
    J --> M["Action Items"]
    J --> N["Key Decisions"]
    J --> O["Open Questions"]

    I --> P["Text Chunking"]
    P --> Q["Hugging Face Embeddings"]
    Q --> R["ChromaDB Vector Store"]

    R --> S["Semantic Retriever"]
    S --> T["Relevant Transcript Context"]

    T --> U["LangChain RAG Pipeline"]
    V["User Question"] --> U
    U --> W["Google Gemini"]
    W --> X["Context-Aware Answer"]

    K --> Y["Streamlit Dashboard"]
    L --> Y
    M --> Y
    N --> Y
    O --> Y
    X --> Y
```

---

## 🛠️ Technology Stack

| Category                   | Technologies              |
| -------------------------- | ------------------------- |
| Programming Language       | Python                    |
| Frontend / UI              | Streamlit                 |
| LLM                        | Google Gemini             |
| LLM Framework              | LangChain                 |
| Speech Recognition         | OpenAI Whisper            |
| Multilingual Transcription | Sarvam AI                 |
| Video / Audio Downloading  | yt-dlp                    |
| Audio Processing           | FFmpeg, Pydub             |
| Text Embeddings            | Hugging Face              |
| Embedding Model            | all-MiniLM-L6-v2          |
| Vector Database            | ChromaDB                  |
| Semantic Retrieval         | LangChain Retriever       |
| Environment Management     | python-dotenv             |
| Deployment                 | Streamlit Community Cloud |
| Version Control            | Git and GitHub            |

---

## 📁 Project Structure

```text
rag_video_ai_assistant/
│
├── app.py
│   └── Main Streamlit application and user interface
│
├── main.py
│   └── Additional project entry-point module
│
├── requirements.txt
│   └── Python dependencies
│
├── packages.txt
│   └── System-level dependencies for deployment
│
├── .gitignore
│   └── Excludes environment files and unnecessary files
│
├── core/
│   │
│   ├── extractor.py
│   │   └── Extracts action items, decisions, and questions
│   │
│   ├── transcriber.py
│   │   └── Handles Whisper and Sarvam AI transcription
│   │
│   ├── summarizer.py
│   │   └── Generates meeting titles and summaries
│   │
│   ├── vector_store.py
│   │   └── Creates embeddings and manages ChromaDB
│   │
│   └── rag_engine.py
│       └── Builds the RAG pipeline and handles user queries
│
└── utils/
    │
    └── audio_processor.py
        └── Downloads, converts, and chunks audio
```

---

## 💻 Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/surya999610/rag_video_ai_assistant.git
```

### 2. Navigate to the Project Directory

```bash
cd rag_video_ai_assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Install FFmpeg

FFmpeg must be installed separately as a system executable and available in your system PATH.

Verify the installation:

```bash
ffmpeg -version
```

### 7. Configure Environment Variables

Create a `.env` file in the project root directory and add your API credentials.

See the [Environment Variables](#-environment-variables) section.

### 8. Run the Application

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit in your browser.

---

## 🔐 Environment Variables

The project requires API credentials for the services used in its processing pipeline.

Create a `.env` file in the root directory:

```env
# Google Gemini API
GOOGLE_API_KEY=your_google_api_key

# Sarvam AI API
SARVAM_API_KEY=your_sarvam_api_key

# Sarvam Speech-to-Text Model
SARVAM_STT_MODEL=saaras:v2.5

# Optional: Whisper Model
WHISPER_MODEL=small
```

### API Configuration

| Variable           | Purpose                                      |
| ------------------ | -------------------------------------------- |
| `GOOGLE_API_KEY`   | Authentication for Google Gemini             |
| `SARVAM_API_KEY`   | Authentication for Sarvam AI transcription   |
| `SARVAM_STT_MODEL` | Sarvam speech-to-text model selection        |
| `WHISPER_MODEL`    | Whisper model selection; defaults to `small` |

**Important:** Never upload your `.env` file or expose API credentials in your GitHub repository.

For Streamlit Community Cloud, configure the same secrets through the application's settings instead of committing credentials.

---

## ▶️ How to Use

1. Open the deployed application.
2. Enter a supported YouTube video URL or a local file path when running locally.
3. Select the transcription language:
   - English
   - Hinglish
4. Click the **Analyse** button.
5. Wait for the processing pipeline to complete.
6. Review the generated session title and summary.
7. Explore the full transcript.
8. Review extracted action items, key decisions, and open questions.
9. Use the chat interface to ask questions about the processed content.

---

## 🧠 RAG Implementation

Retrieval-Augmented Generation is the central component that makes this application conversational.

Instead of sending an entire transcript directly to the language model for every question, the system retrieves relevant text chunks from a vector database.

### RAG Workflow

**1. Document Chunking**

The transcript is divided into smaller sections using LangChain's `RecursiveCharacterTextSplitter`.

The vector store currently uses:

- Chunk size: 500 characters.
- Chunk overlap: 50 characters.

**2. Text Embedding**

Each chunk is transformed into a vector using the Hugging Face embedding model:

```python
all-MiniLM-L6-v2
```

**3. Vector Storage**

The embeddings and their associated text are stored in ChromaDB.

**4. Semantic Retrieval**

When a user submits a question, the retriever searches for the four most relevant transcript chunks using similarity search.

**5. Context Construction**

The retrieved documents are combined into a context string.

**6. Answer Generation**

LangChain passes the retrieved context and the user's question to Google Gemini through a prompt template.

**7. Context-Grounded Response**

The LLM generates a response based on the provided transcript context. If the answer cannot be found, the system is instructed to communicate that limitation.

### RAG Architecture

```text
              Meeting Transcript
                      |
                      v
               Text Chunking
                      |
                      v
             Hugging Face Embeddings
                      |
                      v
                 ChromaDB
                      |
                      |
User Question --------+
                      |
                      v
              Similarity Search
                      |
                      v
              Top 4 Relevant Chunks
                      |
                      v
             Context + User Query
                      |
                      v
                LangChain
                      |
                      v
               Google Gemini
                      |
                      v
             Contextual Answer
```

---

## ☁️ Deployment

The application is deployed using **Streamlit Community Cloud**.

### Live Application

[Open AI Video Assistant](https://ragvideoaiassistant-fdmdtvcddjodm9twnwyrfw.streamlit.app/)

### Deployment Configuration

The deployment requires:

- A connected GitHub repository.
- Python dependencies from `requirements.txt`.
- System dependencies from `packages.txt`.
- FFmpeg availability.
- Google Gemini API credentials.
- Sarvam AI credentials for Hinglish transcription.

The Streamlit application entry point is:

```bash
streamlit run app.py
```

---

## ⚠️ Limitations and Troubleshooting

### YouTube Download Restrictions

Some videos may not be downloadable because of platform restrictions, authentication requirements, age restrictions, or HTTP 403 responses.

The availability of a video through yt-dlp depends on the source platform and its access policies.

### API Requirements

Google Gemini and Sarvam AI require valid API credentials. API quotas, service availability, and network connectivity can affect processing.

### Processing Time

Processing time depends on:

- Video or audio duration.
- Whisper model size.
- Hardware resources.
- Transcription API response time.
- Number of transcript chunks.
- LLM API response time.

### Local File Paths

Local file paths refer to files accessible to the machine running the application. A path on your computer is not automatically accessible to a remotely deployed Streamlit application.

### Vector Store Persistence

The application uses ChromaDB with a local persistence directory. Persistent storage on cloud hosting depends on the deployment platform's filesystem behavior.

---

## 🔮 Future Enhancements

Planned improvements for the project include:

- [ ] Support for direct browser-based video and audio uploads.
- [ ] Improved handling of restricted YouTube videos.
- [ ] Speaker identification and diarization.
- [ ] Timestamp-based transcript navigation.
- [ ] Search within full transcripts.
- [ ] Downloadable meeting summaries and reports in PDF format.
- [ ] Exportable action items and meeting notes.
- [ ] Improved conversation memory and multi-turn chat.
- [ ] Support for additional languages.
- [ ] Persistent vector storage across application sessions.
- [ ] Enhanced error handling and processing optimization.

---

## 👨‍💻 Author

**Surya Gautam**

Data Science | Machine Learning | Generative AI | RAG Systems

Interested in building intelligent applications using Machine Learning, Deep Learning, Generative AI, and data-driven technologies.

- **GitHub:** [surya999610](https://github.com/surya999610)
- **LinkedIn:** [Surya Gautam](https://www.linkedin.com/in/surya-gautam-03bba6286/)
- **Project Repository:** [RAG Video AI Assistant](https://github.com/surya999610/rag_video_ai_assistant)
- **Live Application:** [AI Video Assistant](https://ragvideoaiassistant-fdmdtvcddjodm9twnwyrfw.streamlit.app/)

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Your feedback and suggestions are always welcome!

---

**Built with Python, LangChain, Google Gemini, ChromaDB, Whisper, and Sarvam AI.**

currently app not working, will fix it soon