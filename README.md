# Text Summarization AI

A small text summarization app with a FastAPI backend and a Streamlit frontend. The backend uses Hugging Face Transformers with `facebook/bart-large-cnn` to generate summaries from long text input.

## Features

- FastAPI REST API for text summarization
- Streamlit web interface for entering text and viewing summaries
- Text preprocessing to clean whitespace and limit input length
- Configurable minimum and maximum summary lengths

## Project Structure

```text
text-summarization-ai/
├── app/
│   ├── main.py            # FastAPI application and API routes
│   ├── preprocessing.py   # Text cleaning and truncation helpers
│   ├── schemas.py         # Pydantic request/response models
│   └── summarizer.py      # Hugging Face summarization wrapper
├── frontend/
│   └── streamlit_app.py   # Streamlit frontend
├── data/                  # Local datasets or sample inputs
├── requirements.txt
└── README.md
```

## Requirements

- Python 3.10+
- pip
- Internet access on first run so Transformers can download the model files

## Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

## Run the API

From the project root, start the FastAPI backend:

```powershell
uvicorn app.main:app --reload
```

The API will be available at:

- `http://127.0.0.1:8000`
- Interactive docs: `http://127.0.0.1:8000/docs`

## Run the Streamlit App

In a second terminal, keep the API running and start the frontend:

```powershell
streamlit run frontend/streamlit_app.py
```

The Streamlit app will open in your browser and send summarization requests to `http://127.0.0.1:8000`.

## API Endpoints

### `GET /`

Returns a welcome message.

### `GET /models`

Returns the available summarization models and the default model.

### `POST /summarize`

Request body:

```json
{
  "text": "Paste a long article or paragraph here.",
  "max_summary_length": 130,
  "min_summary_length": 30
}
```

Example response:

```json
{
  "original_text": "Paste a long article or paragraph here.",
  "summary": "Generated summary text."
}
```

## Notes

The first summarization request may take longer because the Hugging Face model needs to download and load into memory. For large models, performance is better with a machine that has enough RAM and, optionally, GPU support.
