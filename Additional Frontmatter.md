- `breadcrumb: true` adds a navigation breadcrumb based on categories
- `permalink: /path/to/page` to a post or page frontmatter defines its URL. Optional.
- `author` should be set to the key name for an author listed in `_data/authors.yml`

        author: author-name
- `header` can be `no` or have an array of settings. Most common:
    
        header:
            image_fullwidth: lex-shadows.jpg
            caption: Artwork by TK
            caption_url: https://www.odera.net/
- `image:` can define an article image that appears before the headline. Must exist in `/images/`

        image:
            title: image_name.jpg