# rmbg — AI Background Remover

A tiny web app that strips the background out of an image and gives it back to you as a transparent PNG.

I created this program while working as an eshop lister. I constantly needed a quick way of disposing of the background from product images — making their background transparent — instead of relying on Photoshop or other manual, click-by-click alternatives. Drop in an image, get a clean cutout back, move on to the next listing.

## How it works

- A small [Flask](https://flask.palletsprojects.com/) server serves a single drag-and-drop page.
- Uploaded images are passed through [`rembg`](https://github.com/danielgatis/rembg), which uses an AI model to segment the foreground from the background.
- The result is returned as a transparent PNG download.

## Requirements

- Python 3.8+

## Setup

```bash
python -m venv venv
source venv/bin/activate        # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
python app.py
```

Then open <http://localhost:5100> in your browser, drop an image onto the page, and the transparent PNG downloads automatically.

## Project layout

```
.
├── app.py              # Flask server + background-removal route
├── requirements.txt    # Python dependencies
└── templates/
    └── index.html      # Drag-and-drop upload page
```
