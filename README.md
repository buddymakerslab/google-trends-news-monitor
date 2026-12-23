# Google Trends & Google News monitor

Which US search terms appeared overnight? Which articles have you already sent to your team?

**[Try the browser demo](https://buddymakerslab.github.io/google-trends-news-monitor/)** · [Open in Google Colab](https://colab.research.google.com/github/buddymakerslab/google-trends-news-monitor/blob/main/monitor.ipynb) · [Read the Python notebook](monitor.ipynb)

Start with two fictional snapshots. Each example has one repeated row and one new item. The browser demo runs locally without sign-in and lets you download the difference as CSV.

| Question | Try a demo | Collect live data |
| --- | --- | --- |
| Which terms just appeared? | [Compare searches](https://buddymakerslab.github.io/google-trends-news-monitor/#trends) | [US Trending Now](https://apify.com/buddy4u/google-trends-trending-now/examples/google-trends-us-10-trending-searches-today?utm_source=github&utm_medium=readme&utm_campaign=us_trends) |
| Which stories are new? | [Filter duplicate links](https://buddymakerslab.github.io/google-trends-news-monitor/#news) | [US Spotify news](https://apify.com/buddy4u/google-news-keyword-monitor/examples/spotify-news-in-the-us-last-7-days?utm_source=github&utm_medium=readme&utm_campaign=us_news) |

## Working in Google Sheets?

[Copy the Sheets function and test it with three sample rows](https://gist.github.com/buddymakerslab/fb803ea432c408ea012380752f854f36). Compare two CSVs, ignore repeated stories and keep only new US results. No Python required.

## Compare two real exports

1. Choose a live example above. Keep the US defaults or change the news keyword. Both tools are published by Buddy Makers Lab on Apify. Running them requires an Apify account. At the base rate of $0.50 per 1,000 results, a 10-row snapshot costs $0.005. There is no start fee.
2. Export the results as a **JSON array**. Repeat later with the same query, country and limit.
3. In the demo, select the matching tab and choose both files. Download the new rows as CSV. For offline use, save [index.html](index.html) and open it locally.

The browser reads files on your device. Colab uses a hosted runtime. Only upload data you are comfortable sharing with that environment.

## What counts as new?

- **Trends** compares country and normalized search text. A term can enter the sample simply by crossing the feed cutoff. Rank is feed order. Traffic labels are approximate.
- **News** compares exact article URLs. Separate coverage of the same event remains visible. To avoid repeats across a week, use a cumulative archive as the earlier file.

The browser accepts nonempty JSON arrays up to 5 MB per file. It previews 50 new rows and exports all changes. The notebook writes JSON so you can keep nested fields.

## Python walkthroughs

- [Compare search snapshots](https://dev.to/buddy_5d551b8034d41773210/how-to-spot-new-google-trends-searches-without-sorting-by-traffic-2n64)
- [Keep a history of article URLs in SQLite](https://dev.to/buddy_5d551b8034d41773210/how-to-deduplicate-google-news-alerts-across-overlapping-searches-1kdk)

Independent project by Buddy Makers Lab. No affiliation with Google.
