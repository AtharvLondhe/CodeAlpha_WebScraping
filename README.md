https://github.com/AtharvLondhe/CodeAlpha_WebScraping.git 

import requests
from bs4 import BeautifulSoup
import pandas as pd

url = "https://books.toscrape.com/"

response = requests.get(url)
soup = BeautifulSoup(response.text, "html.parser")

books = []

for book in soup.find_all("article", class_="product_pod"):
    title = book.h3.a["title"]
    price = book.find("p", class_="price_color").text

    books.append([title, price])

df = pd.DataFrame(books, columns=["Book Title", "Price"])

df.to_csv("books_data.csv", index=False)

print("CSV File Created Successfully!")
