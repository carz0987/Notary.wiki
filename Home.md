# Notary

**Notary** is a lightweight, open-source AI assistant that turns recorded or uploaded audio/video into professional summaries and transcripts — all in your browser.

Built with:
- 🎧 OpenAI Whisper for transcription  
- 🧠 GPT (gpt-4o) for summarization and Q&A  
- 🌐 Gradio for a simple, elegant Web UI  

---

## 🚀 Features

- 🎙️ **Record or upload** audio/video files (supports `.mp3`, `.wav`, `.mp4`, etc.)  
- 📝 **Automatic transcription** with Whisper  
- 📌 **Clean bullet-point summaries** using GPT  
- 💬 **Built-in AI companion** to answer questions based only on the notes  
- ⬇️ **Downloadable** `.txt` file with both transcript & summary  
- 🔒 Local, private, and OpenAI key-controlled  

---

## ⚙️ Installation

### 1. Install The Repo

Click on the green "<> Code" button, then click "Download ZIP". Extract the contents, then open up your VSCode and open the folder.

### 2. Set Up a Virtual Environment
```bash
python -m venv venv
source venv/bin/activate      # On Windows: venv\Scripts\activate
```

### 3. Install Requirements
```bash
pip install -r requirements.txt
```

### 4. Set Your OpenAI API Key
Create a .env or export it in your shell:
```bash
export OPENAI_API_KEY=your-api-key   # macOS/Linux
set OPENAI_API_KEY=your-api-key      # Windows
```
💡 Get your key at https://platform.openai.com/account/api-keys

### ▶️ Running the App
From the project root:

```bash
python app.py
```

This will launch the Gradio interface at:

```cpp
http://127.0.0.1:7860
```

Use your browser to interact.

### 🎛 Usage Guide
**Tab 1:** “🎤 Record Audio”
Click Record from your microphone.

Click Stop when you’re done.

Hit Transcribe & Summarize.

View the summary and download the full notes file.

**Tab 2:** “📁 Upload File”
Upload a supported file (.mp3, .wav, .mp4, .m4a, .webm)

Hit Transcribe & Summarize.

View the summary and download the full notes file.

**Tab 3:** “💬 Ask Your Notes”
After summarizing, go to Ask Your Notes.

Enter a question (e.g. “What were the key takeaways?”).

The AI will answer only using your transcript & summary.

### 📄 Output
*/output/note_summary.txt*

- Contains the full transcript under “📝 Transcript:”
- Contains the GPT-generated summary under “📌 Summary:”
- Available for download after each run.

### 💡 Notes & Tips
**MP3 Conversion:** All inputs are auto-converted to .mp3 via pydub for optimal API performance.

**Max File Size:** 25 MB (OpenAI API limit).

**Supported Formats:** .mp3, .wav, .mp4, .m4a, .webm.

### 🛠️ Troubleshooting
**Model not found** → Ensure you use a valid model name (e.g. whisper-1 for transcription).

### 🧠 Powered By
[openai](https://pypi.org/project/openai/)

[gradio](https://www.gradio.app/)

[pydub](https://pydub.com/)

