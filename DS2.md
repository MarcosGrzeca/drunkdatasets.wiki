# Overview
This dataset is based on the method proposed in _“Hey everyone, I’m drunk.” An evaluation of drinking-related Twitter chatter_, written by Cavazos-Rehget et al. (2015).

### Drunk Tweets

Drunk tweets were crawled by Cavazos-Rehget et al. (2015) using specific keywords, namely  “drunk”, “\#drunk”, “alcohol”, “\#alcohol”, “beer”, “\#beer”, “liquor”, “\#liquor”, “vodka”, “\#vodka”, “hangover” or “\#hangover”. The size of the dataset is 5000 tweets.

### Sober tweets
To create a corresponding set of sober tweets (negative class), we identified the users who posted the aforementioned drunk tweets and collected tweets they posted that did not contain the drunk keywords. We restricted to 5 sober tweets for each user, resulting in 6,792 sober tweets. The complete list of sober tweets is available in [this link](https://gist.githubusercontent.com/MarcosGrzeca/40bb6b38dc88b6ad76ad01e29af79b38/raw/6851e7de981120a6b74104daa20092340f668711/ds2_sobertweets).