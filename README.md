# NotebookLM

## Installation

### Basic installation
```bash
pip install notebooklm-py
```

### With browser login support (required for first-time setup)
```bash
pip install "notebooklm-py[browser]"
playwright install chromium
```

## Authentication

### Login

Authenticate by opening a browser window to complete sign-in:

```bash
notebooklm login
```

For organizations that require Microsoft Edge for SSO:

```bash
notebooklm login --browser msedge
```

## Usage

### Create a notebook and add sources

```bash
notebooklm create "My Research"
notebooklm use <notebook_id>
notebooklm source add "https://en.wikipedia.org/wiki/Artificial_intelligence"
notebooklm source add "./paper.pdf"
```

### Chat with your sources

```bash
notebooklm ask "What are the key themes?"
```

### Generate content

```bash
notebooklm generate audio "make it engaging" --wait
notebooklm generate video --style whiteboard --wait
notebooklm generate cinematic-video "documentary-style summary" --wait
notebooklm generate quiz --difficulty hard
notebooklm generate flashcards --quantity more
notebooklm generate slide-deck
notebooklm generate infographic --orientation portrait
notebooklm generate mind-map
notebooklm generate data-table "compare key concepts"
```

### Download artifacts

```bash
notebooklm download audio ./podcast.mp3
notebooklm download video ./overview.mp4
notebooklm download cinematic-video ./documentary.mp4
notebooklm download quiz --format markdown ./quiz.md
notebooklm download flashcards --format json ./cards.json
notebooklm download slide-deck ./slides.pdf
notebooklm download infographic ./infographic.png
notebooklm download mind-map ./mindmap.json
notebooklm download data-table ./data.csv
```
