# Approach to Content Extraction + Analysis WIP
2-step process of finding a dataset:

1. apply multiple scores to pages:
    - Dataset:	“probability of a dataset in this page”
    - Link:		“probability of a link to a dataset in this page”
    - Portal:		“probability of a data portal in this page”
    - …
2. filter scored pages for keywords
    - on demand via index, not at crawl time
        - `REVIEW`: → No specific keywords used at crawl time? → Low latency (streaming) not required?

For now:
- a keyword / regex based approach will quickly hit its limits, no detailed content extraction possible
- a statistical natural language processing variant (possibly using ML models) requires time to explore, but will deliver much better results
    - **if using ML, a model has to be manually trained!**
        - scoring by comparison of pages with known training data score
        - extracting tags via language patterns
