# 🎙️ AI Meeting Assistant

\<p align="center">   \<strong>Transform lengthy meetings into structured insights with AI.\</strong> \</p>

\<p align="center">   An intelligent meeting analysis application that converts audio and video content into transcripts, summaries, action items, key decisions, and interactive AI-powered conversations. \</p>

---

## 🚀 Overview

**AI Meeting Assistant** is a Python-based AI application designed to simplify meeting analysis and information management.

It processes YouTube videos and local audio/video files, generates transcripts, and uses Large Language Models (LLMs) to extract meaningful information from conversations.

The application combines speech recognition, LangChain-powered LLM workflows, and Retrieval-Augmented Generation (RAG) to help users understand meetings without manually reviewing lengthy recordings.

Users can also interact with their meeting transcripts through an AI-powered question-answering interface.

## ✨ Key Features

### 🎧 Audio & Video Processing

- Process YouTube videos directly through their URLs.
- Process local audio and video files.
- Automatically extract and convert audio into WAV format.
- Normalize audio to mono, 16 kHz.
- Split long recordings into manageable 10-minute chunks.

### 📝 Intelligent Transcription

- Generate transcripts using OpenAI Whisper.
- Support English transcription through a locally running Whisper model.
- Support Hinglish transcription using Sarvam AI.
- Translate Hinglish speech into English text.
- Process long recordings in multiple chunks.

### 🧠 AI-Powered Meeting Analysis

- Automatically generate professional meeting titles.
- Create concise and structured meeting summaries.
- Extract important discussion points and key decisions.
- Identify action items along with responsible owners and deadlines.
- Extract unresolved questions and topics requiring follow-up.

### 🔍 Map-Reduce Summarization

- Split lengthy transcripts into smaller text segments.
- Generate individual summaries for each segment.
- Combine the intermediate summaries into a comprehensive final summary.
- Handle long meeting transcripts through a structured LLM pipeline.

### 💬 RAG-Based Meeting Chat

- Generate embeddings using Sentence Transformers.
- Store transcript chunks in ChromaDB.
- Retrieve relevant transcript context using semantic similarity search.
- Ask natural-language questions about meeting discussions.
- Generate context-grounded answers using Mistral AI.
- Avoid unsupported answers when relevant information is missing from the transcript.

### 🎨 Interactive Dashboard

- Modern, dark-themed Streamlit interface.
- Live pipeline progress indicators.
- Organized meeting analysis results.
- Dedicated sections for summaries, transcripts, action items, decisions, and open questions.
- Interactive AI meeting chat.

---

## 🛠️ Tech Stack

| Category                | Technologies          |
| ----------------------- | --------------------- |
| Programming Language    | Python                |
| Frontend                | Streamlit             |
| Speech Recognition      | OpenAI Whisper        |
| Hinglish Transcription  | Sarvam AI             |
| Large Language Model    | Mistral Small         |
| LLM Orchestration       | LangChain LCEL        |
| Summarization           | Map-Reduce            |
| Text Embeddings         | Sentence Transformers |
| Vector Database         | ChromaDB              |
| Audio Processing        | PyDub, FFmpeg         |
| Video/Audio Acquisition | yt-dlp                |
| Environment Management  | python-dotenv         |

---

## 🏗️ System Architecture

The application follows a modular AI processing pipeline.

```mermaid
flowchart TD
    A[YouTube URL / Local Audio or Video] --> B[Audio Acquisition]
    B --> C[Audio Conversion and Normalization]
    C --> D[Audio Chunking]
    D --> E{Language Selection}
    E -->|English| F[OpenAI Whisper]
    E -->|Hinglish| G[Sarvam AI]
    F --> H[Complete Transcript]
    G --> H
    H --> I[AI Meeting Analysis]
    I --> J[Title Generation]
    I --> K[Map-Reduce Summarization]
    I --> L[Action Item Extraction]
    I --> M[Key Decisions and Open Questions]
    H --> N[Text Chunking]
    N --> O[Sentence Transformer Embeddings]
    O --> P[ChromaDB Vector Store]
    P --> Q[Semantic Retrieval]
    Q --> R[Mistral AI]
    R --> S[Context-Aware Meeting Chat]
    J --> T[Streamlit Dashboard]
    K --> T
    L --> T
    M --> T
    H --> T
    S --> T
```

## ⚙️ How It Works

1. **Input:** Provide a YouTube URL or a local audio/video file path.
2. **Audio Processing:** Extract audio, convert it into WAV format, normalize it and divide it into smaller chunks.
3. **Transcription:** Use Whisper for English or Sarvam AI for Hinglish transcription.
4. **Title Generation:** Generate a meaningful meeting title using Mistral Small.
5. **Summarization:** Apply a Map-Reduce approach to generate a comprehensive meeting summary.
6. **Information Extraction:** Identify action items, key decisions and unresolved questions.
7. **Vectorization:** Split the transcript into smaller chunks and generate semantic embeddings.
8. **RAG Pipeline:** Store embeddings in ChromaDB and retrieve relevant context for user queries.
9. **AI Chat:** Generate context-aware answers using Mistral AI.
10. **Results:** Display the complete meeting analysis through the Streamlit dashboard.

---

## 📂 Project Structure

```text
AI-Meeting-Assistant/
│
├── core/
│   ├── transcriber.py       # Whisper and Sarvam transcription
│   ├── summarizer.py        # Mistral-powered Map-Reduce summaries
│   ├── extractor.py         # Action items, decisions and questions
│   ├── rag_engine.py        # RAG pipeline and meeting Q&A
│   └── vector_store.py      # Embeddings and ChromaDB
│
├── utils/
│   └── audio_processor.py   # Audio extraction, conversion and chunking
│
├── app.py                   # Streamlit application
├── main.py                  # Main processing pipeline / CLI
├── test.py                  # Pipeline testing script
├── Requirements.txt         # Python dependencies
├── .gitignore
└── README.md
```

---

## 💻 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aryan-Raj404/AI-Meeting-Assistant.git
```

### 2. Navigate to the Project

```bash
cd AI-Meeting-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r Requirements.txt
```

### 6. Install FFmpeg

FFmpeg is required for audio extraction and conversion.

Download it from:

[https://ffmpeg.org/download.html](https://ffmpeg.org/download.html)

Ensure FFmpeg is installed and accessible through your system PATH.

### 7. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key
```

- **MISTRAL_API_KEY:** Required for meeting summarization, title generation, information extraction and RAG-based chat.
- **SARVAM_API_KEY:** Required when using Hinglish transcription.

English transcription uses the local Whisper model.

Keep your API keys private. Never commit your `.env` file to GitHub.

---

## ▶️ Running the Application

### Launch the Streamlit Dashboard

```bash
streamlit run app.py
```

The application will start locally. Open the URL displayed in your terminal, usually:

```text
http://localhost:8501
```

### Using the Application

1. Enter a YouTube URL or local audio/video file path in the sidebar.
2. Select the transcription language (English or Hinglish).
3. Click the **Analyse** button.
4. Wait for the audio processing and AI analysis pipeline to complete.
5. Explore the generated meeting title, transcript, summary, action items, decisions and open questions.
6. Use the AI chat interface to ask questions about the meeting.

### Run Through CLI

The project also provides a command-line entry point:

```bash
python main.py
```

Enter the YouTube URL or local file path when prompted, followed by the preferred transcription language.

---

## 🧩 Core AI Components

### 1. Speech-to-Text

Whisper performs local speech recognition, while Sarvam AI provides Hinglish-to-English transcription.

### 2. Map-Reduce Summarization

LangChain LCEL orchestrates a two-stage summarization workflow:

- Map: Summarize individual transcript chunks.
- Reduce: Combine intermediate summaries into a final meeting summary.

### 3. Structured Information Extraction

Separate LLM chains extract:

- Action items, owners and deadlines.
- Important decisions.
- Unresolved questions and follow-up topics.

### 4. Retrieval-Augmented Generation

The RAG pipeline uses:

- `all-MiniLM-L6-v2` for text embeddings.
- ChromaDB for persistent vector storage.
- Similarity-based retrieval for relevant transcript chunks.
- Mistral Small for grounded natural-language responses.

---

## 🔮 Future Enhancements

- Speaker identification and diarization.
- Meeting history and multi-meeting knowledge retrieval.
- Downloadable meeting reports in PDF format.
- Improved multilingual transcription.
- Real-time meeting transcription.
- Integration with platforms such as Zoom and Google Meet.
- Advanced meeting analytics and insights.

---

## 🔐 Security & Configuration

- Store API credentials in environment variables.
- Do not commit API keys, tokens or private configuration files.
- Keep `.env` and generated sensitive data excluded through `.gitignore`.
- Review third-party API usage and data privacy requirements before processing confidential recordings.

---

## 👨‍💻 Author

**Aryan Raj**

- GitHub: [@aryan-Raj404](https://github.com/aryan-Raj404)
- Repository: [AI-Meeting-Assistant](https://github.com/aryan-Raj404/AI-Meeting-Assistant)

---

\<p align="center">
&#x20; \<strong>Built with Python, LangChain and Generative AI ❤️\</strong>
\</p>

\<p align="center">
&#x20; ⭐ If you find this project useful, consider giving it a star!
\</p>
