# Overview

Indexing data is the process of storing and making documents (content) searchable in Elasticsearch<sup>[1](#fn1)</sup>. Mapping is the process of defining how a document, and the fields it contains, are stored and indexed <sup>[2](#fn2)</sup>. One of the most crucial concepts in Elasticsearch is how it **analyzes** content on indexing and breaks that content down into searchable **tokens**.

In this section, we'll learn how all this works in SearchPress, what SearchPress does for us out-of-the-box, and how to customize SearchPress' integration to fit your needs.

<sup><a name="fn1">1</a>: [[https://www.elastic.co/guide/en/elasticsearch/guide/current/index-doc.html]]</sup><br />
<sup><a name="fn2">2</a>: [[https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html]]</sup>

## Suggested Reading

### From _Elasticsearch: The Definitive Guide_

This is severely outdated, but still covers the fundamentals better than the reference docs. Pay attention to the concepts, ignore the specific syntax.

* [Mapping & Analysis](https://www.elastic.co/guide/en/elasticsearch/guide/current/mapping-analysis.html)
* [Exact Values Versus Full Text](https://www.elastic.co/guide/en/elasticsearch/guide/current/_exact_values_versus_full_text.html)
* [Inverted Index](https://www.elastic.co/guide/en/elasticsearch/guide/current/inverted-index.html)
* [Analysis and Analyzers](https://www.elastic.co/guide/en/elasticsearch/guide/current/analysis-intro.html)
* [Mapping](https://www.elastic.co/guide/en/elasticsearch/guide/current/mapping-intro.html)

### Elasticsearch Docs

* [Mapping Docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)
* [Field Datatypes](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html)
* [PUT Mapping API](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-put-mapping.html)
* [GET Mapping API](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-get-mapping.html)
* [Anatomy of an Analyzer](https://www.elastic.co/guide/en/elasticsearch/reference/current/analyzer-anatomy.html)
* [Testing Analyzers](https://www.elastic.co/guide/en/elasticsearch/reference/current/_testing_analyzers.html)
