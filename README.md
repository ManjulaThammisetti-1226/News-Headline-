# News-Headline-
import requests
from bs4 import BeautifulSoup

# News website URL
url = "https://www.bbc.com/news"

# Send GET request
response = requests.get(url)

# Parse HTML content
soup = BeautifulSoup(response.text, "html.parser")

# Find all headline tags
headlines = soup.find_all("h2")

# Open text file to save headlines
with open("headlines.txt", "w", encoding="utf-8") as file:
    
    for headline in headlines:
        text = headline.get_text().strip()
        
        if text != "":
            print(text)
            file.write(text + "\n")

print("Headlines saved to headlines.txt")
