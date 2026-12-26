# AML Verifix

A FastAPI prototype for extracting information from PAN and Aadhaar images and checking it against mock identity records in Firebase.

## How it works

1. A browser form accepts document images.
2. EasyOCR extracts text and rule-based parsers identify candidate fields.
3. The verification step compares extracted information with a mock Firestore record when Firebase is configured.
4. The web interface displays the result.

The application falls back to an OCR-only test mode when Firebase is unavailable.

## Run locally

```bash
pip install -r requirements.txt
uvicorn main:app --host 127.0.0.1 --port 8000
```

Open `http://localhost:8000`. Firebase-backed verification needs your own authorised test project and local credentials file. Keep credentials out of version control.

See the [local setup guide](local-deployment-guide.md), [Railway guide](railway-deployment-guide.md) or [Render guide](render-deployment-guide.md) for more details.

This is a student prototype using mock identity records, not a certified KYC or AML service. Test with synthetic documents only.
