# Job Insights

A Chrome extension for searching remote developer job listings and emailing the results to yourself. A Flask backend scrapes listings from RemoteOK, stores them in MongoDB and serves them to the extension popup.

## Features

- **Chrome extension popup:** sign in with your name and email, then search jobs by title and company
- **Job scraper:** collects remote developer job listings (title, company, link) from RemoteOK with BeautifulSoup
- **MongoDB storage:** scraped listings are saved and searched from the database
- **Email results:** sends the matching jobs to your inbox in one click
- **Daily refresh:** a background scheduler re-scrapes listings every 24 hours
- **Web version:** the same search is also available as a web page served by Flask

## Tech stack

Chrome Extensions (Manifest, popup HTML/CSS/JS) · Python · Flask · MongoDB (PyMongo) · BeautifulSoup · yagmail

## How it works

```
Chrome extension popup  ──HTTP──▶  Flask API (127.0.0.1:5000)
                                     ├── /login       save user, start session
                                     ├── /scrape      search stored jobs by title/company
                                     ├── /mail        email matching jobs to the user
                                     ├── /mongostore  scrape RemoteOK and store listings now
                                     └── /api         start the daily scrape scheduler
                                            │
                                RemoteOK ──▶ scraper.py ──▶ MongoDB
```

## Run it locally

1. **Start the backend**
   ```bash
   pip install -r requirements.txt requests beautifulsoup4
   cd Job_Insights
   python app.py                 # http://127.0.0.1:5000
   ```
   Set your MongoDB connection in `mongodb.py`. To send emails, set a Gmail address and [app password](https://support.google.com/accounts/answer/185833) in `app.py`.

2. **Load the extension**
   - Open `chrome://extensions` and turn on **Developer mode**
   - Click **Load unpacked** and select the `extension/` folder
   - Click the Job Insights icon in the toolbar

3. **Fill the database:** send a POST request to `/mongostore` once, or call `/api` to start the daily scheduler.

<!-- Optional: add a screenshot of the popup here -->
