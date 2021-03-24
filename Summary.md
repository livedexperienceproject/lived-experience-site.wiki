Summaries are automatically generated for pages with 3 or more headlines in the article context[^summary-headlines]. Summary text is pulled from the paragraphs immediately following each headline.

To manually define summary text, add a `data-summary` to the headline using Kramdown syntax:

    ### This is the headline
    {:data-summary="And this is a summary of the section."}



[^summary-headlines]: This can be adjusted in `assets/js/main.js` in the `tldr` call, 'minimumHeadlines' property.