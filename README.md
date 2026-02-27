# Screen Helper 🖥️

A desktop AI assistant that analyzes your screen using Google's Gemini 2.0 Flash.

## Features

- **Shift+Q** - Capture screen and analyze with Gemini AI
- **W** - Clear response overlay
- **System Tray** - Run in background
- **Settings** - Configure API key and preferences

## Setup

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Get Gemini API Key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey)
2. Create a new API key
3. Copy the key

### 3. Configure the App

1. Run the app: `python main.py`
2. Click "Settings"
3. Paste your Gemini API key
4. Click "Save Settings"

## Usage

1. **Capture & Analyze**: Press `Shift+Q` anywhere to screenshot and analyze
2. **Clear Response**: Press `W` to hide the overlay
3. **Background Mode**: Minimize to tray - hotkeys still work!

## What It Can Do

- 🧩 Solve puzzles and riddles
- 📝 Summarize documents
- 🔢 Solve math problems (with explanation)
- 👤 Identify people in images
- 🐛 Explain code errors
- 📊 Describe charts and graphs
- 💬 Read and summarize text

## Requirements

- Python 3.9+
- Windows 10/11 (for global hotkeys)
- Gemini API key from Google AI Studio
