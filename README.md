# Test Automation - Pixelssuite

## 📌 Description
This project contains an automated test for the Pixelssuite website using Playwright.

The test verifies the preview functionality of image format conversion.

---

## ⚙️ Requirements
- Python 3.x
- Playwright

---

## 🛠️ Installation
Run the following commands:

pip install playwright openpyxl  
python -m playwright install  

---

## ▶️ Run the Test
Execute the script using:

python image_preview_test.py --slow-mo-ms 2000  

---

## 📂 Files Included

- image_preview_test.py → Automation script  
- sample.png → Test image file  
- execution_results.csv → Test result  
- results/preview_pass.png → Screenshot of test execution  

---

## 📊 Output
The script will:
- Upload a PNG image  
- Check if preview is displayed  
- Save result in CSV file  
- Capture a screenshot  

---

## 👨‍💻 Author
SILOMY A C S  
IT23774070
