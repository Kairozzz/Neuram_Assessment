# Neuram Technical Assessment

## Overview
This API provides two main features:
1. **CV Summarization:** Extracts text from a PDF resume and uses an LLM to parse Name, Location, and Experience.
2. **News Search:** Retrieves industry-specific news using the Tavily API.

## Setup & Installation

1. **Clone the repository**
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
3. **Environment Variables: Create a .env file with:**

OPENROUTER_API_KEY=your_key
TAVILY_API_KEY=your_key

**How to Run**

Option 1: Python (Direct)
Run on Terminal
uvicorn main:app --reload

OPEN http://localhost:8000/docs

Option 2: Docker (Containerized)
Run on Terminal
docker build -t neuram-assessment .
docker run -p 8000:8000 neuram-assessment

Important Notes & Limitations

    LLM Fallback: The API uses OpenRouter's free tier models. I have implemented a fallback mechanism. If the external AI service returns a 404 or 500 error (common with free tiers), the API will return a structured "Mock/Fallback" response to ensure the application does not crash.

    PDF Handling: The text extraction assumes standard text-based PDFs.