## Notes

- Set a `blockContextId` property to all blocks with active display context. Use that to reference the display context.

- Store the block context in the post meta of a custom post type? Or in the post meta of the particular post (would need a custom query for fetching re-usable block display context)?

- Use the [`render_block` filter](https://github.com/WordPress/wordpress-develop/blob/114a1eeb3f96ab33b5432b3296fb2ffb3c5e1bdc/src/wp-includes/blocks.php#L194-L202) to remove the block output when disabled. Note that this filter is available only in WP core and [not in the Gutenberg plugin](https://github.com/WordPress/gutenberg/blob/283193f611eff56f0c7e0e911bf0c14cdf58d128/lib/blocks.php#L142-L164).