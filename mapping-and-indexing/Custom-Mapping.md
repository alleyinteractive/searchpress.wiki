SearchPress' default mapping is a reasonable and very flexible default. You'll be surprised how much you can do with it out-of-the-box. Fortunately, if you do need to customize anything like [the analyzer](analyzers-in-searchpress), or add fields like the example below, it's a trivial task.

## Store Search (2 of 3)

Continuing our store search example from part 1 in [[Custom Indexing]], we need to update our mapping to expect our new `location` field. There are two filters you should pay attention to to accomplish this, `sp_config_mapping` and `sp_map_version`. The former allows you to alter the mapping, and the latter allows you to edit the mapping version. The plugin routinely checks the version to see if the mapping needs updating, and alerts administrators when it does.

```php
add_filter(
	'sp_config_mapping',
	function( $mapping ) {
		// Add a geo_point field to the post mapping.
		$mapping['mappings']['properties']['location'] = [
			'type' => 'geo_point',
		];

		return $mapping;
	}
);

add_filter(
	'sp_map_version',
	function( $version ) {
		// The value you add doesn't matter, but only change it when you change your
		// mapping customizations.
		return $version + 0.001;
	}
);
```
_Note: Example is for Elasticsearch 7.x_

In order for this to take effect, you'll have to update the mapping. If you have access to WP-CLI on your environment, and your content doesn't yet have geolocation data that needs to be indexed in Elasticsearch, there is a command to do just that:

```
wp searchpress put-mapping
```

If your posts have geolocation data already, you'll need to reindex your content to get that data in Elasticsearch. See [[Indexing in SearchPress]] for more information on doing that.

At this point, Elasticsearch is ready to go with our store data. The last thing we have to do is implement a search interface for it. Part 3 will cover that in [[Store Search]].
