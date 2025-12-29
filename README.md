# LangChain Chatbot with Local Ollama

A simple chatbot built with **LangChain** and **Streamlit** that uses a locally running **Ollama** LLM.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.40%2B-red)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-green)

## Features

- 🤖 Chat with a local LLM (Llama 3.2)
- 🚀 Fast responses with Ollama
- 🎨 Simple Streamlit UI
- 🔒 Runs completely locally - no API keys required

## Prerequisites

1. **Python 3.10+** installed
2. **Ollama** installed and running locally
   - Download from [ollama.ai](https://ollama.ai)
   - Pull a model: `ollama pull llama3.2:1b`

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/mohitpatel1904/Langchain_Chatbot_with_Local_Ollama.git
   cd Langchain_Chatbot_with_Local_Ollama
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Make sure Ollama is running with your model:
   ```bash
   ollama run llama3.2:1b
   ```

## Usage

Run the Streamlit app:
```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501` and start chatting!

## Project Structure

```
├── app.py              # Main Streamlit application
├── requirements.txt    # Python dependencies
├── .env               # Environment variables (optional)
└── README.md          # This file
```

## Configuration (Optional)

To enable LangChain tracing, create a `.env` file with:
```
LANGCHAIN_API_KEY=your_api_key_here
```

Then uncomment the tracing lines in `app.py`.

## License

MIT License
