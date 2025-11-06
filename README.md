# thinkTank AI Assistant

## Overview

thinkTank is an AI-powered Help Desk Assistant built using FastAPI and Azure OpenAI's GPT-35 Turbo model. It provides users with intelligent answers to questions through a clean web interface and a convenient Chrome extension.

## Features

- Chat with a professional, friendly AI assistant.
- Supports advanced tools such as file search and code interpretation.
- Easy access via a Chrome extension popup.
- Backend powered by FastAPI and Azure OpenAI.
- Simple frontend served as static files.

## Getting Started

### Prerequisites

- Python 3.8+
- Azure OpenAI resource with GPT-35 Turbo access
- Chrome browser for the extension

### Installation

1. Clone this repository:
   
   ```bash
   git clone https://github.com/yourusername/thinkTank.git
   cd thinkTank
   ```

2. Create and activate a virtual environment:
   
   ```bash
   python -m venv venv
   source venv/bin/activate    # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in the root directory with your Azure OpenAI credentials:
   
   ```
   AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
   AZURE_OPENAI_KEY=your_api_key_here
   ```

### Running the Backend

Start the FastAPI server with:

```bash
uvicorn main:app --reload
```

The backend will be accessible at `http://localhost:8000`.

### Using the Chrome Extension

1. Load the `chrome_extension` folder as an unpacked extension in Chrome.  
2. Click the extension icon and then the "Open Frontend" button to open the assistant UI.  
3. Start chatting!

## Project Structure

- `main.py`: FastAPI backend with AI integration and API endpoints.  
- `static/`: Frontend assets served by FastAPI.  
- `chrome_extension/`: Chrome extension files (`manifest.json`, popup UI, scripts).

## Configuration

- Environment variables are loaded from `.env` for security.  
- CORS is enabled to allow frontend and extension communication.

## License

MIT License

---

For any questions or support, please contact [your email/contact info].
