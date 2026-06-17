# Hashtag-Fetcher-Use-Python-to-fetch-trending-hashtags-using-social-media-APIs
The Hashtag Fetcher is a Python-based project that connects to social media APIs (like Twitter/X) to retrieve trending hashtags. It helps users analyze what topics are currently popular worldwide or in a specific region. The program displays the top trends hashtags along with tweet volumes and can export results to a CSV file for further analysis.

## Usage

Fetch recent hashtags from the Twitter API:

```bash
python "Hashtag Fetcher" --query "#" --max-results 50 --output recent_hashtags.csv
```

Extract hashtags from a local [TweetClaw](https://github.com/Xquik-dev/tweetclaw) JSON, JSONL, or CSV export:

```bash
python "Hashtag Fetcher" --input tweetclaw-export.json --output recent_hashtags.csv
```

The local export mode scans tweet text, `hashtags`, and `entities.hashtags`, then writes one `Hashtag` column with duplicate tags removed.
