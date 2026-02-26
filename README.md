⚖️ Disclaimer
This tool is for educational and research purposes only. Users are responsible for complying with the target website's Terms of Service and local privacy laws. The developer assumes no liability for misuse of this software.

# 📸 OnlyFans Social Media Scraper

This automated tool is designed to crawl OnlyFans directories and profiles to extract valuable social media metadata. It specifically targets secondary platform links (Instagram, TikTok, Twitter, etc.) and engagement stats, consolidating them into a structured CSV format.

## ✨ Features
- **Anti-Bot Detection**: Utilizes `undetected-chromedriver` to bypass common scraping protections and Cloudflare challenges.
- **Deep Link Extraction**: Automatically navigates from directory listings to individual profiles to find hidden social media buttons.
- **URL Cleaning**: Includes regex logic to decode and clean redirected Instagram URLs.
- **Deduplication**: Intelligently skips previously scraped profiles to save time and bandwidth.
- **CSV Export**: Generates a clean `profiles.csv` containing names, URLs, likes, and social media links.

## 🛠️ Technical Workflow
1. **Initialization**: Launches an undetected Chrome instance with optimized arguments.
2. **Pagination**: Iterates through the directory pages based on user-provided base URLs.
3. **Data Parsing**: Uses BeautifulSoup to extract profile cards and `WebDriverWait` to ensure elements are loaded.
4. **Social Discovery**: Visits each OnlyFans profile to scrape cross-platform social media icons/links.

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Google Chrome installed
- Required Python packages
