A sidebar can be enabled with `sidebar: right` or `sidebar: left`

If using a sidebar, the layout needs to be "page", as "page-fullwidth" will override the sidebar layout.

    ---
    layout: page
    sidebar: left
    ---

Content of the sidebar is edited in `_includes/sidebar.html`. It's static using HTML (not Markdown). I don't know how useful this will be.