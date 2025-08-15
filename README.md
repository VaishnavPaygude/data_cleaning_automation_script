# ✨ Data Cleaning Automation Script 🧹
Automate your CSV data cleaning process with this simple and powerful Python script!  
Easily handle **duplicates, missing values, and messy column names** — all with one click.

---

## 🔥 Features
- 🗑️ **Remove duplicate rows** automatically  
- 📝 **Standardize column names** → lowercase, underscores instead of spaces  
- 🧩 **Handle missing values** smartly  
  - 🗂️ **Categorical** → Fill with Mode  
  - 🔢 **Numerical** → Fill with Mean (less skewed) or Median (if skewed)  
- 🚫 Drop remaining rows with missing data (if any)  
- 💾 Save cleaned data in a **dedicated `cleaned_data/` folder**

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/VaishnavPaygude/data_cleaning_automation_script.git
cd data_cleaning_automation_script
