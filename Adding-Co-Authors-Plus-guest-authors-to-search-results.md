Including Guest Authors in your search results is very easy with SearchPress!

First, we need to tell SearchPress to index these posts, and we need to modify the post type to be included in search results:

```php
<?php

/**
 * Change the "exclude_from_search" value on the guest-author post type.
 */
add_action( 'init', function() {
	global $wp_post_types;
	if ( ! empty( $wp_post_types['guest-author'] ) ) {
	    $wp_post_types['guest-author']->exclude_from_search = false;
	}
}, 15 );

/**
 * Include the guest-author post type to the indexed post types. You may
 * have to reindex your site if you already indexed and have existing
 * guest authors.
 *
 * Note: this will not be necessary in a future version.
 * {@see https://github.com/alleyinteractive/searchpress/issues/16}
 */
add_filter( 'searchpress_index_loop_args', function( $args ) {
	$args['post_type'][] = 'guest-author';
	return $args;
} );
```

At this point, the guest authors should show up in our search results just fine. We just need to do a little template work to link to the posts page and display the bio. Of course, this will vary based on your theme, but if you started with underscores, it might look like this:

1. Create a new `content-search-guest-author.php`:
    ```php
    <?php
    global $coauthors_plus;
    $guest_author = $coauthors_plus->guest_authors->get_guest_author_by( 'ID', get_the_ID() );
    ?>

    <article id="post-<?php the_ID(); ?>" <?php post_class(); ?>>
    	<header class="entry-header">
    		<?php the_title( sprintf( '<h1 class="entry-title"><a href="%s" rel="bookmark">', esc_url( get_author_posts_url( $guest_author->ID, $guest_author->user_nicename ) ) ), '</a></h1>' ); ?>
    	</header><!-- .entry-header -->
    
    	<div class="entry-summary">
    		<?php echo esc_html( $guest_author->description ) ?>
    	</div><!-- .entry-summary -->
    </article><!-- #post-## -->
    ```

2. Modify `search.php`:

    Replace:
    ```
    get_template_part( 'content', 'search' );
    ```

    With:
    ```
    get_template_part( 'content-search', get_post_type() );
    ```