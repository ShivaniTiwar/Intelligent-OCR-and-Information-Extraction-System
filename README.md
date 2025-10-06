# Intelligent-OCR-and-Information-Extraction-System
This canvas contains a complete, runnable prototype of an Intelligent OCR + Information Extraction pipeline built with Python. It focuses on practicality (works with photographed/scanned documents), modularity, and easy improvement paths (swap detection/recognition/NER models).
# create venv
python -m venv venv
source venv/bin/activate # or venv\Scripts\activate on Windows


# install
pip install -r requirements.txt

opencv-python
numpy
pillow
easyocr
pytesseract
imutils
pandas
spacy
regex
streamlit
python-dotenv
# For spaCy NER model (english)
spacy-transformers
# Optional (better layout-aware NER):
transformers
datasets
accelerate


# If using Tesseract OCR engine, install tesseract on your OS separately.

intelligent-ocr/
├─ requirements.txt
├─ README.md
├─ pipeline.py # main pipeline (preprocess -> OCR -> NER -> output)
├─ preprocess.py # image enhancement utilities
├─ ocr_engine.py # wrapper around EasyOCR and/or Tesseract
├─ ner.py # entity extraction (spaCy + regex rules)
├─ app_streamlit.py # demo web app
├─ utils.py # helpers (I/O, JSON export)
└─ samples/
└─ invoice_sample.jpg
