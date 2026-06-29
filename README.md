# Multi-Language Live Voice Translation

A Python-based live voice translation application that simulates a phone call between two users speaking different languages. The system captures spoken voice, translates it into a selected target language, and plays the translated speech as audio in real time.

## Features
- Real-time speech recognition  
- Automatic language translation  
- Voice-only output (no text display)  
- Call-style interface (Answer / End Call)  
- Multi-language support:
  - English  
  - Telugu  
  - Hindi  
  - Tamil  
  - Kannada  
  - Malayalam  

## Technologies Used
- Python  
- Kivy (UI)  
- SpeechRecognition  
- deep-translator (Google Translator)  
- gTTS (Text-to-Speech)  

## How It Works
1. Listens to the user's voice input  
2. Converts speech to text  
3. Translates text to the selected language  
4. Converts translated text to speech and plays audio  

## How to Run
1. Install Python 3.9 or above  
2. Install required libraries:
   pip install kivy SpeechRecognition deep-translator gTTS pyaudio
3. Run the application:
   python main.py

## Use Cases
- Real-time multilingual communication  
- Language learning  
- Voice-based translation systems  
- Assistive communication  

## Author
Lakshmi Prasanna Ponnaganti  
Personal Project  

## License
This project is developed for learning and personal use.
