[Dynadot Scraper](https://apify.com/lexis-solutions/dynadot-scraper?fpr=data)

# Dynadot Domain Auction Scraper

---

![banner](https://images.apifyusercontent.com/8v5g99GQiDJ98lm0-Jr8eQntEzxsWfqMHgDA_GpZOlk/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9DNFhuWHhML1NjcmVlbnNob3QtMjAyNS0xMi0wNy1hdC0xMC0xNy0zMi1QTS5wbmc.webp)

---

An Apify Actor for scraping domain auction listings from Dynadot's marketplace. This scraper extracts comprehensive auction data from both listing and detail pages.

## Features

- **Comprehensive Data Extraction**: domain name, age, bid history, current bid, time left, etc.
- **Any number of items**: You can specify how many items to scrape.
- **Proxy Support**: Configurable proxy rotation via Apify Proxy

## Input Schema

```
{
  "startUrls": [
    {
      "url": "https://www.dynadot.com/market/all-domain-auctions?keyword=&page_index=1&page_size=25&order_by=8&tld_0=com&price_2023=0%252C10000&character_count_2023=1%252C63&start_age=&end_age=&seller=&registrar=0&registrationDate=0-0&expirationDate=0&listingDate=0&start_with=&end_with=&minutes_end=&hours_end=&days_end=&start_starting_price=&end_starting_price=&estibot_appraisal_5=10000_-1"
    }
  ],
  "maxItems": 10,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

### Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `startUrls` | Array | Yes | Array of URLs to start scraping from |
| `maxItems` | Number | No | Maximum number of items to scrape (default: 10) |
| `proxyConfiguration` | Object | No | Apify proxy configuration |

## Output

The scraper outputs structured data for each domain auction:

```
{
    "domainName": "oneyoga.com",
    "url": "https://www.dynadot.com/market/auction/oneyoga.com",
    "timeLeft": "4d,20h",
    "currentBid": "$1900",
    "bids": 87,
    "visitors": -1,
    "appraisal": "$21695",
    "label": "DETAIL",
    "is_idn": false,
    "auction_id": 32842253,
    "auction_type": 0,
    "domain": "oneyoga.com",
    "utf8_name": "oneyoga.com",
    "bid_price": "1900",
    "bid_price_currency": "USD",
    "bidders": 18,
    "start_time": "2025/11/18 20:01 PST",
    "start_time_stamp": 1763524881000,
    "end_time": "2025/12/12 08:00 PST",
    "end_time_stamp": 1765555200000,
    "revenue": "0",
    "revenue_currency": "USD",
    "links": 23,
    "age": 0,
    "estibot_appraisal": "21695",
    "estibot_appraisal_currency": "USD",
    "estibot_appraisal_link": "https://www.dynadot.com/domain/appraisal",
    "expiration_date": "",
    "registration_date": "2025/11/18 01:03 PST",
    "renewal_price": "$10.88",
    "transfer_price": "$10.88",
    "can_pay_in_installment": false,
    "in_watchlist": false,
    "other_tld_domain_count": 31,
    "dotdb_tld_count": 32,
    "show_seller_info": false,
    "is_vote": false,
    "vote_count": 0,
    "start_price": "1.00",
    "start_price_currency": "USD",
    "accepted_bid_price": "1925",
    "scrapedAt": "2025-12-07T19:29:03.574Z"
  }
```

---

## 📞 Support & Feedback

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

---

## 💝 Support Our Work

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!