# Detailed Setup Guide

Step-by-step instructions to get the project running on your machine.

---

## 1. Install Ollama

### Windows
1. Download the installer from [ollama.com/download](https://ollama.com/download).
2. Run the `.exe` and follow the prompts.
3. Open PowerShell and verify:
   ```powershell
   ollama --version
   ```

### macOS
```bash
brew install ollama
# or download from ollama.com/download
```

### Linux
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

---

## 2. Download the Qwen3 0.6B Model

```bash
ollama pull qwen3:0.6b
```

This downloads ~400 MB. The model is stored locally and reused across sessions.

---

## 3. Start the Ollama Server

```bash
ollama serve
```

Keep this terminal window open. The API will be available at `http://localhost:11434`.

You can verify it's running:
```bash
curl http://localhost:11434/api/tags
```

---

## 4. Set Up Python Environment

```bash
# Clone the repository
git clone https://github.com/<your-username>/prompt-engineering-ollama.git
cd prompt-engineering-ollama

# (Optional) Create a virtual environment
python -m venv .venv
source .venv/bin/activate    # macOS/Linux
# .venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## 5. Launch Jupyter

```bash
jupyter notebook
```

Open the `notebooks/` folder and start with `01-guidelines-for-prompting.ipynb`.

---

## 6. Verify Everything Works

Run this in any Python cell to confirm connectivity:

```python
import requests

r = requests.post("http://localhost:11434/api/generate", json={
    "model": "qwen3:0.6b",
    "prompt": "Say hello in one word.",
    "stream": False
})
print(r.json()["response"])
```

If you see a response, you're all set!

---

## Using a Different Model

You can swap `qwen3:0.6b` for any Ollama-supported model. Just pull it and update the `MODEL` variable in the notebooks:

```bash
ollama pull llama3.2:1b
```

```python
MODEL = "llama3.2:1b"
```

See the full model library at [ollama.com/library](https://ollama.com/library).
