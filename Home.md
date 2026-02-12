Shizuka AI - GitHub Wiki
Welcome to the Shizuka AI documentation. Shizuka is a powerful, voice-activated Python assistant designed for productivity, system control, and AI-driven conversations.

📋 Overview
Shizuka AI uses the OpenRouter API to provide intelligent responses from multiple models like DeepSeek, Mistral, and Llama. It features a unique lazy-loading module system to ensure the fastest possible startup times by only loading libraries when they are needed.

🚀 Features
1. 🤖 AI Intelligence
Multi-Model Support: Automatically switches between DeepSeek-Chat, Mistral-7B, and Llama-3.1 based on the query type (e.g., Coding, Math, or Creative tasks).

Contextual Awareness: Follows a specific professional persona and maintains a conversation history of the last 100 interactions.

2. 🎙️ Voice & Automation
Speech Recognition: Hands-free control using Google Speech Recognition.

Text-to-Speech: Natural voice feedback via pyttsx3.

WhatsApp Automation: Automatically send messages or initiate calls via WhatsApp Desktop using screen coordinate calibration.

3. 🛠️ System Controls
Hardware Control: Voice commands to adjust system volume and screen brightness.

App Management: Open and close essential applications like Chrome, Notepad, Calculator, and CMD.

PC Maintenance: Capture screenshots or empty the Recycle Bin with simple voice prompts.

4. 📅 Productivity & Fun
Reminders & Notes: Set time-based reminders and save quick voice notes to a local file.

Dynamic Learning: Teach Shizuka new facts (e.g., "Learn that Python is a versatile language") which she will store and recall later.

Special Events: Built-in recognition for the Developer's birthday, Python's anniversary, and Valentine's week.

📦 Building the Executable (.exe)
If you want to run Shizuka as a standalone Windows application without needing Python installed, follow these steps:

Prerequisites
Install PyInstaller:

Bash
pip install pyinstaller
Build Command
Since the project uses lazy loading, you must manually include the hidden imports in the build command:

Bash
pyinstaller --noconfirm --onefile --console --name "Shizuka_AI" --hidden-import "openai" --hidden-import "pywhatkit" --hidden-import "pyttsx3" --hidden-import "speech_recognition" --hidden-import "pyautogui" --hidden-import "psutil" --hidden-import "PIL" --hidden-import "requests" "Voice-Assistant.py"
Important Notes for EXE:
The dist Folder: After running the command, your Shizuka_AI.exe will be located in the dist folder.

First Run: On the first launch, the EXE will prompt you for your OpenRouter API key and screen coordinates for WhatsApp calls.

Admin Rights: Some features (like emptying the Recycle Bin or system shutdowns) may require running the EXE as an Administrator.

🛠️ Project Structure
Once run, the assistant manages the following files locally:

configa.json: Stores your OpenRouter API key.

screen_config.txt: Stores calibrated screen coordinates for calls.

learning_data.json: Stores user-taught information.

reminders.json: Tracks scheduled reminders.

voice_notes.txt: Text log of all voice notes taken.

👨‍💻 About the Developer
Shizuka AI was developed by Abu Tanim (Mr. Tan), a passionate Python Developer and CSE student at Premier University.

GitHub: [mrtan-official](https://github.com/mrtan-official)