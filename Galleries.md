To include a gallery, its contents must be defined in the frontmatter for the post:

```
gallery:
    - image_url: lex-community.jpg
      caption: Gallery example 1
    - image_url: lex-community.jpg
      caption: Gallery example 2
    - image_url: lex-community.jpg
      caption: Gallery example 3
```

Then add `{% include gallery %}` in the post content to embed the gallery at that point.

	{% include gallery %}