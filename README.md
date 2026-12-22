# College FAQ Chatbot UI

A small browser-based chatbot interface built with HTML, CSS, and JavaScript. It responds to a set of hard-coded college and greeting questions; it does not call an AI service or backend.

## Features

- Expandable chat panel with text input
- Scripted responses and suggested follow-up questions
- Optional speech-to-text input using the browser's Web Speech API when supported

## Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/prasadbhavsar15/chatbot.git
   ```
2. Open `index.html` in a modern browser, or serve the folder locally:
   ```bash
   python3 -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

Speech recognition availability depends on the browser and its permissions; the text chat remains the primary interface. The page loads Google Fonts from the internet.
