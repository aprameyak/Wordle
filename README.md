# Wordle

A Wordle clone with a React front end and a FastAPI backend.

## Overview

Wordle recreates the word game. Players guess a 5-letter word and get green, yellow and grey clues. The FastAPI backend asks the OpenAI API for the random word and can reset the game.

## Features

- Guess a 5-letter word with color-coded feedback
- Green for correct position, yellow for correct letter in the wrong position, grey for incorrect
- New game by resetting through the backend
- Random word chosen through the OpenAI API

## Tech Stack

- **Language:** JavaScript, Python
- **Framework:** React, FastAPI
- **Tools:** OpenAI API, python-dotenv, custom CSS

## Architecture

`backend/api.py` is a FastAPI app with CORS that gets a word from OpenAI. `frontend/src/` is the React client that renders the board and calls the API. The frontend folder has no committed `package.json`.

## Getting Started

### Prerequisites

- Python 3 and pip
- Node.js and npm
- An OpenAI API key

### Installation

```sh
git clone https://github.com/aprameyak/Wordle.git
cd Wordle
pip install fastapi uvicorn openai python-dotenv
```

### Usage

Put `OPENAI_API_KEY` in a `.env` file and start the backend:

```sh
cd backend
uvicorn api:app --reload
```

The React client in `frontend/` needs a React app scaffold around it, because its package manifest is not in the repository.

## License

MIT. See [LICENSE](LICENSE).
