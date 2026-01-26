# 🚗 Car Finance Assistant (Streamlit Application)

## 📌 Project Description
Car Finance Assistant is a Python-based Streamlit web application that helps users analyze and understand car-related financial details such as loan amount, EMI, and overall cost analysis.  
The application also supports extracting useful information from PDF documents and images using OCR techniques.

This project is suitable for academic mini projects, Streamlit practice, and beginner-level financial applications.

---

## 🎯 Objectives
- To assist users in planning car finances
- To calculate and analyze car loan EMI
- To provide an interactive and simple financial assistant
- To demonstrate the use of Streamlit with Python

---

## ✨ Features
- 🚘 Car loan EMI calculation  
- 💰 Car finance and cost analysis  
- 📊 Interactive charts and visualizations  
- 📄 PDF text extraction using PDFPlumber  
- 🖼️ Image text extraction using Tesseract OCR  
- 🌐 User-friendly Streamlit interface  

---

## 🛠️ Technologies & Libraries Used
- Python  
- Streamlit  
- Pandas  
- NumPy  
- Plotly  
- Requests  
- PDFPlumber  
- Pytesseract  
- Pillow  
- Streamlit Lottie  

---

## 📂 Project Structure

car_finance_assistant/
│
├── car_finance_assistant_complete.py
├── README.md
├── requirements.txt
└── assets/


---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/your-username/car-finance-assistant.git
cd car-finance-assistant

pip install streamlit pandas numpy requests plotly pdfplumber pillow pytesseract streamlit-lottie

Windows
Download from:
https://github.com/UB-Mannheim/tesseract/wiki

(Add Tesseract to Environment Variables)

streamlit run car_finance_assistant_complete.py
http://localhost:8501


Output

Displays car loan EMI and finance calculations

Shows interactive charts and graphs

Extracts information from PDF and image files
