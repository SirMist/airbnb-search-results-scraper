[Airbnb Search Results Scraper](https://apify.com/easyapi/airbnb-search-results-scraper?fpr=data)

Extract comprehensive data from Airbnb search results with this powerful scraper. Get detailed information about listings, including pricing, ratings, locations, and more - all in structured JSON format.

## Features ✨

- Extract detailed listing information including IDs, titles, and URLs
- Get comprehensive pricing data (nightly rates, total prices, price breakdowns)
- Collect property ratings and review counts
- Extract precise location coordinates
- Get high-resolution property images
- Capture property badges and special designations
- Support for multiple search URLs
- Configurable maximum items limit
- Built-in proxy support
- Automatic pagination handling
- Stealth browser technology

## Output Data 📊

The actor provides rich, structured data for each listing including:

- Listing ID and URL
- Property title and name
- Rating information (average rating and review count)
- Detailed pricing (per night, total, price breakdown)
- Precise location coordinates
- Property badges
- High-resolution image URLs
- Bed information
- Host details
- Translation status

## Use Cases 💡

- Market research and analysis
- Price monitoring and tracking
- Competition analysis
- Travel industry insights
- Real estate market research
- Tourism trend analysis
- Data aggregation for travel platforms
- Investment property research

## Input Parameters 🎯

- `searchUrls`: Array of Airbnb search result URLs to scrape
- `maxItems`: Maximum number of listings to collect (optional)
- `proxyConfiguration`: Proxy settings (optional)

### Input Example

A full explanation of an input example in JSON.

```
{   
    "searchUrls": [
        "https://www.airbnb.com/s/Paris/homes?refinement_paths%5B%5D=%2Fhomes&flexible_trip_lengths%5B%5D=one_week&monthly_start_date=2025-05-01&monthly_length=3&monthly_end_date=2025-08-01&price_filter_input_type=0&channel=EXPLORE&place_id=ChIJD7fiBh9u5kcRYJSMaMOCCwQ&date_picker_type=calendar&checkin=2025-04-10&checkout=2025-04-15&source=structured_search_input_header&search_type=AUTOSUGGEST&query=Paris&search_mode=regular_search&price_filter_num_nights=5&pagination_search=true&federated_search_session_id=d56dfcd9-b7b6-4c0c-a0c3-b18f5cab3215&cursor=eyJzZWN0aW9uX29mZnNldCI6MCwiaXRlbXNfb2Zmc2V0IjowLCJ2ZXJzaW9uIjoxfQ%3D%3D"
    ],
    "maxItems": 30
}
```

### Output sample

The results will be wrapped into a dataset which you can always find in the **Storage** tab. Here's an excerpt from the data you'd get if you apply the input parameters above:

And here is the same data but in JSON. You can choose in which format to download your data: JSON, JSONL, Excel spreadsheet, HTML table, CSV, or XML.

```
[
    {
        "searchUrl": "https://www.airbnb.com/s/Paris/homes?refinement_paths%5B%5D=%2Fhomes&flexible_trip_lengths%5B%5D=one_week&monthly_start_date=2025-05-01&monthly_length=3&monthly_end_date=2025-08-01&price_filter_input_type=0&channel=EXPLORE&place_id=ChIJD7fiBh9u5kcRYJSMaMOCCwQ&date_picker_type=calendar&checkin=2025-04-10&checkout=2025-04-15&source=structured_search_input_header&search_type=AUTOSUGGEST&query=Paris&search_mode=regular_search&price_filter_num_nights=5&pagination_search=true&federated_search_session_id=d56dfcd9-b7b6-4c0c-a0c3-b18f5cab3215&cursor=eyJzZWN0aW9uX29mZnNldCI6MCwiaXRlbXNfb2Zmc2V0IjozNiwidmVyc2lvbiI6MX0%3D",
        "listingId": "14180349",
        "listingUrl": "https://www.airbnb.com/rooms/14180349",
        "title": "Room in Villejuif",
        "titleLocale": "en",
        "name": "Big room quiet NEAR PARIS/ORLY",
        "rating": {
            "average": "4.82 (127)",
            "accessibilityLabel": "4.82 out of 5 average rating,  127 reviews"
        },
        "price": {
            "perNight": "€ 54",
            "total": "€ 267 total",
            "details": [
                {
                    "description": "€ 40 x 5 nights",
                    "price": "€ 200"
                },
                {
                    "description": "Airbnb service fee",
                    "price": "€ 34"
                },
                {
                    "description": "Taxes",
                    "price": "€ 33"
                }
            ]
        },
        "location": {
            "latitude": 48.78732,
            "longitude": 2.34885
        },
        "badges": [
            {
                "type": "GUEST_FAVORITE",
                "text": "Guest favorite"
            }
        ],
        "images": [
            "https://a0.muscache.com/im/pictures/af020447-6d9d-4ad8-b245-d601e8a964b3.jpg",
            "https://a0.muscache.com/im/pictures/d0cce578-2210-45cb-a39f-b2cbc4ba1b08.jpg",
            "https://a0.muscache.com/im/pictures/dfa09265-07c1-460f-bbce-c82ba3d4bb61.jpg",
            "https://a0.muscache.com/im/pictures/423b0584-41c4-4845-bcc3-d74090a1d9e5.jpg",
            "https://a0.muscache.com/im/pictures/6f25e4f2-310d-42b4-9029-f26e732f40bc.jpg",
            "https://a0.muscache.com/im/pictures/05a51498-3230-4bb7-b943-1fc963a756d5.jpg"
        ],
        "isAutoTranslated": false
    },
    ...
]
```

## Related Actors 🤝

- 🏨 [Hotels.com Scraper](https://apify.com/easyapi/hotels-com-scraper) - Extract detailed hotel listings including prices, ratings and amenities
- 🏠 [Realtor.com Scraper](https://apify.com/easyapi/realtor-com-scraper) - Scrape real estate listings with comprehensive property data
- 🏨 [Booking Search Scraper](https://apify.com/easyapi/booking-search-scraper) - Extract hotel information from Booking.com search results
- 🏨 [Booking Reviews Scraper](https://apify.com/easyapi/booking-reviews-scraper) - Get detailed guest reviews and ratings from Booking.com
- 🏠 [VRBO Property Listing Scraper](https://apify.com/easyapi/vrbo-property-listing-scraper) - Scrape vacation rental listings with detailed information
- 🏠 [99acres.com Scraper](https://apify.com/easyapi/99acres-com-scraper) - Extract property listings from India's leading real estate portal
- 🏠 [Housing.com Scraper](https://apify.com/easyapi/housing-com-scraper) - Scrape real estate listings with comprehensive property data
- 🏠 [Land.com Listing Scraper](https://apify.com/easyapi/land-com-listing-scraper) - Extract land and property listings with detailed information
- 🏨 [Hostelworld Scraper](https://apify.com/easyapi/hostelworld-scraper) - Get detailed hostel information and pricing data
- 🏨 [Hostelworld Reviews Scraper](https://apify.com/easyapi/hostelworld-reviews-scraper) - Extract hostel reviews and ratings
- 🏠 [Rightmove Property Search Scraper](https://apify.com/easyapi/rightmove-property-search-scraper) - Scrape UK property listings
- 🏠 [Funda.nl Scraper](https://apify.com/easyapi/funda-nl-scraper) - Extract property listings from Netherlands' leading real estate site
- 🏠 [Trulia Property Scraper](https://apify.com/easyapi/trulia-property-scraper) - Get comprehensive real estate listing data
- 🏨 [TripAdvisor Hotels Scraper](https://apify.com/easyapi/tripadvisor-hotels-scraper) - Extract detailed hotel information and ratings
- 🏨 [TripAdvisor Reviews Scraper](https://apify.com/easyapi/tripadvisor-reviews-scraper) - Get hotel reviews and guest feedback