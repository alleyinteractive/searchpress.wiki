# Elasticsearch Indexing 101

Indexing content in Elasticsearch is the process of storing that content, and processing it to make it usable. Let's index a document to see how this works:

**Request: `PUT /futurama/character/1`**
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
	"_index": "futurama",
	"_type": "character",
	"_id": "1",
	"_version": 1,
	"_shards": {
		"total": 2,
		"successful": 1,
		"failed": 0
	},
	"created": true
}
```

Now that the document is indexed, we can search for it:

**Request: `GET /futurama/character/_search?q=bender`**

**Response**
```json
{
	"took": 6,
	"timed_out": false,
	"_shards": {
		"total": 5,
		"successful": 5,
		"failed": 0
	},
	"hits": {
		"total": 1,
		"max_score": 0.10848885,
		"hits": [
			{
				"_index": "futurama",
				"_type": "character",
				"_id": "1",
				"_score": 0.10848885,
				"_source": {
					"name": "Bender Bending Rodríguez",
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

This is a trivial example, but it illustrates some interesting things. For starters, the exact string "bender" doesn't appear anywhere in the content -- in the two fields it appears, the word is capitalized.

## Analyzed vs. Not Analyzed

The most important characteristic of a field when it is indexed is whether or not it is analyzed. A field which is not analyzed stores the exact value, be it an exact string of text, a number, a date, etc. An anaylyzed string on the other hand is manipulated and broken down into tokens, and when we search against that field, we're really searching against the individual tokens. For instance, the name "Bender" might be lowercased, so a search for "bender" would match (similarly, the search keyword needs to be lowercased, which we'll cover in [[Analyzers]]). If you store "Bender" without analyzing it, a search for "bender" or "BENDER" would not find that document. Analyzers can perform a variety of actions against content, like ascii-folding (converting UTF characters like é and ü into their ASCII-equivalents like e and u), stemming (converting words like "bender", "bends", and "bending" all into "bend"), and more. See [[Analyzers]] for more information.

## Inverted index

Content is stored in an inverted index in Elasticsearch. Instead of having a list of documents pointing toward their indexed tokens, Elasticsearch uses a list of tokens pointing toward their documents. This is what makes Lucene so darn fast at searching.

## Further Reading
