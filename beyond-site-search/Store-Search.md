## Part 3 of 3

The last part of our store search example, continued from part 1 in [[Custom Indexing]] and part 2 in [[Custom Mapping]], will be to implement search logic.

We won't go into detail on building the frontend or implmenting the backend endpoints, since that's not in scope for this documentation. We'll assume that the search form posts a latitude and longitude to search by, which can easily be obtained from an address or zip code using the [Google Maps API](https://developers.google.com/maps/documentation/geocoding/intro#geocoding) or similar, along with a radius. We'll also assume that you have all the rest of the code written except a function or method to get the posts given the latitude, longitude, and radius.

```php
/**
 * Get store posts within `$radius` miles of the geolocation
 * `$latitude`, `$longitude`.
 *
 * @param  float $latitude  Latitude.
 * @param  float $longitude Longitude.
 * @param  int   $radius    Radius in miles.
 * @return array            \WP_Post objects.
 */
function get_posts_by_geolocation( $latitude, $longitude, $radius ) {
	$latitude = floatval( $latitude );
	$longitude = floatval( $longitude );
	$radius = absint( $radius );

	if ( ! $latitude || ! $longitude || ! $radius ) {
		return array();
	}

	$results = new \SP_Search( array(
		'query' => array(
			'bool' => array(
				'must' => array(
					'match_all' => new stdClass,
				),
				'filter' => array(
					array(
						'geo_distance' => array(
							'distance' => $radius . 'mi',
							'location' => array(
								'lat' => $latitude,
								'lon' => $longitude,
							),
						),
					),
					array(
						'terms' => array(
							'post_type.raw' => array( 'store' ),
						),
					),
					array(
						'terms' => array(
							'post_status' => array( 'publish' ),
						),
					),
				),
			),
		),
	) );
}
```
