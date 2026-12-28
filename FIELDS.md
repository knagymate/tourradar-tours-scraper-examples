# Input and output fields of the TourRadar Tours Scraper

The names are the same as in the Actor on Apify.

## Input

| Field | Type | Default | Description |
|---|---|---|---|
| `search` | string | required | Where you want to travel: a country, region, city or river, e.g. Italy, South East Asia, Barcelona or Danube. The best match is used; if no place has this name, TourRadar's first result is used and the log says which one. |
| `destinationType` | string | `auto` | What kind of place the destination is. Auto finds it among every type. Pick a type when a name means more than one place, e.g. Mexico (country) or Mexico City (city), New York (state) or New York City (city). If nothing of that type is named like your destination, its first result is used, and the log says so. One of `auto`, `country`, `city`, `region`. |
| `maxItems` | integer | `100` | Maximum number of tours to scrape. At least 1. |
| `departureMonths` | array | – | Only tours that depart in these months, each as YYYY-MM (e.g. 2027-01). Leave empty to search all upcoming departures. |
| `adults` | integer | `2` | Number of adult travelers the prices are calculated for. At least 1. |
| `children` | integer | `0` | Number of children the prices are calculated for. At least 0. |
| `sortBy` | string | `relevance` | Order of the results, as on TourRadar's search page. One of `relevance`, `price_low_to_high`, `price_high_to_low`, `discount`, `reviews`. |
| `minPrice` | integer | – | Lowest from-price per person, in the selected currency. At least 0. |
| `maxPrice` | integer | – | Highest from-price per person, in the selected currency. At least 1. |
| `minDuration` | integer | – | Only tours lasting at least this many days. At least 1. |
| `maxDuration` | integer | – | Only tours lasting at most this many days. At least 1. |
| `onlyDiscounted` | boolean | `false` | Return only tours that currently have a discount. |
| `adventureStyles` | array | – | Only tours of any of these travel styles. Leave empty for all styles. Any of 16 values, such as `adventure`, `wildlife`, `bicycle`, `sailing`. |
| `accommodationTypes` | array | – | Only tours that use any of these accommodation types. Leave empty for all types. Any of 27 values, such as `hostel`, `hotel`, `home-stay`, `camping`. |
| `guideLanguages` | array | – | Only tours guided in any of these languages. Leave empty for all languages. Any of `english`, `german`, `italian`, `portuguese`, `french`, `spanish`, `chinese`, `dutch`, `russian`. |
| `currency` | string | `EUR` | Currency of the tour prices and of the price filter. TourRadar lists the most tours in EUR (the default); other currencies can return fewer tours. Departure prices in the full tour details keep the currency of the tour page, see departuresCurrency. One of `EUR`, `USD`, `GBP`, `AUD`, `CAD`, `NZD`. |
| `includeTourDetails` | boolean | `false` | Load each tour's own page on top of the search result: itinerary, all monthly departures with prices, operator statistics, rating breakdown, highlights, what's included and a few sample reviews. One extra request per tour, so runs take about 3–4× as long. |

## Output

`a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened. A value the site does not show is `null` or empty.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `tourId` | integer or string | TourRadar's ID of the tour, the same in every run | `259217` |
| `name` | string | Name of the tour | `7 Day - Iceland Ring Road & Snæfellsnes Peninsula…` |
| `url` | string | Link to the tour page | `https://www.tourradar.com/t/259217` |
| `durationDays` | integer | Length of the tour in days | `7` |
| `image` | string | Main photo | `https://cdn.tourradar.com/s3/tour/720x480/259217_653688dcb1b…` |
| `images` | array | Links to all photos |  |
| `mapImage` | string | Map of the route | `https://cdn.tourradar.com/s3/map/720x480/259217_7efd.png` |
| `operatorId` | integer | TourRadar's ID of the tour operator | `3274` |
| `operatorName` | string | Company that runs the tour | `BusTravel Iceland` |
| `operatorBadge` | string | TourRadar badge of the operator, such as `platinum`, `gold` or `silver`, or `unassigned` | `gold` |
| `startCity` | string | City where the tour starts | `Reykjavik` |
| `endCity` | string | City where the tour ends | `Reykjavik` |
| `reviewsRating` | number | Review score of the tour, 0-5. `0` when there are no reviews | `4.6` |
| `reviewsCount` | integer | Number of reviews of the tour | `112` |
| `pricePerPerson` | number | Current from-price per person | `1909.0` |
| `originalPricePerPerson` | number | Price per person before the discount, empty without one | `1675.0` |
| `discountAmount` | number | Amount saved per person, empty without a discount | `503.0` |
| `discountPercent` | number | Discount in percent, empty without one | `30.0` |
| `priceCurrency` | string | Currency of the prices per person | `EUR` |
| `description` | string | Description of the tour, in HTML. Filled with `includeTourDetails`. |  |
| `operatorRating` | number | Average rating of the operator, 0-5. Filled with `includeTourDetails`. | `4.5` |
| `operatorReviewsCount` | integer | Number of reviews of the operator. Filled with `includeTourDetails`. | `265` |
| `operatorResponseRate` | integer | Share of questions the operator answers, in percent. Filled with `includeTourDetails`. | `92` |
| `operatorResponseTimeHours` | integer | Usual response time of the operator, in hours. Filled with `includeTourDetails`. | `15` |
| `operatorToursCount` | integer | Number of tours the operator sells on TourRadar. Filled with `includeTourDetails`. | `13` |
| `ratingOverall` | number | Overall score in the rating breakdown, 0-5. Filled with `includeTourDetails`. | `4.6` |
| `ratingTransport` | number | Score for transport, 0-5. Filled with `includeTourDetails`. | `4.6` |
| `ratingFood` | number | Score for food, 0-5. Filled with `includeTourDetails`. | `4.2` |
| `ratingAccommodation` | number | Score for accommodation, 0-5. Filled with `includeTourDetails`. | `4.5` |
| `groupType` | array | Tags for the kind of group, such as `group`. Filled with `includeTourDetails`. | `group` |
| `guideType` | array | Tags for the guiding, such as `fully-guided`. Filled with `includeTourDetails`. | `fully-guided` |
| `physicalRating` | array | Tags for how demanding the tour is. Filled with `includeTourDetails`. |  |
| `highlights` | array | Short facts about the tour, such as group size and age range. Filled with `includeTourDetails`. | `Gold Operator` |
| `includedServices` | array | What the price includes, such as `Accommodation` or `Transport`. Filled with `includeTourDetails`. | `Accommodation` |
| `countries` | array | Countries visited. Filled with `includeTourDetails`. | `Iceland` |
| `cities` | array | Cities and sights visited. Filled with `includeTourDetails`. | `Thingvellir National Park` |
| `priceBasedOn` | string | What the price is based on, such as `Twin Room`. Filled with `includeTourDetails`. | `Twin Room` |
| `departuresCurrency` | string | Currency of the prices in `departures`, can differ from `priceCurrency`. Filled with `includeTourDetails`. | `EUR` |
| `nextDepartureDate` | string | First date in `departures`. Filled with `includeTourDetails`. | `2026-12-31` |
| `departures` | array | One departure per month, each with `departureDate`, `priceTotal` and `pricePromotion`. Filled with `includeTourDetails`. | `{"departureDate": "2026-12-31", "priceTotal": 1909.0,…` |
| `itinerary` | array | The plan of the tour, each part with `dayFrom`, `dayTo`, `title` and `description`. Filled with `includeTourDetails`. |  |
| `faqCount` | integer | Number of questions and answers on the tour page. Filled with `includeTourDetails`. | `15` |
| `sampleReviews` | array | A few reviews of the tour, with author, rating and text. Filled with `includeTourDetails`. | **personal** |
| `search` | string | The destination you searched for | `Iceland` |
| `resolvedDestination` | string | The place TourRadar searched | `Iceland` |
| `resolvedDestinationType` | string | Type of that place, or `free_text` if no place was found | `country` |
| `departureMonths` | array | The departure months you set |  |
| `adults` | integer | The number of adults you set | `2` |
| `children` | integer | The number of children you set | `0` |
| `scrapedAt` | string | Time the tour was read, in UTC | `2026-12-28T15:42:24Z` |
