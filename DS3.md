# Overview

DS3 has tweets about alcohol consumption classified by Amazon Mechanical Turk (AMT). Below, we describe the procedures to build this dataset.

### Tweet Collection
We have collected tweets that contain terms representative of alcohol-related events (Saint Patrick's Day, Mardi Gras, Oktoberfest), tweets containing alcohol-bound hashtags (#drunk, #imdrunk, #drank), and tweets posted around New Year's Eve (31/12 to 01/01) between 2017 and 2018. [Download](https://gist.github.com/MarcosGrzeca/e69cc31539114600b73eb8e12ec791c0) the list of hashtags, terms, and filters used.

### Keywords filters
We filtered out tweets containing mentions to alcohol use, based on some [keywords filters](https://gist.github.com/MarcosGrzeca/08d92ab02986d22a96721a1b77ae5739).

### Label

We manually annotated these tweets using AMT, using the same question used to label \textit{DS1-Q2} \citep{hossain2016precise}, i.e., `Tweet is about the tweeter drinking alcohol?'. The possible answers were `Yes', `No', and `Not sure'. We target this task to three master annotators. According to Amazon, master annotators usually have a 90\% or more accuracy rate. Finally, we classified the tweets according to the majority of answers, i.e. if at least two annotators answered `yes', the tweet was classified as drunk texting. To measure the agreement between annotators, we used the Fleiss' Kappa algorithm. The Fleiss' Kappa rate was 0.292, indicating fair agreement.


### Final dataset

[Download] the final annotated dataset (https://gist.githubusercontent.com/MarcosGrzeca/40bb6b38dc88b6ad76ad01e29af79b38/raw/6851e7de981120a6b74104daa20092340f668711/ds3-tweets-labeled)
