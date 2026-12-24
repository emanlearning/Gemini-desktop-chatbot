# Gemini Desktop Chatbot

A desktop chat app built with Python, PyQt6, and the Google Gemini API. You type a message, press Send, and the bot answers in the same window.

## Features

- Simple chat window with a message history
- Type a message and press Enter or click Send
- Replies come from Google Gemini
- The window stays responsive while waiting, because the API call runs in a background thread

## Tech used

- Python
- PyQt6 for the interface
- Google Gemini API (google-genai SDK)
- Threading

## Project files

- main.py: the PyQt6 window, the input box, and the Send button
- backend2.py: the ChatBot class that talks to Gemini (this is the one the app uses)
- backend.py: my first attempt using the OpenAI API, kept for reference

## How to run

1. Install the libraries:

```
pip install PyQt6 google-genai
```

2. Get a Gemini API key from Google AI Studio.
3. Open backend2.py and put your key where the API key is set.
4. Start the app:

```
python main.py
```

## How it works

When you send a message, main.py shows it in the chat area and starts a background thread. That thread asks the ChatBot class for a reply from Gemini and adds it to the chat area when it arrives.

## What I learned

- Building a desktop interface with PyQt6
- Calling the Gemini API from Python
- Using threads so the interface does not freeze
- Switching an app from one AI provider to another by keeping the backend in its own class
