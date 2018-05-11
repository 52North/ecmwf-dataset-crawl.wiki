# Translation APIs
- [EU eTranslation Service](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/Integrate+eTranslation+with+your+online+services)
  - free use for EU institutions only `TODO: exact terms?`
- [Azure Text Translator](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/translator-text-api/)
  - free up to 2mio characters, should be more than enough
- [Yandex.Translate](https://tech.yandex.com/translate/)
  - $15 per 1 mio characters
- [Google Translation](https://cloud.google.com/translate/)
  - $20 per 1 mio characters

# Search APIs
This is important to get right, as the initial search defines the result set of the crawl.
Search could become costly, expected search volume: 20 queries per crawl request and language

- [Google Custom Search](https://developers.google.com/custom-search/json-api/v1/overview)
  - 100 requests / day free, then $5 / 1000 requests
  - :+1: allows result localization, emphasis
- [Azure Bing Search](https://azure.microsoft.com/en-us/services/cognitive-services/bing-web-search-api/)
  - €2.53 / 1000 requests
  - :+1: allows result localization, emphasis
- [faroo](http://www.faroo.com/hp/api/api.html)
  - free
  - :-1: bad results?
- [chatnoir](https://chatnoir.eu)
  - free? API key on request
  - based on [CommonCrawl](https://commoncrawl.org/) data

# Crawling
- [Apache Nutch](http://nutch.apache.org/)
  - :+1: featurecomplete webcrawling **application**
  - :-1: operates in batch mode, slow
  - :-1: old, community rather inactive

- [Storm Crawler](http://storm-crawler.net/)
  - webcrawling **SDK** based on apache storm
  - :+1: stream-based, very efficient
  - :-1: not as feature complete, more work required, but probably friendlier

# Indexing
- Elasticsearch
- Solr

Both work well, more knowhow with EL

# Content Analysis
2-step process of finding a dataset:

1. score pages via method “X” for tags:
    - Dataset:	“probability of a dataset in this page”
    - Link:		“probability of a link to a dataset in this page”
    - Portal:		“probability of a data portal in this page”
    - …
2. filter scored pages for keywords
    - on demand via index, not at crawl time
        - `REVIEW`: → No specific keywords used at crawl time? → Low latency (streaming) not required?

# UI / Result Presentation
- Vue.js 2?
- Views:
  - "Launch Crawl"
  - "View Crawls (completed/in progress)"
  - "Search Results"

# Deployment
- all dockerized
- orchestration with compose for now?