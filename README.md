# Algerian Lawyers Web Scraper

This project is a simple **web scraping script** that extracts information about lawyers in Algeria from [avocatalgerien.com](https://avocatalgerien.com/).  
It collects details such as lawyer names, categories, and stores the data in structured formats (JSON/CSV).

---

## 📌 Features
- Scrapes multiple pages of lawyer listings.
- Extracts:
  - Lawyer name
  - Category / Competences
  - Phone number
  - Address
  - Rating (stars)
- Collects available **categories** from the website.
- Saves results as:
  - `loyer.json` → Lawyer details
  - `category.csv` → List of categories

---

## ⚙️ Technologies Used
- **Python 3**
- **Requests** → for sending HTTP requests  
- **BeautifulSoup (bs4)** → for parsing HTML  
- **Pandas** → for structuring and saving the data  

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/algerian-lawyers-scraper.git
   cd algerian-lawyers-scraper
