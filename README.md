### Cara Scraping Data dari Situs Web APAPUN dengan Python (Bahkan yang Sulit)

package yang di pakai [crawl4ai](https://docs.crawl4ai.com/)

```
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

jalankan crawl4ai

```
crawl4ai-setup
```

### FILE MAIN DAN MAIN2

jalankan project tanpa uvicorn

```
python3 main.py
python3 main2.py
```

### FILE MAIN3

jalankan project dengan uvicorn

url: `https://www.codingwithroby.com`

```
uvicorn main3:app --reload
```

### FILE MAIN4

URL yang di inputan untuk test API untuk file main4.py

url: `https://www.codingwithroby.com/sitemap.xml`

jalankan project dengan uvicorn

```
uvicorn main4:app --reload
```

jika result nya `Server Error` dan menggunakan linux ubuntu install package berikut:

```
sudo apt update && sudo apt install -y \
  libnss3 libatk1.0-0 libatk-bridge2.0-0 libcups2 \
  libxcomposite1 libxdamage1 libxrandr2 libgbm1 \
  libasound2 libpangocairo-1.0-0 libxshmfence1 \
  libgtk-3-0 libdrm2 libx11-xcb1 libx11-dev

```

### AKSES

bisa akses di URL berikut jika menggunakan `uvicorn`

`http://127.0.0.1:8000/docs`
