# Elasticsearch Mapping 101

## Default Mapping

When you send a document to Elasticsearch, Elasticsearch needs to know how to index the data in that document. As noted in [[Indexing 101]], a text field is treated differently from a date field, a numeric field, etc. One string field may be body copy for an article and another may be a cryptographic hash. By default, Elasticsearch will try to logically interpret any data sent to it. For instance, if it sees a new field containing numeric data, it will treat that field as a number. If it sees a date, it will set that field as a date in the given format.

Let's look at this in action. To index a document, you send it as JSON using the HTTP verb `PUT`, and you specify the index, document type, and optionally a document ID in the URL:

**Request: `PUT /futurama/character/2`**
```json
{
	"name": "Hubert J. Farnsworth",
	"title": "Professor",
	"birthday": "2841-04-09"
}
```

**Response**
```json
{
	"_index": "futurama",
	"_type": "character",
	"_id": "2",
	"_version": 1,
	"_shards": {
		"total": 2,
		"successful": 1,
		"failed": 0
	},
	"created": true
}
```

Now if we query for the mapping, we'll see what Elasticsearch did with it:

**Request: `GET /futurama/character/_mapping`**

**Response**
```json
{
	"futurama": {
		"mappings": {
			"character": {
				"properties": {
					"birthday": {
						"type": "date",
						"format": "strict_date_optional_time||epoch_millis"
					},
					"name": {
						"type": "string"
					},
					"title": {
						"type": "string"
					}
				}
			}
		}
	}
}
```

Elasticsearch correctly interpreted `birthday` as a date, and `name` and `title` as strings. While Elasticsearch does as good a job as it can at building its own mappings/schema for new document types and new fields, it's easy to run into its limitations. A field may be a date in one document and a string in another document. If Elasticsearch is expecting a date and gets something else, it will fail to index that document. Elasticsearch is forced to make a decision about data based on the first sample it sees, which isn't always representative. In addition, you may want to structure your schema in a way that Elasticsearch can't ascertain on its own. For these reasons and many others, you can customize your mapping in your Elasticsearch index.

## Custom Mapping

Here's an example request to add a custom mapping:

**Request: `PUT /futurama`
```json
"mappings": {
	"character": {
		"properties": {
			"birthday": {
				"type": "date",
				"format": "yyyy-MM-dd"
			},
			"name": {
				"type": "string"
			},
			"title": {
				"type": "string"
			},
			"species": {
				"type": "string"
			},
			"serial_number": {
				"type": "string"
				"index": "not_analyzed"
			}
		}
	}
}
```

In our custom mapping, we made the `birthday` field a bit more restricted, we added two new fields, and for one of the fields (`serial_number`), we chose not to analyze it. As discussed in [[Indexing 101]], there will be lots of times we choose not to analyze strings, and a serial number is a good example: when you search for a serial number, you will probably only ever want to search by an exact value.


## Field Types

When setting the field's `type` in the mapping, you have lots of options. See [Mapping Types](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html) in the official Elasticsearch documentation for a full reference. Here are some important things to keep in mind:

* The most important argument is `index`; think about how your data will be queried and if you'll be running aggregations against the field
* [Multi-fields](https://www.elastic.co/guide/en/elasticsearch/reference/current/multi-fields.html) add a lot of flexibility; for instance, you can have a field be both analyzed (for searching) and not analyzed (for aggregations and sorting)
* If you've enabled the `_all` field, `include_in_all` is `true` by default
* For numbers, pick the smallest type which is enough for your use-case, but be sure you have room for growth and use a `scaled_float` instead of a `float` when possible


## Further Reading

* [Mapping Docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping.html)
* [Field Datatypes](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-types.html)
* [PUT Mapping API](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-put-mapping.html)
* [Getting Started: Mapping & Analysis](https://www.elastic.co/guide/en/elasticsearch/guide/current/mapping-analysis.html), from _Elasticsearch: The Definitive Guide_
