# AGRO-SEARCH

AGRO-SEARCH identifies plant leaf diseases from images and finds treatment guidance from a document corpus. It supports chili, potato, and tomato plants.

## Features

- Text search with TF-IDF ranking.
- Image classification with MobileNetV2 CNN models.
- Hybrid image classification followed by automatic document search.
- Indonesian disease-treatment corpus.

## Requirements 

- Python 3.11+
- Node.js 18+
- npm
- TensorFlow-compatible environment

## Project structure

```text
backend/
  app.py                 FastAPI application
  corpus/                Search documents and disease labels
  models/                Trained Keras models and class mappings
  utils/                 Search and classification logic
  train_model.py         Model training script
frontend/
  src/                   React application
  package.json           Frontend scripts and dependencies
```

## Backend setup

```bash
cd backend
python -m venv .venv

# Windows Git Bash
source .venv/Scripts/activate

pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

Backend API: `http://localhost:8000`

Health check: `http://localhost:8000/api/health`

Interactive API documentation: `http://localhost:8000/docs`

## Frontend setup

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the URL printed by Vite, usually `http://localhost:5173`.

The Vite development server proxies `/api` requests to `http://localhost:8000`.

## Production build

```bash
cd frontend
npm run build
```

The generated files are written to `frontend/dist`.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check backend and model status |
| GET | `/api/documents` | List corpus documents |
| POST | `/api/search` | Search documents using JSON `{ "query": "...", "top_n": 5 }` |
| POST | `/api/classify` | Classify an uploaded image with form fields `file` and `plant` |
| POST | `/api/classify-and-search` | Classify an image, then search treatment documents |

Supported `plant` values: `chili`, `potato`, `tomato`.

## Train a model

Training data must match the configured directory structure in `backend/train_model.py`.

```bash
cd backend
python train_model.py --plant chili
python train_model.py --plant potato
python train_model.py --plant tomato
```

Optional arguments:

```text
--data_dir PATH
--epochs N
--batch_size N
--lr RATE
```

Training updates the corresponding model and class-order files in `backend/models`.

## Troubleshooting

- `Gagal menghubungi server`: start the backend on port `8000`.
- Model loading errors: install the versions in `backend/requirements.txt` and verify the model files exist in `backend/models`.
- Upload errors: use an image file and select a supported plant type.
