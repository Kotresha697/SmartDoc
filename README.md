# SmartDoc – AI-Powered YouTube Content Intelligence & Document Assistant

<p align="center">
  <strong>Transform YouTube content and documents into meaningful insights using AI.</strong>
</p>

SmartDoc is an AI-powered application designed to simplify the way users explore, understand, and interact with digital content. It combines YouTube data extraction, transcript processing, Retrieval-Augmented Generation (RAG), and Large Language Models (LLMs) to help users retrieve relevant information and generate intelligent responses.

The application uses Python-based processing pipelines, the YouTube Data API, and Groq-powered AI capabilities to make content analysis more efficient and interactive.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [How SmartDoc Works](#how-smartdoc-works)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [API Configuration](#api-configuration)
- [Running the Application](#running-the-application)
- [Core Modules](#core-modules)
- [Security](#security)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [Author](#author)

---

## Project Overview

SmartDoc addresses the challenge of extracting useful information from large amounts of digital content.

Instead of manually watching lengthy videos, reading transcripts, or searching through documents, users can leverage AI-powered processing to access relevant information more efficiently.

The application integrates the following capabilities:

1. YouTube data retrieval.
2. Video transcript extraction and processing.
3. Retrieval-Augmented Generation (RAG).
4. Context-aware AI responses using Large Language Models.
5. Intelligent information retrieval from processed content.

The main objective is to create a centralized platform that makes information discovery faster, easier, and more accessible.

## Key Features

### 1. YouTube Data Integration
- Integrates with YouTube Data API v3.
- Retrieves relevant YouTube video information and comments.
- Processes extracted content for further analysis.
- Reduces the need for manual information collection.

### 2. Transcript Processing
- Extracts available YouTube video transcripts.
- Processes transcript content using Python.
- Organizes extracted information for downstream processing.
- Provides textual content that can be used by AI-based workflows.

### 3. Retrieval-Augmented Generation (RAG)
- Implements a Retrieval-Augmented Generation workflow.
- Retrieves relevant context before generating an AI response.
- Helps generate responses based on available content.
- Reduces reliance on general LLM knowledge alone.

### 4. AI-Powered Responses
- Integrates Groq API for Large Language Model capabilities.
- Generates natural-language responses.
- Uses retrieved information as context for response generation.
- Supports interactive information discovery.

### 5. Modular Architecture
- Separates transcript processing and RAG functionality.
- Maintains a structured Python project.
- Makes individual components easier to maintain and improve.

---

## How SmartDoc Works

The application follows a content-processing and AI-response workflow.

```text
             USER INPUT
                 |
                 v
       YouTube / Content Source
                 |
                 v
       YouTube Data API v3
                 |
                 v
       Content Extraction
                 |
          +------+------+
          |             |
          v             v
     Comments       Transcripts
          |             |
          +------+------+
                 |
                 v
        Text Processing
                 |
                 v
        RAG Processing
                 |
                 v
       Relevant Context
                 |
                 v
          Groq LLM API
                 |
                 v
       AI-Generated Response
                 |
                 v
           USER OUTPUT
```

### Workflow Explanation

1. **Input:** The user provides the required YouTube content or input through the application.
2. **Data Extraction:** The application retrieves relevant information using the YouTube API and transcript-processing functionality.
3. **Text Processing:** Extracted content is processed into a usable textual format.
4. **Retrieval:** The RAG module identifies relevant context for the user's query.
5. **AI Generation:** Retrieved context is passed to the Groq-powered language model.
6. **Output:** The application generates a response based on the processed information and retrieved context.

---

## System Architecture

SmartDoc follows a modular architecture consisting of the following layers:

| Layer | Responsibility |
|---|---|
| Application Layer | Handles user interaction |
| Data Extraction Layer | Retrieves YouTube information |
| Transcript Layer | Extracts and processes transcripts |
| Retrieval Layer | Finds relevant information |
| AI Integration Layer | Generates responses using Groq |
| Output Layer | Presents generated information |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Groq API | Large Language Model integration |
| YouTube Data API v3 | YouTube data retrieval |
| Retrieval-Augmented Generation | Context-based information retrieval |
| Jupyter Notebook | Development and experimentation |
| Git & GitHub | Version control and project management |
| python-dotenv | Secure environment configuration |

---

## Project Structure

```text
SmartDoc/
│
├── References/
│   ├── DOCS_TAB_IMPROVEMENTS.md
│   ├── TECHNICAL_README.md
│   └── VISUAL_GUIDE.md
│
├── src/
│   ├── Rag.py
│   ├── Rag.ipynb
│   ├── transcript.py
│   └── transcript.ipynb
│
├── app.py
├── requirements.txt
├── example.env
├── .gitignore
└── README.md
```

### File Description

| File | Description |
|---|---|
| `app.py` | Main application entry point |
| `src/Rag.py` | RAG implementation and AI-related processing |
| `src/transcript.py` | YouTube transcript extraction and processing |
| `src/Rag.ipynb` | Notebook for RAG development and experimentation |
| `src/transcript.ipynb` | Notebook for transcript processing experiments |
| `requirements.txt` | Python dependencies |
| `example.env` | Example environment configuration |
| `References/` | Technical documentation and visual references |

---

## Installation and Setup

Follow these steps to run SmartDoc locally.

### Prerequisites

Make sure you have installed:

- Python 3.10 or later
- Git
- pip
- A Groq API key
- A YouTube Data API v3 key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Kotresha697/SmartDoc.git
```

Navigate into the project directory:

```bash
cd SmartDoc
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the virtual environment.

**Windows:**

```powershell
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory.

Add your API credentials:

```env
GROQ_API_KEY=your_groq_api_key
YOUTUBE_API_KEY=your_youtube_api_key
```

Replace the placeholder values with your actual API credentials.

**Important:** Never upload your `.env` file or expose API keys in public repositories.

---

## API Configuration

### Groq API

Groq provides access to Large Language Models through its API.

Steps:

1. Visit [Groq Console](https://console.groq.com/).
2. Sign in to your account.
3. Generate an API key.
4. Store it in your local `.env` file.

### YouTube Data API v3

The YouTube Data API provides access to YouTube video-related information and comments.

Steps:

1. Visit [Google Cloud Console](https://console.cloud.google.com/).
2. Create or select a Google Cloud project.
3. Enable YouTube Data API v3.
4. Generate an API key.
5. Add the key to your `.env` file.

---

## Running the Application

After installing the dependencies and configuring the environment variables, run the application using:

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal to access the application.

If your application uses a different entry-point command, follow the command configured in the project.

---

## Core Modules

### RAG Module

The RAG module combines information retrieval with Large Language Model generation.

Its primary responsibilities include:

- Processing available textual content.
- Retrieving relevant information.
- Providing context to the language model.
- Generating context-aware responses.

### Transcript Module

The transcript module handles the extraction and processing of YouTube transcript information.

Its responsibilities include:

- Accessing available video transcripts.
- Extracting textual information.
- Processing transcript data.
- Preparing content for further AI-based analysis.

### Application Module

The main application connects the underlying modules and provides the user-facing application workflow.

---

## Security

Security is an important part of SmartDoc.

The project follows these practices:

- API keys are stored in environment variables.
- Sensitive configuration files are excluded using `.gitignore`.
- `example.env` contains placeholder values rather than actual credentials.
- API credentials should never be committed to Git.
- API keys should be revoked and regenerated if accidentally exposed.

---

## Future Enhancements

Potential improvements include:

- Support for PDF, DOCX, and additional document formats.
- Multi-document question answering.
- Improved semantic search and retrieval.
- Conversation history and chat memory.
- Source references for AI-generated answers.
- Better transcript summarization.
- Multi-language content support.
- User authentication and personalized workspaces.
- Cloud deployment and scalable processing.

---

## Contributing

Contributions and suggestions are welcome.

To contribute:

1. Fork this repository.
2. Create a new feature branch.
3. Implement your changes.
4. Test the functionality.
5. Submit a pull request.

---

## Author

**Kotresh DK**

Information Science and Engineering Student  
Bangalore Institute of Technology, Bengaluru

- GitHub: [@Kotresha697](https://github.com/Kotresha697)
- Project Repository: [SmartDoc](https://github.com/Kotresha697/SmartDoc)

---

## License

A license has not yet been specified for this repository. Please check the repository's licensing terms before reusing or distributing the project.

---
