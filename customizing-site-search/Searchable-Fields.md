# Searchable Fields

## SearchPress Defaults

By default, SearchPress searches for posts by title, excerpt, content, author name, categories, and tags. SearchPress boosts the importance of the title field and excerpt field to 3x and 2x the importance of the other fields, respectively.

Specifically, here are the fields from the [[mapping|Mapping in SearchPress]] that are searched, with the boosting shortcuts on the title and excerpt fields:

* `post_title^3`
* `post_excerpt^2`
* `post_content`
* `post_author.display_name`
* `terms.category.name`
* `terms.post_tag.name`

## Query Specifics

In the site search, SearchPress uses a `cross_fields` `multi_match` query (Read more: [1](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html), [2](https://www.elastic.co/guide/en/elasticsearch/guide/current/_cross_fields_queries.html)). This means that SearchPress is searching multiple fields, but it treats them as if they were one field when considering if a document matches or not. Even though it looks for the search term(s) in multiple fields, it still considers per-field boosting and takes each field's analyzer(s) into account. Lastly, SearchPress sets the "and" operator, which tells Elasticsearch that all words in a search query must be present in the document.

## Example Adding Fields

When SearchPress builds the site search, it filters the arguments used prior to processing them using the `sp_search_wp_query_args` filter. This is an ideal time to add or remove fields from the list to be searched. Here's an example adding the term name field from a custom taxonomy "series":

```php
add_filter( 'sp_search_wp_query_args', function( $wp_args ) {
	$wp_args['query_fields'][] = 'terms.series.name';
	return $wp_args;
} );
```

## Filters

* **`sp_search_wp_query_args`** Filter the WordPress-style arguments used to generate an Elasticsearch query.
	* _array_ `$args` Search arguments.
		* _string_ `$query` Search phrase. Default `null`.
		* _array_ `$query_fields` Which fields to search (with boosting).
		* _string|array_ `$post_type` Which post type(s) to search. Default `null`.
		* _string|array_ `$post_status` Which post status(es) to search. Default `null`.
		* _array_ `$terms` Taxonomy terms to search within. Default `array()`. The format is `array( 'taxonomy' => 'slug' )`, e.g. `array( 'post_tag' => 'wordpress' )`. The "slug" can be multiple terms, as WP would parse them if they were in a URL. That is,
			* Union (OR) `'slug-a,slug-b'`: Posts in `slug-a` OR `slug-b`.
			* Intersection (AND) `'slug-a+slug-b'`: Posts in `slug-a` AND `slug-b`.
		* _int|array_ `$author` Search by author ID(s). Default `null`.
		* _int|array_ `$author_name` Search by author login(s). Default `array()`.
		* _array_ `$date_range` Default `null`. Date formats: `YYYY-MM-dd` or `YYYY-MM-dd HH:MM:SS`. Date fields: `post_date`, `post_date_gmt`, `post_modified`, `post_modified_gmt`, a meta field, or a custom property.
			Example:

			```php
			array(
				'field' => 'post_date',
				'gt' => date( 'Y-m-d', strtotime( '-2 months' ) ),
				'lte' => date( 'Y-m-d', strtotime( '-1 month' ) ),
			);
			```

		* _string|array_ `$orderby` Set the order of the results. You can pass an array of multiple orders, e.g. `array( 'field1' => 'asc', 'field2' => 'desc' )`. If you pass an array, `$order` is ignored. Default is `'relevance'` if `$query` is set, and `'date'` otherwise.
		* _string_ `$order` Order for singular orderby clauses. Default `'desc'`. Accepts `'asc'` or `'desc'`.
		* _int_ `$posts_per_page` Number of results. Default `10`.
		* _int_ `$offset` Offset of results. Default `null`.
		* _int_ `$paged` Page of results. Default `1`.
		* _array_ `$facets` Which facets, if any, we want with the results. The format is `"label" => array( "type" => `$type`, "count" => ## )`. The type can be taxonomy, post_type, or date_histogram. If taxonomy, you must also pass `"taxonomy" => $taxonomy`. If date_histogram, you must also pass `"interval" => $interval`, where `$interval` is either "year", "month", or "day". You can also pass "field" to date_histograms, specifying any date field (e.g. `post_modified`). Default is `post_date`.
			Examples:

			```php
			array(
			    'Tags'       => array( 'type' => 'taxonomy', 'taxonomy' => 'post_tag', 'count' => 10 ),
			    'Post Types' => array( 'type' => 'post_type', 'count' => 10 ),
			    'Years'      => array( 'type' => 'date_histogram', 'interval' => 'year', 'field' => 'post_modified', 'count' => 10 )
			)
			```

		* _string|array_ `$fields` Which field(s) should be returned. Default `array( 'post_id' )`.
* **`sp_search_query_args`** Filter the Elasticsearch [Query DSL](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl.html) when searching.
	* _array_ `$args` Elasticsearch Query DSL, as a PHP array. This will immediately be JSON encoded and posted to the search endpoint in Elasticsearch.
