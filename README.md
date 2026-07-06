[Apple App Store Scraper](https://apify.com/jdtpnjtp/apple-app-store-scraper?fpr=data)

Extract valuable customer insights from the Apple App Store. Get reviews, ratings, and app metadata for any iOS app in 50+ countries. Perfect for market research, competitor analysis, and sentiment tracking.

## Why Use This Scraper?

- **Unlimited Reviews** - No 500-review cap. Get thousands of reviews per app
- **50+ Countries** - Access localized reviews from US, UK, Germany, Japan, and more
- **Developer Responses Included** - See how companies respond to feedback
- **Fresh Data** - Filter by time period (last 24h, 7 days, 30 days, etc.)
- **Two Modes** - Scrape specific apps OR discover new apps by keywords
- **Pay Only For Results** - No subscription, pay per review scraped

---

## Pricing

| What You Get | Cost per 1,000 |
| --- | --- |
| Reviews | $0.65 |
| App Metadata | $3.00 |
| Search Results | $1.25 |

**Example:** Scraping 5,000 reviews + app info = ~$3.25 + $0.003 = **$3.25**

---

## Quick Start Examples

Copy-paste these configurations to get started immediately:

### Example 1: Analyze Competitor App Reviews

Get the latest 1,000 reviews from a competitor's app:

```
{
    "mode": "lookup",
    "appUrls": ["https://apps.apple.com/app/id389801252"],
    "country": "us",
    "includeReviews": true,
    "maxReviews": 1000,
    "timePeriod": "30d",
    "includeAppInfo": true
}
```

### Example 2: Monitor Your App Across Multiple Markets

Track reviews for your app in key markets:

```
{
    "mode": "lookup",
    "appUrls": ["YOUR_APP_ID"],
    "country": "all",
    "includeReviews": true,
    "maxReviews": 500,
    "timePeriod": "7d",
    "includeAppInfo": true
}
```

### Example 3: Research a Market Niche

Find top apps in a category and analyze their reviews:

```
{
    "mode": "search",
    "searchKeywords": ["fitness tracker", "workout app"],
    "country": "us",
    "maxSearchResults": 20,
    "includeReviews": true,
    "maxReviews": 100,
    "includeAppInfo": true
}
```

### Example 4: Quick Sentiment Check (Budget-Friendly)

Get recent reviews without app metadata:

```
{
    "mode": "lookup",
    "appUrls": ["389801252"],
    "country": "us",
    "includeReviews": true,
    "maxReviews": 200,
    "timePeriod": "7d",
    "includeAppInfo": false
}
```

---

## Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | string | `lookup` | `lookup` = scrape specific apps, `search` = find apps by keywords |
| `appUrls` | array | - | App Store URLs or app IDs (e.g., `389801252`) |
| `searchKeywords` | array | - | Keywords to search for apps (search mode only) |
| `country` | string | `us` | Country code (`us`, `gb`, `de`, `jp`, etc.) or `all` for 40 major markets |
| `includeReviews` | boolean | `true` | Scrape user reviews |
| `maxReviews` | number | `1000` | Maximum reviews per app (0 = unlimited) |
| `timePeriod` | string | `all` | Filter: `all`, `1d`, `7d`, `30d`, `90d`, `180d`, `365d` |
| `includeAppInfo` | boolean | `true` | Include app metadata (name, rating, description, etc.) |
| `maxSearchResults` | number | `50` | Max apps to return from search (1-200) |

### Supported Countries

US, UK, Canada, Australia, Germany, France, Japan, South Korea, China, Brazil, Mexico, Spain, Italy, Netherlands, India, Singapore, and 35+ more.

Use `"country": "all"` to automatically scrape from 40 major markets.

---

## Output Data

Each result contains:

### App Information

```
{
    "trackId": 389801252,
    "trackName": "Instagram",
    "artistName": "Instagram, Inc.",
    "averageUserRating": 4.65,
    "userRatingCount": 25000000,
    "price": 0,
    "formattedPrice": "Free",
    "version": "318.0",
    "primaryGenreName": "Photo & Video",
    "description": "...",
    "releaseNotes": "Bug fixes...",
    "screenshotUrls": ["..."],
    "artworkUrl512": "..."
}
```

### Reviews

```
{
    "id": "12345678",
    "userName": "HappyUser",
    "rating": 5,
    "title": "Love this app!",
    "text": "Best photo sharing app...",
    "date": "2024-12-14T10:00:00Z",
    "version": "318.0",
    "developerResponse": {
        "body": "Thank you for your feedback!",
        "modified": "2024-12-15T08:00:00Z"
    }
}
```

### Export Formats

Download your data as:

- **JSON** - For developers and data pipelines
- **CSV** - For Excel and Google Sheets
- **Excel** - Ready to analyze

---

## Popular Use Cases

### For Product Managers

- Track feature requests and bug reports
- Monitor user satisfaction over time
- Compare your app ratings vs competitors

### For Marketing Teams

- Analyze sentiment trends
- Find testimonials and success stories
- Identify pain points for messaging

### For Researchers

- Gather data for market analysis
- Study app category trends
- Academic research on mobile apps

### For Developers

- Monitor app health after releases
- Identify critical bugs from user reports
- Track the impact of updates

---

## Tips for Best Results

1. **Start small** - Test with 100-200 reviews first to verify output format
2. **Use time filters** - `30d` or `7d` for recent feedback, `all` for historical data
3. **Disable app info** if you only need reviews - saves ~$3 per 1,000 apps
4. **Use `all` country** sparingly - it multiplies requests by 40

---

## Support

Questions or issues? Contact us:

**Email:** [jdtpnjtp@gmail.com](mailto:jdtpnjtp@gmail.com)

We typically respond within 24 hours.

---

## Changelog

**v1.0** - Initial release

- Lookup and Search modes
- 50+ country support
- Time period filtering
- Developer response extraction