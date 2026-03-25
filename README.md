# PDF vs HTML Style Comparator

Upload a PDF and an HTML file (or paste HTML code), and compare their text content, fonts, font sizes, colors, and bold/italic styles — side by side with diff highlighting.

## Quick Start (GitHub Codespace)

### 1. Open in Codespace
Click **Code → Codespaces → Create codespace on main**
Dependencies install automatically via `.devcontainer/devcontainer.json`.

### 2. Start the backend (Terminal 1)
```bash
cd backend
python main.py
```
Backend runs on `http://localhost:8000`

### 3. Start the frontend (Terminal 2)
```bash
cd frontend
npm run dev
```
Frontend runs on `http://localhost:3000`

### 4. Open the app
Codespace will show a popup to open port 3000 — click it!

## Manual Setup (without Codespace)

### Backend
```bash
cd backend
pip install -r requirements.txt
python main.py
```

### Frontend
```bash
cd frontend
npm install
npm run dev
```

## How to Use

1. **Upload a PDF** on the left side
2. **Set page range** (optional) — analyze specific pages only
3. **Provide HTML** on the right — paste code or upload a `.html` file
4. Click **Compare PDF vs HTML**
5. Browse results across tabs:
   - **Overview** — word counts, span counts, text preview
   - **Fonts** — which fonts are in PDF vs HTML, what's common, what's different
   - **Sizes** — font size comparison
   - **Colors** — color swatch comparison with visual previews
   - **Diffs** — every span-level mismatch with property-by-property breakdown
   - **Spans** — full side-by-side view of every text span

## What Gets Compared

| Property     | PDF Source                    | HTML Source                         |
|-------------|-------------------------------|-------------------------------------|
| Text         | Extracted via PyMuPDF         | Parsed via BeautifulSoup            |
| Font name    | Embedded font metadata        | CSS `font-family`                   |
| Font size    | PDF span size (pt)            | CSS `font-size` (converted to pt)   |
| Text color   | PDF color integer → hex       | CSS `color` → hex                   |
| Bold         | Font flags + font name        | `font-weight` + `<b>`/`<strong>`    |
| Italic       | Font flags + font name        | `font-style` + `<em>`/`<i>`        |

## API Endpoints

| Endpoint           | Method | Description                        |
|--------------------|--------|------------------------------------|
| `/api/analyze-pdf` | POST   | Upload PDF, get text + styles + images |
| `/api/analyze-html`| POST   | Send HTML, get text + styles       |
| `/api/compare`     | POST   | Upload both, get full comparison   |
| `/api/health`      | GET    | Health check                       |

## Project Structure

```
pdf-compare-app/
├── backend/
│   ├── main.py              # FastAPI server
│   ├── requirements.txt
│   └── uploads/             # Temp storage (auto-cleaned)
├── frontend/
│   ├── App.jsx              # React UI
│   ├── main.jsx             # Entry point
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── .devcontainer/
│   └── devcontainer.json    # Codespace auto-setup
└── README.md
```

## Tech Stack

- **Backend**: Python, FastAPI, PyMuPDF, BeautifulSoup, cssutils
- **Frontend**: React 18, Vite
- **Styling**: Inline styles (no external CSS framework)

## License

MIT
