# Yindeng NPL Announcement Analysis

## 📌 Project Overview

This project extracts structured information from PDF announcements published by the Yindeng Center (银登中心), focusing on:

- Transfer Announcements（转让公告）
- Transfer Result Announcements（转让结果公告）

The workflow is implemented in a Jupyter Notebook (`.ipynb`) and outputs a structured Excel report for weekly analysis.

---

## 🌐 Data Source

Official Yindeng Center announcement page:

https://www.yindeng.com.cn/xxpl/xxpl_bldkzr/bldkzr_zrgg/index_461.html

Notes:

- No login required
- Refresh page to get latest announcements
- PDFs can be downloaded manually

---

## ⚙️ Main Features

- Batch read PDF files
- Extract key fields from announcements
- Clean and standardize data
- Generate weekly summary tables
- Export results to Excel
- Auto-generate summary text

---

## 📁 Project Structure

```text
project/
├─ Yindeng_Transfer_Announcement_Analysis.ipynb
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ data/
│  ├─ transfer_announcements/
│  └─ transfer_results/
```

---

## 🚀 How to Run

1. Install dependencies

pip install -r requirements.txt

2. Prepare PDF files

Download PDFs from the official website and place them into:

./data/transfer_announcements
./data/transfer_results

3. Modify parameters (IMPORTANT)

In the notebook, update the parameter section:

ANNOUNCEMENT_FOLDER = Path("./data/transfer_announcements")
RESULT_FOLDER = Path("./data/transfer_results")

WEEK_START = "202X-XX-XX"
WEEK_END = "202X-XX-XX"
WEEK_LABEL = "Week XX, 202X"

EXCEL_OUTPUT_NAME = "yindeng_weekly_result.xlsx"

4. Run the notebook

Execute cells in order:

Step 0 → Step 0.5 → Step 1–5 → Step 6–10 → Step 11 → Step 12

---

## 📊 Output

The script generates an Excel file containing:

Transfer Announcements
Weekly detail table
Summary statistics
Grouped analysis by asset type
Grouped analysis by seller
Transfer Results
Weekly detail table
Summary statistics
Grouped analysis by seller
Grouped analysis by buyer

---

## ⚠️ Notes

PDF formats may vary across announcements
Some PDFs may not contain structured text
Extraction rules may need adjustment
Manual validation is recommended

---

## 📄 License

This project is intended for research and educational purposes only.

---
