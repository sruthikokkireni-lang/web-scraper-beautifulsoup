import requests
from bs4 import BeautifulSoup
import pandas as pd

# Website URL
url = "https://quotes.toscrape.com/"

# Send request
response = requests.get(url)

if response.status_code == 200:
    soup = BeautifulSoup(response.text, "html.parser")

    quotes_data = []

    # Find all quote blocks
    quotes = soup.find_all("div", class_="quote")

    # Extract quote and author
    for quote in quotes:
        text = quote.find("span", class_="text").get_text(strip=True)
        author = quote.find("small", class_="author").get_text(strip=True)

        quotes_data.append({
            "Quote": text,
            "Author": author
        })

    # Save to CSV
    df = pd.DataFrame(quotes_data)
    df.to_csv("output.csv", index=False)

    print("Web scraping completed successfully!")
    print(df)

else:
    print(f"Error: Unable to access the website. Status Code: {response.status_code}")