# Integrating Oxylabs' Residential Proxies with AIOHTTP

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/61-proxy-integrations.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Python&color=brightgreen" />](https://github.com/topics/python) 
[<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping) 
[<img src="https://img.shields.io/static/v1?label=&message=Residential%20Proxy&color=blueviolet" />](https://github.com/topics/residential-proxy) 
[<img src="https://img.shields.io/static/v1?label=&message=Aiohttp&color=blue" />](https://github.com/topics/aiohttp) 
[<img src="https://img.shields.io/static/v1?label=&message=Asyncio&color=yellow" />](https://github.com/topics/asyncio)

This repository shows how to send requests through [Oxylabs' Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877)
from Python's asynchronous HTTP client, `aiohttp` — both ways of authenticating, how to verify the
proxy is working, and a runnable project that collects data from multiple pages concurrently.

- [What is aiohttp proxy integration?](#what-is-aiohttp-proxy-integration)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is aiohttp proxy integration?

[aiohttp](https://docs.aiohttp.org/) is an asynchronous HTTP client and server library for
Python. Integrating it with a proxy means routing every request the client makes through an
Oxylabs exit node, so a single event loop can hold many concurrent requests open and each one
leaves from a different IP address.

aiohttp takes a proxy per request or per session, and supports username-and-password
authentication, which is what [Oxylabs' Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877) use. The rest of this
guide shows both authentication styles, how to confirm the proxy is in use, and a complete
project that collects data from several pages at once.

## Requirements for the Integration

For the integration to work you'll need to install `aiohttp` library, use `Python 3.6` 
version or higher and Residential Proxies. <br> If you don't have `aiohttp` library, 
you can install it by using `pip` command:

```bash 
pip install aiohttp
```

You can get Residential Proxies from the [Oxylabs website](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877).

## Proxy Authentication

There are 2 ways to authenticate proxies with `aiohttp`.<br>
The first way is to authorize and pass credentials along with the proxy URL
using `aiohttp.BasicAuth`:

```python
import aiohttp

USER = "user"
PASSWORD = "pass"
END_POINT = "pr.oxylabs.io:7777"
 
async def fetch():
    async with aiohttp.ClientSession() as session:
        proxy_auth = aiohttp.BasicAuth(USER, PASSWORD)
        async with session.get(
                "https://ip.oxylabs.io/location", 
                proxy="http://pr.oxylabs.io:7777", 
                proxy_auth=proxy_auth ,
        ) as resp:
            print(await resp.text())
```

The second one is by passing authentication credentials in proxy URL:

```python
import aiohttp

USER = "user"
PASSWORD = "pass"
END_POINT = "pr.oxylabs.io:7777"

async def fetch():
    async with aiohttp.ClientSession() as session:
        async with session.get(
                "https://ip.oxylabs.io/location", 
                proxy=f"http://{USER}:{PASSWORD}@{END_POINT}",
        ) as resp: 
            print(await resp.text())
```

In order to use your own proxies, adjust `user` and `pass` fields with your 
Oxylabs account credentials.

## Testing Proxies

To see if the proxy is working, try visiting https://ip.oxylabs.io/location. 
If everything is working correctly, it will return an IP address of a proxy 
that you're currently using.

## Sample Project: Extracting Data From Multiple Pages

To better understand how residential proxies can be utilized for asynchronous 
data extracting operations, we wrote a sample project to scrape product listing 
data and save the output to a `CSV` file. The proxy rotation allows us to send 
multiple requests at once risk-free – meaning that we don't need to worry about 
CAPTCHA or getting blocked. This makes the web scraping process extremely fast 
and efficient – now you can extract data from thousands of products in a matter 
of seconds!

```python
import asyncio
import time
import sys
import os

import aiohttp
import pandas as pd
from bs4 import BeautifulSoup

USER = "user"
PASSWORD = "pass"
END_POINT = "pr.oxylabs.io:7777"

# Generate a list of URLs to scrape.
url_list = [
    f"https://books.toscrape.com/catalogue/category/books_1/page-{page_num}.html"
    for page_num in range(1, 51)
]


async def parse_data(text, results_list):
    soup = BeautifulSoup(text, "lxml")
    for product_data in soup.select("ol.row > li > article.product_pod"):
        data = {
            "title": product_data.select_one("h3 > a")["title"],
            "url": product_data.select_one("h3 > a").get("href")[5:],
            "product_price": product_data.select_one("p.price_color").text,
            "stars": product_data.select_one("p")["class"][1],
        }
        results_list.append(data)  # Fill results_list by reference.
        print(f"Extracted data for a book: {data['title']}")


async def fetch(session, sem, url, results_list):
    async with sem:
        async with session.get(
            url,
            proxy=f"http://{USER}:{PASSWORD}@{END_POINT}",
        ) as response:
            await parse_data(await response.text(), results_list)


async def create_jobs(results_list):
    sem = asyncio.Semaphore(4)
    async with aiohttp.ClientSession() as session:
        await asyncio.gather(
            *[fetch(session, sem, url, results_list) for url in url_list]
        )


if __name__ == "__main__":
    results = []
    start = time.perf_counter()

    # Different EventLoopPolicy must be loaded if you're using Windows OS.
    # This helps to avoid "Event Loop is closed" error.
    if sys.platform.startswith("win") and sys.version_info.minor >= 8:
        asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())

    try:
        asyncio.run(create_jobs(results))
    except Exception as e:
        print(e)
        print("We broke, but there might still be some results")

    print(
        f"\nTotal of {len(results)} products from {len(url_list)} pages "
        f"gathered in {time.perf_counter() - start:.2f} seconds.",
    )
    df = pd.DataFrame(results)
    df["url"] = df["url"].map(
        lambda x: "".join(["https://books.toscrape.com/catalogue", x])
    )
    filename = "scraped-books.csv"
    df.to_csv(filename, encoding="utf-8-sig", index=False)
    print(f"\nExtracted data can be found at {os.path.join(os.getcwd(), filename)}")
```

If you want to test the project's script by yourself, you'll need to install 
some additional packages. To do that, simply download `requirements.txt` file 
and use `pip` command:

```bash 
pip install -r requirements.txt
```

## Practical use cases

| Use case | What the integration gives you |
| --- | --- |
| Concurrent crawling | Hundreds of in-flight requests from one event loop, each leaving through a different exit IP |
| Paginated collection | A long list of product or listing pages fetched in parallel rather than one after another |
| Geo-specific checks | The same URL requested through several countries in one run, to compare what each market sees |
| Long-running jobs | A session kept open across thousands of requests, with rotation handled at the proxy rather than in your code |
| Availability monitoring | Scheduled checks of the same endpoints, spread across IPs so no single address carries the whole schedule |
| Async pipelines | A fetch stage that feeds parsing and storage without blocking, which is the reason to use aiohttp in the first place |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS and SOCKS5, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.9% uptime, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Does aiohttp support HTTPS proxies?

aiohttp routes HTTPS requests through an HTTP proxy using the `CONNECT` method, which is what the `proxy=` argument in the examples below does. Passing an `https://` scheme in `proxy=` is not supported by aiohttp itself.

### How do I send the proxy username and password?

Either inline in the proxy URL (`http://user:pass@pr.oxylabs.io:7777`) or as a separate `aiohttp.BasicAuth` object passed as `proxy_auth`. Both are shown below; the second keeps credentials out of the URL that gets logged.

### Do I get a new IP on every request?

With the rotating endpoint, yes — each request is assigned an exit node from the pool. If you need the same IP across several requests, use a sticky session entry node instead; see the [session control documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/session-control?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877).

### Can one run cover several countries at once?

Yes. Residential and Mobile Proxies accept up to 20 comma-separated ISO 3166-1 alpha-2 country codes in the `cc` username parameter, which suits the geo-specific use case above: one event loop, one proxy URL, exit nodes spread across every market in the list in proportion to the pool available in each.

```python
USER = "customer-USERNAME-cc-DE,FR,GB,US,LT"
END_POINT = "pr.oxylabs.io:7777"

# ... proxy=f"http://{USER}:{PASSWORD}@{END_POINT}"
```

City, state, ZIP and ASN targeting do not apply alongside a country list. The [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877) covers the parameter in full.

### Can I choose the country the request comes from?

Yes. Country, city, state and ZIP targeting are set in the proxy username, or through a country-specific entry node. The [location settings documentation](https://developers.oxylabs.io/products/proxies/residential-proxies/location-settings?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877) lists the parameters.

## Learn more

- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877) — the product used in this guide
- [Residential Proxies documentation](https://developers.oxylabs.io/products/proxies/residential-proxies?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877) — authentication, session control and targeting
- [Pricing](https://oxylabs.io/pricing/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877)
- [All proxy integrations](https://github.com/oxylabs/proxy-integrations) — the same guide for Selenium, Puppeteer, Playwright, Scrapy and more
- [Oxylabs documentation](https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=aiohttp-proxy-integration&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
