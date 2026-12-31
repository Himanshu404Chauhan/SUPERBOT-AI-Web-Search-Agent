# 🤖 SUPERBOT — AI-Powered Web Search Assistant

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-AI%20Agent-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/LangGraph-Agent%20Memory-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Groq-LLM-red?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
</p>

<p align="center">
  <b>Your Intelligent AI Assistant for Smarter Answers and Real-Time Web Search.</b>
</p>

---

## 🌟 About The Project

**SUPERBOT** is an AI-powered conversational assistant built using Python, LangChain, LangGraph, Groq and Streamlit.

It combines the power of Large Language Models (LLMs) with Google Search capabilities to provide intelligent, informative and context-aware responses.

Unlike a traditional chatbot that relies only on its pre-trained knowledge, SUPERBOT can use Google Search to retrieve relevant web information and help users get answers to their queries.

The application also supports streaming responses, allowing users to see AI-generated answers progressively instead of waiting for the entire response.

With integrated conversation memory, SUPERBOT maintains conversational state and provides a more interactive chatbot experience.

### 🎯 Project Goal

To build an intelligent AI agent that can:

- Understand natural language queries.
- Search the web using Google Search.
- Generate meaningful responses using an LLM.
- Stream responses in real time.
- Maintain conversational context using memory.
- Provide a simple and interactive chat interface.

---

## ✨ Key Features

### 🧠 1. AI-Powered Conversations
- Uses Groq-powered Large Language Models.
- Understands natural language questions.
- Generates intelligent and context-aware responses.
- Handles different types of user queries.

### 🔎 2. Google Search Integration
- Integrates Google Search through Serper API.
- Allows the AI agent to access web search functionality.
- Helps retrieve relevant information for user queries.
- Extends the capabilities of the LLM beyond its internal knowledge.

### ⚡ 3. Real-Time Response Streaming
- Implements LangChain's streaming functionality.
- Displays AI responses progressively.
- Improves user experience by reducing perceived waiting time.
- Provides an interactive conversational experience.

### 💬 4. Conversation Memory
- Uses LangGraph's `MemorySaver` checkpointer.
- Maintains conversation state across interactions.
- Uses thread-based conversation management.
- Stores chat history using Streamlit session state.

### 🎨 5. Interactive Web Interface
- Built using Streamlit.
- Provides a clean chat-based interface.
- Supports user input through chat input.
- Displays previous messages during the session.

### 🔐 6. Environment Variable Management
- Uses Python dotenv for environment configuration.
- Keeps API credentials outside the source code.
- Supports secure API key management through `.env`.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | Building and managing AI agents |
| LangGraph | Agent execution and conversation checkpointing |
| Groq | Fast LLM inference |
| GPT-OSS-20B | Language model |
| Google Serper API | Google Search integration |
| Streamlit | Interactive web interface |
| Python-dotenv | Environment variable management |

---

## 🏗️ Project Architecture

SUPERBOT follows an AI agent-based architecture where the user interacts with the Streamlit interface, the LangChain agent processes the query, and the model can use Google Search whenever required.

```text
                👤 USER
                   |
                   v
          +------------------+
          |  Streamlit UI    |
          |  Chat Interface  |
          +------------------+
                   |
                   v
          +------------------+
          |   User Query     |
          +------------------+
                   |
                   v
          +------------------+
          | LangChain Agent  |
          +------------------+
                   |
            +------+------+
            |             |
            v             v
      +-----------+  +-------------+
      |  Groq LLM |  | Google      |
      | GPT-OSS   |  | Search Tool |
      | 20B       |  | (Serper API)|
      +-----------+  +-------------+
            |             |
            +------+------+
                   |
                   v
          +------------------+
          | LangGraph Memory |
          |   Checkpointer   |
          +------------------+
                   |
                   v
          +------------------+
          | Streaming Output |
          +------------------+
                   |
                   v
             AI RESPONSE
```

---

## ⚙️ How It Works

The application follows these steps:

**1. Environment Initialization**

Loads environment variables from the `.env` file using `python-dotenv`.

**2. LLM Initialization**

Initializes the Groq chat model using LangChain's `ChatGroq` integration.

**3. Search Tool Integration**

Creates a Google Search wrapper using `GoogleSerperAPIWrapper` and registers it as an available agent tool.

**4. Memory Initialization**

Initializes LangGraph's `MemorySaver` checkpointer to manage conversation state.

**5. Agent Creation**

Creates an AI agent using `create_agent()` with:
- Groq LLM
- Google Search tool
- Memory checkpointer
- Custom system prompt

**6. User Interaction**

The user enters a query through Streamlit's chat input component.

**7. Agent Execution**

The agent processes the query and decides how to respond, including using the Google Search tool when needed.

**8. Streaming Response**

The application uses `agent.stream()` to receive response chunks and progressively display the generated answer.

**9. Conversation History**

The conversation messages are maintained using Streamlit session state.

---

## 📂 Project Structure

```text
SUPERBOT/
│
├── app.py                 # Main Streamlit application
│
├── .env                   # API credentials (not committed)
│
├── .gitignore             # Ignored files
│
├── requirements.txt       # Project dependencies
│
└── README.md              # Project documentation
```

---

## 🚀 Getting Started

Follow these instructions to run SUPERBOT locally.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/SUPERBOT.git
```

### 2. Navigate to the Project Directory

```bash
cd SUPERBOT
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory.

Add your API credentials:

```env
GROQ_API_KEY=your_groq_api_key
SERPER_API_KEY=your_serper_api_key
```

**Get your API keys:**

- Groq API: https://console.groq.com/
- Serper API: https://serper.dev/

Make sure you never upload your `.env` file to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

---

## 📦 Dependencies

Install the main dependencies using:

```bash
pip install streamlit langchain langchain-groq langchain-community langgraph python-dotenv
```

Or create a `requirements.txt` file:

```text
streamlit
langchain
langchain-groq
langchain-community
langgraph
python-dotenv
```

---

## 💡 Example Use Cases

SUPERBOT can be used for:

- 🔍 Searching for information on the internet.
- 📚 Learning and understanding technical concepts.
- 💻 Getting programming-related explanations.
- 🌍 Exploring general knowledge topics.
- 📰 Finding information about current topics.
- 🤖 Interacting with an AI assistant through natural language.

---

## 🔮 Future Improvements

SUPERBOT is an evolving project. The following features can make it even more powerful:

- [ ] Add conversation-specific thread IDs.
- [ ] Implement persistent chat history.
- [ ] Add chat history management and conversation reset.
- [ ] Improve the Streamlit UI with custom styling.
- [ ] Add support for multiple LLM providers.
- [ ] Implement better error handling and API failure management.
- [ ] Display search sources and references in responses.
- [ ] Add file upload and document-based question answering.
- [ ] Integrate Retrieval-Augmented Generation (RAG).
- [ ] Deploy the application for public access.

---

## 🔒 Security

- API credentials are managed through environment variables.
- The `.env` file should never be committed to version control.
- API keys should be kept private.
- Use a `.gitignore` file to exclude sensitive configuration files.

Example `.gitignore`:

```text
.env
venv/
__pycache__/
*.pyc
.streamlit/secrets.toml
```

---

## 🧑‍💻 Author

**Himanshu Chauhan**

AI/ML & Generative AI Enthusiast | Python Developer

Interested in building intelligent applications using:

- Python
- LangChain
- LangGraph
- Generative AI
- Large Language Models
- AI Agents

---

## ⭐ Support

If you find this project interesting or useful, consider giving it a ⭐ on GitHub!

Your support motivates me to build more exciting AI-powered applications.

---

<p align="center">
  <b>Built with ❤️ using Python, LangChain, LangGraph & Groq.</b>
</p>

<p align="center">
  🚀 <b>SUPERBOT — Ask Anything. Get Smarter Answers.</b>
</p>
