**_Note: This document is written for Elasticsearch 7.x and might not be compatible with earlier versions._**

Indexing content in Elasticsearch is the process of storing that content, and processing it to make it usable. Let's index a document to see how this works:

**Request: `PUT /futurama-characters/_doc/1`**
```json
{
  "name": "Bender Bending Rodríguez",
  "nickname": "Bender",
  "title": "Bending Unit 22",
  "birthday": "2841-04-09",
  "species": "robot"
}
```

**Response**
```json
{
  "_index": "futurama-characters",
  "_type": "_doc",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 2,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

Now that the document is indexed, we can search for it:

**Request: `GET /futurama-characters/_search?q=bender`**

**Response**
```json
{
  "took": 60,
  "timed_out": false,
  "_shards": {
    "total": 1,
    "successful": 1,
    "skipped": 0,
    "failed": 0
  },
  "hits": {
    "total": {
      "value": 1,
      "relation": "eq"
    },
    "max_score": 0.2876821,
    "hits": [
      {
        "_index": "futurama-characters",
        "_type": "_doc",
        "_id": "1",
        "_score": 0.2876821,
        "_source": {
          "name": "Bender Bending Rodr\u00edguez",
          "nickname": "Bender",
          "title": "Bending Unit 22",
          "birthday": "2841-04-09",
          "species": "robot"
        }
      }
    ]
  }
}
```

This is a trivial example, but it illustrates some interesting things. For starters, the precise string "bender" doesn't appear anywhere in the content -- in the two fields it appears, the word is capitalized.

## Analyzed vs. Not Analyzed

The most important characteristic of a field when it is indexed is whether or not it is analyzed. A field which is not analyzed stores the exact value, be it an exact string of text, a number, a date, etc. An analyzed string on the other hand is manipulated and broken down into tokens, and when we search against that field, we're really searching against the individual tokens. For instance, the name "Bender" might be lowercased, so a search for "bender" would match (similarly, the search keyword needs to be lowercased. If you store "Bender" without analyzing it, a search for "bender" or "BENDER" would not find that document. Analyzers can perform a variety of actions against content, like ascii-folding (converting UTF characters like é and ü into their ASCII-equivalents like e and u), stemming (converting words like "bender", "bends", and "bending" all into "bend"), and more. See [the Elasticsearch docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html) for more information.

## Inverted index

Content is stored in an inverted index in Elasticsearch. Instead of having a list of documents pointing toward their indexed tokens, Elasticsearch uses a list of tokens pointing toward their documents. This is what makes Lucene so darn fast at searching.

## Further Reading

* [Data in: documents and indices](https://www.elastic.co/guide/en/elasticsearch/reference/current/documents-indices.html)
* [Information out: search and analyze](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-analyze.html)
* [Index Some Documents](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-index.html)
* [Start Searching](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-search.html)
* [Text Analysis](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis.html)
