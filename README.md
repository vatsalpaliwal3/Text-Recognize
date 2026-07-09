# 🔍 Text_Recognize - OCR Text Extraction Tool

A Python-based OCR (Optical Character Recognition) tool that extracts text from images using **Tesseract-OCR** and **Pytesseract**.

---

## 🛠️ Tech Stack

- Python
- Pytesseract
- Pillow (PIL)
- Tesseract-OCR Engine
- Jupyter Notebook

---

## 📁 Project Structure

```
Text_Recognize/
├── tesseract_downloaded/
│   └── tesseract-ocr-w64-s...   # Tesseract installer
├── img1.jpeg                     # Sample test image 1
├── img2.jpeg                     # Sample test image 2
├── img3.jpeg                     # Sample test image 3
├── ocr_testing.ipynb             # Testing notebook
├── pytesseract_testing.ipynb     # Main OCR notebook
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup & Installation

### 1. Install Tesseract-OCR

Download the Windows installer from:
> 🔗 https://github.com/UB-Mannheim/tesseract/wiki

After installing, note the path (usually):
```
C:\Users\<your-username>\AppData\Local\Programs\Tesseract-OCR\tesseract.exe
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 3. `requirements.txt`

```
pytesseract
Pillow
```

---



## 📌 Notes

- Works best with clear, high-contrast images
- Tested on **Windows** with **Tesseract-OCR v5.x**
- Make sure the Tesseract `.exe` path is correctly set before running

---

## 🔮 Future Scope

- 🌐 Multi-language OCR support
- 📄 PDF text extraction
- 🖼️ Batch image processing
- 🌐 Flask web app to upload and extract text from images

---

## 👩‍💻 Author

**Khushbu** | [GitHub](https://github.com/khushbu-77)