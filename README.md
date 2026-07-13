# Automated Web Scraper with Scheduler

## Project Overview
The **Automated Web Scraper with Scheduler** is a Python-based application that automatically collects data from a website at regular intervals. The scraped data is stored in an SQLite database and exported to a CSV file for easy analysis and reporting.

This project demonstrates the basics of web scraping, database management, task scheduling, and data export using Python.

---

## Features

- Scrapes website data automatically.
- Stores scraped data in an SQLite database.
- Exports collected data to a CSV file.
- Runs periodically using a scheduler.
- Beginner-friendly and easy to modify.
- Simple and lightweight implementation.

---

## Technologies Used

- Python 3
- BeautifulSoup4
- Requests
- SQLite3
- Pandas
- Schedule

---

## Project Structure

```
Automated-Web-Scraper/
│
├── scraper.py
├── scraped_data.db
├── quotes.csv
├── README.md
└── requirements.txt
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Automated-Web-Scraper.git
```

### 2. Move into the Project Folder

```bash
cd Automated-Web-Scraper
```

### 3. Install Required Libraries

```bash
pip install requests beautifulsoup4 pandas schedule
```

---

## How to Run

Execute the Python script:

```bash
python scraper.py
```

The application will:

- Connect to the target website.
- Extract the required information.
- Store the data in SQLite.
- Export the database to a CSV file.
- Repeat the scraping process every 60 seconds.

Stop the program anytime using **Ctrl + C**.

---

## Database

The project automatically creates an SQLite database named:

```
scraped_data.db
```

Table Structure:

| Column | Description |
|---------|-------------|
| id | Unique ID |
| quote | Scraped Quote |
| author | Author Name |
| scraped_time | Date and Time of Scraping |

---

## CSV Output

The scraped data is exported to:

```
quotes.csv
```

This file can be opened using:

- Microsoft Excel
- Google Sheets
- LibreOffice Calc
- Any CSV Viewer

---

## Example Output

| ID | Quote | Author | Scraped Time |
|----|--------|---------|--------------|
| 1 | "The world as we have created it..." | Albert Einstein | 2026-07-13 10:15:20 |
| 2 | "It is our choices..." | J.K. Rowling | 2026-07-13 10:15:20 |

---

## Applications

- News data collection
- Product price monitoring
- Job listing collection
- Research and analytics
- Data mining
- Academic projects

---

## Future Enhancements

- Selenium support for dynamic websites.
- Celery integration for distributed scheduling.
- Email notifications after scraping.
- Web dashboard using Flask or Django.
- Duplicate record detection.
- Cloud database integration.
- Docker deployment.
- REST API support.

---

## Author

Developed as a Python Web Scraping Mini Project.
