By default, search results are ordered by relevance if there is a search term and by date if there isn't. To clarify, it's possible to have a search that isn't a _keyword search_, and for such searches, relevance is often (but not always) irrelevant.

## Sorting by URL Parameters

SearchPress supports two possible values for the URL parameter `orderby`: `relevance` and `date` (`date` uses the field `post_date`), and twp possible values for the URL parameter `order`: `asc` and `desc`. It's very easy, therefore, to add a simple toggle in your search results to switch between these:

```php
<p>Sort By:
	<a href="<?php echo esc_url( add_query_arg( array( 'orderby' => 'date', 'order' => 'desc' ) ) ) ?>">Newest</a>
	| <a href="<?php echo esc_url( add_query_arg( array( 'orderby' => 'date', 'order' => 'asc' ) ) ) ?>">Oldest</a>
	| <a href="<?php echo esc_url( add_query_arg( 'orderby', 'relevance', remove_query_arg( 'order' ) ) ) ?>">Relevance</a>
</p>
```

## Customizing Sort Order

If you need to sort by a field other than relevance and post date, or sort without using a URL parameter, it's easy to set that using the `sp_search_wp_query_args` or `sp_search_query_args`. Here is a simple exmple of changing the results order to use the post modified date instead of the publish date:

```php
add_filter( 'sp_search_wp_query_args', function( $wp_args ) {
	$wp_args['orderby'] = 'modified';
	$wp_args['order'] = 'desc';
	return $wp_args;
} );
```

Here are the possible fields you can sort by using the `sp_search_wp_query_args` filter:

* `relevance`
* `date` (`post_date.date`)
* `modified` (`post_modified.date`)
* `id` (`post_id`)
* `author` (author ID, `post_author.user_id`)
* `name` (not analyzed, `post_name.raw`)
* `title` (not analyzed, `post_title.raw` -- [use sparingly](#performance-considerations))
* `menu_order`
* `parent` (`post_parent`)

If you need to search by any other field, you must use the `sp_search_query_args` filter to modify the raw Elasticsearch DSL. Here is a simple example of doing so:

```php
add_filter( 'sp_search_query_args', function( $es_args ) {
	$es_args['sort'] = [
		[ 'post_meta.sort_date.datetime' => 'desc' ],
	];

	return $es_args;
} );
```

## Performance Considerations

When sorting in Elasticsearch, it's important to choose fields that are not analyzed and have a relatively small memory footprint. From the [Elasticsearch reference](https://www.elastic.co/guide/en/elasticsearch/reference/5.2/search-request-sort.html#_memory_considerations),

> When sorting, the relevant sorted field values are loaded into memory. This means that per shard, there should be enough memory to contain them. For string based types, the field sorted on should not be analyzed / tokenized. For numeric types, if possible, it is recommended to explicitly set the type to narrower types (like `short`, `integer` and `float`).

If you were to try to sort a large quantity of results by `post_content`, for instance, you could inadvertently crash your Elasticsearch server.
