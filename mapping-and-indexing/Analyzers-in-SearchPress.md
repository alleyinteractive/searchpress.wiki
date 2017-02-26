## Analyzers in SearchPress

The default analyzer in SearchPress uses the standard tokenizer, set to English, with the following token filters (in order):

* `standard`
	- This no longer has an effect and will be removed in a future release.
* `sp_word_delimiter`, an instance of `word_delimeter` which preserves the original.
	- This will split words into subwords at logical breaks, like hyphes, case changes, etc. This will split a word like "WordPress" into "Word Press" (as well as preserve the original). Without this, an article about WordPress wouldn't return in a search for "word press".
* `lowercase`
	- Very simply, this downcases all characters.
* `stop`
	- This removes all English stopwords (a, an, and, are, as, at, be, but, by, for, if, in, into, is, it, no, not, of, on, or, such, that, the, their, then, there, these, they, this, to, was, will, with). [Read more about stopwords](https://www.elastic.co/guide/en/elasticsearch/guide/current/stopwords.html).
* `sp_snowball`, an English instance of `snowball`.
	- Stems English words.

## Customizing the Analyzer

One of the more common things you might want to customize is the analyzer that SearchPress uses. There are a plethora of options in Elasticsearch, and while SearchPress' default is pretty sane, it's simply not possible to put something together that will work well for every site. For starters, it defaults to English, and it won't work well if your content isn't in English. As mentioned in [[Custom Mapping]], customizing this is fortunately a trivial task.

Let's say you want to add synonyms for commonly misspelled words or words with alternate spellings, like "barbecue". It can also be spelled "barbeque" and is commonly abbreviated "bbq". Here's how we would map those all to the same word:

```php
add_filter( 'sp_config_mapping', function( $mapping ) {
	// Define a new filter named 'my_synonyms'.
	$mapping['settings']['analysis']['filter']['my_synonyms'] = array(
		'type' => 'synonym',
		'synonyms' => array(
			// index barbeque and bbq as "barbecue".
			'barbeque,bbq => barbecue',
		),
	);

	// Add the custom filter to the analyzer's filters array.
	$mapping['settings']['analysis']['analyzer']['default']['filter'][] = 'my_synonyms';

	return $mapping;
} );

add_filter( 'sp_map_version', function( $version ) {
	// The value you add doesn't matter, but only change it when you change your
	// mapping customizations.
	return $version + 0.0001;
} );
```

### Importance of Filter Order

If we test our new synonym filter by adding a new post containing the string "BBQ" and then search for "barbecue", we'll find that it didn't actually work as advertised! We can use the Analyze API to debug why that is. If we test all three words, they should all come out as the same token.

**Request: `POST /sample-domain.com/_analyze`**
```json
{
    "field": "post.post_content",
    "text": "barbecue barbeque BBQ"
}
```

**Response**
```json
{
   "tokens": [
      {
         "token": "barbecu",
         "start_offset": 0,
         "end_offset": 8,
         "type": "<ALPHANUM>",
         "position": 0
      },
      {
         "token": "barbequ",
         "start_offset": 9,
         "end_offset": 17,
         "type": "<ALPHANUM>",
         "position": 1
      },
      {
         "token": "barbecue",
         "start_offset": 18,
         "end_offset": 21,
         "type": "SYNONYM",
         "position": 2
      }
   ]
}
```

What the heck?! When we analyze our three words, they don't look anything like what we'd expect. "barbecue" became "barbecu", "barbeque" became "barbequ", and "BBQ" became "barbecue". Why did that happen?

When we added the filter, we appended it to the end of the filter list. Filters are run sequentially, which means that this filter runs after all the others -- most importantly, the Snowball filter. The Snowball filter, it turns out, stems the word "barbecue" to "barbecu", so by the time we tell Elasticsearch that "barbeque" and "bbq" are the same as "barbecue", Elasticsearch has already transformed the word "barbecue" into "barbecu". Not only that, but it transformed "barbeque" into "barbequ", so that doesn't even match the synonym we gave it.

There are two possible solutions here, you can update your synonym list to contain the tokenized words "barbequ" and "barbecu", or you can reorder the filters. We suggest the latter approach, so let's update the code to do that:

```php
add_filter( 'sp_config_mapping', function( $mapping ) {
	// Define a new filter named 'my_synonyms'.
	$mapping['settings']['analysis']['filter']['my_synonyms'] = array(
		'type' => 'synonym',
		'synonyms' => array(
			'barbeque,bbq => barbecue',
		),
	);

	// Keep the code clean by creating a reference variable to the array key.
	$filter =& $mapping['settings']['analysis']['analyzer']['default']['filter'];

	// Instead of adding the filter at a static index, we'll add it immediately
	// before the Snowball filter. This way, if a filter gets added or removed,
	// our filter will still be in the right position.
	$snowball_pos = array_search( 'sp_snowball', $filter );
	if ( $snowball_pos ) {
		// Insert immediately before the Snowball filter.
		array_splice( $filter, array_search( 'sp_snowball', $filter ), 0, array( 'my_synonyms' ) );
	} else {
		// If we didn't find the Snowball filter, simply append the filter.
		$filter[] = 'my_synonyms';
	}

	return $mapping;
} );
```

When we test this again using the Analyze API, we'll see we get back what we expect:

```json
{
   "tokens": [
      {
         "token": "barbecu",
         "start_offset": 0,
         "end_offset": 8,
         "type": "<ALPHANUM>",
         "position": 0
      },
      {
         "token": "barbecu",
         "start_offset": 9,
         "end_offset": 17,
         "type": "SYNONYM",
         "position": 1
      },
      {
         "token": "barbecu",
         "start_offset": 18,
         "end_offset": 21,
         "type": "SYNONYM",
         "position": 2
      }
   ]
}
```

See [the Elasticsearch docs](https://www.elastic.co/guide/en/elasticsearch/reference/current/analysis-synonym-tokenfilter.html) for more on synonyms. If you're going to add a lot of them, you should consider storing them in a separate file as described in the docs.
