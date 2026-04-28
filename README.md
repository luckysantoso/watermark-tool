# Watermark Tool

100% client-side watermarking for images and PDFs. No server, no upload — everything runs in your browser.

## Features
- Watermark images (PNG/JPG/WEBP/etc.) and PDFs (every page)
- Adjust size (% of file width), opacity, and position (3×3 grid, default = center)
- Bring your own transparent PNG watermark

## Run locally
Just open `index.html` in a browser. (Or serve the folder: `python -m http.server`.)

## Deploy to GitHub Pages
1. Push this folder to a GitHub repo.
2. Repo → **Settings → Pages** → Source = `main` branch, root.
3. Visit `https://<user>.github.io/<repo>/`.

## Deploy to Streamlit
A static HTML app doesn't need Streamlit, but if you want it inside Streamlit:

```python
# streamlit_app.py
import streamlit as st, pathlib
st.set_page_config(page_title="Watermark Tool", layout="wide")
st.components.v1.html(pathlib.Path("index.html").read_text(encoding="utf-8"), height=1100, scrolling=True)
```
`requirements.txt`:
```
streamlit
```
Push to GitHub → deploy on https://share.streamlit.io.

## Tech
- HTML5 Canvas for image watermarking
- [pdf-lib](https://pdf-lib.js.org/) (CDN) for PDF watermarking
