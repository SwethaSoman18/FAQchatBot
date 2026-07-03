# 📚 Vector-Based Product FAQ Assistant

A simple semantic search chatbot that uses Sentence Transformers and FAISS to answer questions from a FAQ dataset.

## Features

- Upload FAQ CSV
- Generate text embeddings
- Semantic similarity search
- Fast retrieval using FAISS
- Gradio Web Interface

## Tech Stack

- Python
- Gradio
- Sentence Transformers
- FAISS
- Pandas

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/vector-faq-assistant.git
cd vector-faq-assistant
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python app.py
```

## CSV Format

Your CSV file must contain two columns:

```csv
question,answer
What is AI?,Artificial Intelligence is the simulation of human intelligence by machines.
What is Machine Learning?,Machine Learning is a subset of AI that learns from data.
```

## How It Works

1. Upload a FAQ CSV file.
2. Questions are converted into vector embeddings using Sentence Transformers.
3. Embeddings are stored in a FAISS vector index.
4. User queries are embedded and compared with stored vectors.
5. The most similar FAQ answer is returned.

## Example Questions

- What is AI?
- Explain Machine Learning.
- What is Deep Learning?
- Tell me about neural networks.

## Project Structure

```text
vector-faq-assistant/
│
├── app.py
├── requirements.txt
├── README.md
├── faq.csv
└── .gitignore
```

## License

MIT License