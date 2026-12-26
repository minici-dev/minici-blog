# minici-blog (public)

Published MiniCI blog posts (`web/blog/`) and the script that builds the paginated hub (`tools/build_blog_index.py`).

The live site at minici.dev is served from the private `minici-saas` repo, which copies `web/blog/` from here at deploy time.
Add a post as a folder under `web/blog/<slug>/index.html`, then run `python3 tools/build_blog_index.py`.
