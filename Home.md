# 📝 AI Note Assistant

The **AI Note Assistant** is a voice-enabled transcription and summarization tool. It lets you record or upload audio/video files, transcribe them using OpenAI Whisper, summarize the content using GPT-4o, and ask questions directly based on your notes.

---

## ✅ Features

- 🎤 Record audio using your microphone
- 📁 Upload `.mp3`, `.wav`, `.mp4`, `.m4a`, or `.webm` files
- 🔄 Converts all files to `.mp3` for consistent Whisper transcription
- 📝 Auto-transcribes and summarizes speech using OpenAI APIs
- 💬 Built-in AI companion for asking questions about your transcript
- ⬇️ Downloadable `.txt` file containing both the transcript and summary

---

## 🧰 Requirements

- Python 3.8+
- [ffmpeg](https://ffmpeg.org/download.html) (must be installed and added to PATH)
- An [OpenAI API key](https://platform.openai.com/account/api-keys)

---

## 📦 Installation

```bash
git clone https://github.com/your-username/ai-note-assistant.git
cd ai-note-assistant
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
