# 1min-chatbot

A simple interactive question-answering chatbot that uses the Roberta-base model and the NLTK Genesis corpus.

## Project Overview

- **Purpose**: Provides a CLI-based question-answering interface using pre-trained transformer models.
- **Main Technologies**:
  - **Python**: Core programming language.
  - **Transformers (Hugging Face)**: Specifically uses the `deepset/roberta-base-squad2` model via the `pipeline` API.
  - **NLTK**: Used to load the `genesis` corpus ("english-kjv.txt") as the context for answers.
  - **Docker**: For containerized execution.

## Architecture

The project consists of a single Python script `question_answering.py` that:
1.  Downloads necessary NLTK data (`genesis`).
2.  Loads the `english-kjv.txt` corpus as context.
3.  Initializes a Question Answering pipeline using `deepset/roberta-base-squad2`.
4.  Enters an interactive loop to receive user questions and print answers with confidence scores.

## Building and Running

### Prerequisites
- Python 3
- Libraries: `nltk`, `torch`, `transformers`

### Run Locally
1.  Install dependencies:
    ```bash
    pip install nltk torch transformers
    ```
2.  Run the script:
    ```bash
    python3 question_answering.py
    ```

### Run with Docker
1.  Build the Docker image:
    ```bash
    docker build -t 1min-chatbot .
    ```
2.  Run the container interactively:
    ```bash
    docker run -it 1min-chatbot
    ```

## Development Conventions

- **Interactive Loop**: The chatbot runs continuously until the user types `exit`.
- **Output Format**: Displays `[Confidence Score] | [Answer]`.
- **Context Source**: Hardcoded to use the Genesis corpus from NLTK.
