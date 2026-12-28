# TourRadar Tours Scraper: Python & JavaScript examples

Download multi-day tours from TourRadar for any country, region, city or river as JSON, CSV or Excel, with the price per person, discount, duration, operator and rating.

TourRadar is an online marketplace for organized multi-day tours, where many tour operators sell their trips side by side.

These examples use the [TourRadar Tours Scraper](https://apify.com/knagymate/tour-radar-tours-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by TourRadar.

## What you get

- **From-price per person** in the currency you choose (`pricePerPerson`, `priceCurrency`)
- **Discounts**: price before the discount, amount saved and percentage (`originalPricePerPerson`, `discountAmount`, `discountPercent`)
- **Length and route**: days, first and last city, route map (`durationDays`, `startCity`, `endCity`, `mapImage`)
- **Tour operator** and its TourRadar badge (`operatorName`, `operatorBadge`)
- **Review score** and number of reviews (`reviewsRating`, `reviewsCount`)
- **Filters** for price, length, travel style, accommodation and guide language (`maxPrice`, `maxDuration`, `adventureStyles`, `accommodationTypes`, `guideLanguages`)
- **Departure months**: only tours that leave when you want to travel (`departureMonths`)
- **Optional itinerary**, day by day, with included services (`itinerary`, `includedServices`)
- **Optional departures**: one date per month with its price (`departures`)
- **Optional operator statistics**: rating, response rate and number of tours (`operatorRating`, `operatorResponseRate`, `operatorToursCount`)

[FIELDS.md](FIELDS.md) describes every input and output field, with types, defaults and allowed values. [sample/sample.csv](sample/sample.csv) has 60 real rows. It holds the main columns of tours in Iceland, Portugal, Greece and Tanzania, taken from the examples below on 28 December 2026.

## Who it is for

- **Travel agencies:** compare the prices of similar tours before you make an offer
- **Tour operators:** see how your competitors price and discount the same destination
- **Deal and comparison sites:** list the current discounts of a destination
- **Travel writers and trip planners:** collect itineraries and routes for a country

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "search": "Portugal",
    "maxItems": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/tour-radar-tours-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("name"), item.get("durationDays"), item.get("pricePerPerson"), item.get("priceCurrency"), item.get("operatorName"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  search: "Portugal",
  maxItems: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/tour-radar-tours-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.name, item.durationDays, item.pricePerPerson, item.priceCurrency, item.operatorName);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own. Every example stops at 50 tours or fewer.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Compare tour prices in a country | Tours of 4 to 10 days in Italy that leave in April or May 2027, cheapest first. | [cheapest-tours.json](examples/cheapest-tours.json) | [Run it](https://apify.com/knagymate/tour-radar-tours-scraper) |
| Find the biggest discounts | Only discounted tours in Greece, sorted by TourRadar with the deepest discounts at the top. | [biggest-discounts.json](examples/biggest-discounts.json) | [Run it](https://apify.com/knagymate/tour-radar-tours-scraper) |
| Get departures and itineraries | Full details of 20 tours in Iceland: day-by-day plan, included services and one departure per month with its price. | [departures-and-itineraries.json](examples/departures-and-itineraries.json) | [Run it](https://apify.com/knagymate/tour-radar-tours-scraper) |
| Search by travel style and budget | Safaris in Tanzania of at least 5 days, up to 3,000 US dollars per person. | [safari-tours.json](examples/safari-tours.json) | [Run it](https://apify.com/knagymate/tour-radar-tours-scraper) |
| Compare short river cruises | River cruises on the Danube of up to 8 days. Rivers, islands and mountains work as a destination too. | [danube-river-cruises.json](examples/danube-river-cruises.json) | [Run it](https://apify.com/knagymate/tour-radar-tours-scraper) |
| See the most reviewed tours | The tours in Vietnam with the most reviews first, with their score and operator. | [most-reviewed.json](examples/most-reviewed.json) | [Run it](https://apify.com/knagymate/tour-radar-tours-scraper) |

## Integrations

- **Make, Zapier and n8n**: send tours with a high `discountPercent` to Google Sheets, Slack or Airtable.
- **Scheduled runs**: repeat a search every day and compare `pricePerPerson` by `tourId`.
- **Apify API**: start runs and read results from your own code, as in the scripts above.
- **AI agents**: let an assistant start the Actor and read the results through the [Apify MCP server](https://mcp.apify.com).

## FAQ

**What can I search for?** A country, region, city, island, river or mountain, with its English name. One destination per run. Tour links and operator pages don't work.

**What if a name means several places?** Set `destinationType`. `Mexico` as a `city` finds Mexico City. `resolvedDestination` in the results shows which place was searched.

**Why are the itinerary and the departures empty?** They are only filled with `includeTourDetails`, which makes a run take 3 to 4 times as long.

**Which currencies are there?** 6: EUR, USD, GBP, AUD, CAD and NZD. EUR lists the most tours. The prices in `departures` can be in another currency, see `departuresCurrency`.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of TourRadar and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [TourRadar Reviews Scraper](https://apify.com/knagymate/tourradar-reviews-scraper): guest reviews and ratings of tours and operators.
- [Klook Activities Scraper](https://apify.com/knagymate/klook-activities-scraper): tours, tickets and prices from Klook.

## Support

Found a bug or need another field? Open an issue on the [Issues tab of the Actor](https://apify.com/knagymate/tour-radar-tours-scraper/issues). The [Store page](https://apify.com/knagymate/tour-radar-tours-scraper) also shows the current price.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
