[Farmaplus Reviewss Spider](https://apify.com/getdataforme/farmaplus-reviewss-spider?fpr=data)

## Description

This Apify Actor scrapes detailed customer reviews from Farmaplus, Argentina's top online pharmacy, extracting ratings, titles, texts, and metadata for market analysis, sentiment tracking, and competitive intelligence....

---

# Farmaplus Reviewss Spider

## Introduction

The Farmaplus Reviewss Spider is a powerful Apify Actor designed to scrape customer reviews from Farmaplus, a leading Argentine online pharmacy. It extracts detailed review data from product pages, enabling businesses and researchers to gather authentic customer feedback efficiently. This tool is ideal for market analysis, sentiment tracking, and competitive intelligence in the e-commerce sector.

## Features

- **Comprehensive Review Extraction**: Captures full review details including ratings, titles, texts, reviewer names, dates, and verification status.
- **High Reliability**: Built with robust error handling to ensure consistent data collection from Farmaplus's dynamic pages.
- **Scalable Performance**: Processes multiple URLs concurrently, supporting large-scale scraping without compromising speed.
- **Structured Output**: Delivers clean, JSON-formatted data ready for integration into databases or analytics tools.
- **Customizable Inputs**: Accepts a list of product URLs for targeted scraping, allowing flexible use cases.
- **Real-Time Crawling**: Includes timestamps for when data was crawled, ensuring freshness and traceability.
- **Apify Integration**: Seamlessly runs on the Apify platform with built-in monitoring and export options.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | A list of URLs to product pages on Farmaplus from which to scrape reviews. Each URL must be a valid HTTP or HTTPS link. | ["[https://www.farmaplus.com.ar/konjac-esponja-facial-arcilla-roja-frances-piel-rosacea/p](https://www.farmaplus.com.ar/konjac-esponja-facial-arcilla-roja-frances-piel-rosacea/p)"] |

## Example Usage

### Input Configuration

```
{
  "Urls": [
    "https://www.farmaplus.com.ar/konjac-esponja-facial-arcilla-roja-frances-piel-rosacea/p"
  ]
}
```

### Output Example

```
[
  {
    "productId": "3871",
    "reviewId": "da76b70a-0116-11ed-835d-0250a6b39499",
    "rating": 5,
    "title": "La uso casi todos los dias",
    "text": "La uso casi todos los dias. La piel me queda mas suave. La recomiendo.",
    "reviewerName": "Aura",
    "date": "07/11/2022 12:42:07",
    "verifiedPurchaser": false,
    "approved": true,
    "crawled_date": "2026-03-10 18:24:40",
    "actor_id": "kXwcSc779SECBrVMI",
    "run_id": "vleQE6ml2PdQprnb4"
  },
  {
    "productId": "3871",
    "reviewId": "ddd04597-0116-11ed-835d-0a72b08da459",
    "rating": 3,
    "title": "La uso hace mucho tiempo por la ma\u00f1ana y por la noche",
    "text": "La uso hace mucho tiempo por la ma\u00f1ana y por la noche. Es tan suave que parece una caricia y lo que m\u00e1s necesitaba lo cumple: deja la piel hidratada. Esta Jonkac es para pieles maduras y/o secas! Maravillosa.",
    "reviewerName": "andrea",
    "date": "07/11/2022 12:42:07",
    "verifiedPurchaser": false,
    "approved": true,
    "crawled_date": "2026-03-10 18:24:40",
    "actor_id": "kXwcSc779SECBrVMI",
    "run_id": "vleQE6ml2PdQprnb4"
  }
]
```

## Use Cases

- **Market Research**: Analyze customer sentiment on pharmaceutical products to identify trends and preferences.
- **Competitive Intelligence**: Compare review ratings and feedback across similar products from Farmaplus competitors.
- **Price Monitoring**: Track reviews alongside pricing data to assess value perceptions.
- **Content Aggregation**: Collect user-generated content for blogs, reports, or social media insights.
- **Academic Research**: Gather data for studies on consumer behavior in health and beauty sectors.
- **Business Automation**: Automate review collection for dashboards or CRM integrations.

## Installation and Usage

1. Search for "Farmaplus Reviewss Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs an array of JSON objects, each representing a single review. Key fields include:

- `productId`: Unique identifier for the product.
- `reviewId`: Unique review identifier.
- `rating`: Numerical rating (e.g., 1-5).
- `title`: Review headline.
- `text`: Full review content.
- `reviewerName`: Name of the reviewer.
- `date`: Original review date.
- `verifiedPurchaser`: Boolean indicating if the reviewer purchased the item.
- `approved`: Boolean for review approval status.
- `crawled_date`: Timestamp of data extraction.
- `actor_id` and `run_id`: Apify-specific identifiers for traceability.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---