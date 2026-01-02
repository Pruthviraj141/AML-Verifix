# 🚀 Local Deployment (IMMEDIATE)

## Quick Start Commands

```bash
# 1. Install Python dependencies
pip install -r requirements.txt

# 2. Run the application
uvicorn main:app --host 0.0.0.0 --port 8000

# 3. Open your browser
# Visit: http://localhost:8000
```

## Alternative: Using Python directly
```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

## For Development (Auto-reload)
```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**Total Time: 30 seconds (after pip install)**

## Troubleshooting
If you get import errors:
```bash
# Install missing packages individually
pip install fastapi uvicorn pillow easyocr pytesseract