# 📝 Notary

**Notary** is a local AI assistant that turns your recorded or uploaded audio into clean, professional notes — right from your browser.

It combines the power of:
- 🧠 OpenAI Whisper for transcription
- 📌 GPT-4o for summarization and Q&A
- 🌐 Gradio for an easy-to-use web interface

---

## 🚀 Features

- 🎙️ Record audio or upload existing `.mp3`, `.wav`, `.mp4`, `.m4a`, or `.webm`
- 🔄 Automatic audio conversion to `.mp3` for consistent performance
- 📝 Full-text transcription via Whisper
- 📌 Clean, bullet-point summaries via GPT
- 💬 Ask questions about your notes (AI assistant answers based only on transcript + summary)
- ⬇️ Download transcript + summary as `.txt`
- 🛡️ Local and privacy-friendly — nothing is stored online

---

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/notary.git
cd notary
``` 
### 2. Set Up a Virtual Environment
bash
Copy
Edit
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
3. Install Requirements
bash
Copy
Edit
pip install -r requirements.txt
4. Set Your OpenAI API Key
Either create a .env file or set it in your terminal:

bash
Copy
Edit
# macOS/Linux
export OPENAI_API_KEY=your-api-key

# Windows CMD
set OPENAI_API_KEY=your-api-key
🔑 Get your key here: https://platform.openai.com/account/api-keys

▶️ Running Notary
bash
Copy
Edit
cd ui
python app.py
The app will open in your default browser or be available at:

cpp
Copy
Edit
http://127.0.0.1:7860
🧭 Interface Guide
🎤 Tab 1: Record Audio
Click to record using your microphone

Click Transcribe & Summarize

View the summary and download full notes

📁 Tab 2: Upload File
Upload an .mp3, .wav, .mp4, etc.

Click Transcribe & Summarize

View summary and download notes

💬 Tab 3: Ask Your Notes
Ask questions about your notes

The AI will only answer using the transcript and summary

💡 Notes
All files are converted to .mp3 before processing (using pydub + ffmpeg)

Transcription is performed by OpenAI Whisper (whisper-1)

Summarization and Q&A are powered by gpt-4o

Max input size is 25 MB (OpenAI file limit)

🧪 Output
A note_summary.txt file is created in /output/

Includes:

Full transcript

Bullet-point summary

Automatically downloadable from the interface

🛠 Requirements
Python 3.8+

openai, gradio, pydub

FFmpeg installed and available in your system path

Install FFmpeg:

macOS: brew install ffmpeg

Ubuntu: sudo apt install ffmpeg

Windows: Download and add to PATH

🧠 Powered By
OpenAI Whisper

OpenAI GPT-4o

Gradio

Pydub