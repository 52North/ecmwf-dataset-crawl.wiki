The goal of this module is twofold:

1. Page Ranking:       identify pages containing or linking to environmental datasets
2. Content Extraction: find metadata about the datasets such as contact information

To reach these goals, different approaches with differing complexity come to mind.
A subset of them can be implemented according to time constraints, and most of them
could be combined for enhanced results.
As our experience in this whole field is rather low, we would first evaluate these approaches
further before deciding on the solution.

## Approaches for Page Ranking (sorted by complexity)
We can identify different types of pages of interest provided by different data providers:

- Dedicated Dataportal
- Agency Homepage with data link (linking to datasets, PDF reports)
- Agency Homepage with data mention (only contact information provided)
- Agency Homepage with inline data (html tables, maps, diagrams)
- Dataset (API, raw data, ...)
- ...

A page rank should consider these different page types, by providing separate scores for each type as well as a weighted total score.

1. Find metadata in the HTML that identifies known and widely used data sources.
    - eg. CKAN: `<meta name="generator" content="ckan 2.0.1" />`, `TODO: more sources!`
    - identify dataset urls (WFS getCapabilities, geojson, ...)
    - detect pdf reports, html data tables?

2. Simple keyword search in the Text (or HTML) that suggest presence of a dataset
    - RegEx search of manually curated list of (translated) keywords
    - fuzzy string search (broader matches for keywords)

3. Topic Modeling of a known corpus using NLP approaches such as [Latent Dirichlet allocation][LDA]
    - Compare the extracted list of topics/keywords just like approach 2. for classification
    - Topic Model generated on a training corpus of known dataset-containing pages using [LDA][LDA].
        - Requires one Model for each Language
    - The NLP domain is unknown to us, here be dragons.

4. Classify Text with one or more tags ("probability of a dataset/link to dataset/data portal in this page”)
    - Just today a deep learning approach has been published ([1][fastai-classification], [2][fastai-code]) which could make this task practical (high accuracy with a small training dataset)
        - As this approach uses transfer learning, only a small dataset (100 - 500 documents) has to be manually classified for training!
        - This requires a model for each language, for now only feasible for english text.
    - This involves the application of (deep) machine learning, which is mostly unknown to us.
    
With these methods multiple scores can be calculated for each website. These can be used for sorting and filtering during result exploration.
Which of these methods is feasible for this project is TBD (see also this [flowchart on NLP feasibility][NLP-feasibility]).

[fastai-classification]: lnlp.fast.ai/classification/2018/05/15/introducting-ulmfit.htmllnlp.fast.ai/classification/2018/05/15/introducting-ulmfit.htmt.ai/classification/2018/05/15/introducting-ulmfit.html
[fastai-code]: https://github.com/fastai/fastai
[LDA]: https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation
[NLP-feasibility]: https://www.searchtechnologies.com/nlp-project-feasibility-flowchart

## Approaches for Content Extraction
"Extractability" of metadata depends on the way it is encoded in an HTML document:

1. encoded with semantic structure such as [Microdata][microdata] or `<meta>` tags
    - rather well extractable, as structure is known. tooling is available as well ([1][microdata-parser], XPath)
2. as plain text (likely the common case, eg. even in CKAN)
    - keyword/regex based extraction. content will be free form text, possibly containing irrelevant sections

A keyword / regex based approach will quickly hit its limits, as no detailed content extraction is possible, and it is highly language dependant.
Alternatively, content extraction using a machine learning approach such as [Conditional Random Fields][CRF] could be explored, though the usual
caveat of "here be dragons" applies.

[microdata]: https://en.wikipedia.org/wiki/Microdata_(HTML)
[microdata-parser]: https://github.com/ShopStyle/storm-crawler-extensions/tree/master/microdata-parser
[CRF]: https://open.blogs.nytimes.com/2015/04/09/extracting-structured-data-from-recipes-using-conditional-random-fields/

The list of metadata fields to be extracted includes (@Ruth, please review/extend this!):

- Agency / Contact
- License
- Timestamp (or Realtime / Historic flag)
- Spatial Extent
