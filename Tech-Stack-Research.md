# Translation APIs
- [Azure Text Translator Free Tier](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/translator-text-api/)
  - free up to 2mio characters, should be more than enough
- [EU eTranslation Service](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/Integrate+eTranslation+with+your+online+services)
  - accessible for EU administrations + CEF members only
  - mostly trained on EU-internal documents, so best suited for policy documents :(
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
- [Azure Bing Search S2 Tier](https://azure.microsoft.com/en-us/pricing/details/cognitive-services/search-api/web/)
  - €2.53 / 1000 requests
  - :+1: allows result localization, emphasis
- [faroo](http://www.faroo.com/hp/api/api.html)
  - free
  - :-1: bad results?
- [chatnoir](https://www.chatnoir.eu/doc/api/)
  - free? API key on request
  - based on [CommonCrawl](https://commoncrawl.org/) data

# Crawling
- [Apache Nutch](http://nutch.apache.org/)
  - :+1: featurecomplete webcrawling **application**
  - :-1: operates in batch mode, slow
  - :-1: old, community rather inactive

- [Storm Crawler](http://storm-crawler.net/)
  - webcrawling **SDK** based on apache storm
  - :+1: stream-based, very efficient, results available as they come in
  - :-1: not as feature complete, more work required, but probably friendlier

# Indexing
- Elasticsearch
- Solr

Both work well with both crawlers, we have more know how with Elastic.

# Content Analysis
The exact [approach](Content-Analysis) - and thus the tooling - is TBD.

- [Apache Tika](http://tika.apache.org/): content identification, extraction tool + SDK
- [MALLET](http://mallet.cs.umass.edu/): java package for statistical NLP, document classification,clustering, topic modeling, information extraction
- [Apache openNLP](https://opennlp.apache.org/): NLP toolkit

# UI / Result Presentation
- Vue.js 2?
- Views:
  - "Launch Crawl"
  - "View Crawls (completed/in progress)"
  - "Search Results"

# Deployment
- all dockerized
- orchestration with compose for now?