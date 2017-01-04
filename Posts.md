## Retrieve all posts
`WpApi::Content::Entity.get_entities('/wp-json/wp/v2/posts')`

## Paginate posts
`WpApi::Content::Entity.get_entities('/wp-json/wp/v2/posts', {query:{page:1, per_page: 10}})`

## Retrieve specific post
`WpApi::Content::Entity.get_entities('/wp-json/wp/v2/posts/<post_id>')`