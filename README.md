# Text Summarizer App

A FastAPI web application that creates concise summaries with a fine-tuned T5 Hugging Face model.

## Run locally

```bash
git clone https://github.com/ali27-dev/text-summarizer-app.git
cd text-summarizer-app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload
```

Open http://127.0.0.1:8000 in a browser. The interactive API documentation is at http://127.0.0.1:8000/docs.

## Notes

The model weights are stored with Git LFS. Install [Git LFS](https://git-lfs.com/) before cloning if your Git installation does not already include it.
