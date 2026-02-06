---
title: "My First Post"
date: 2026-02-06 09:00:00 +0700
categories: [Blog]
tags: [hello, jekyll, chirpy]
toc: true
pin: false
---

Hi! This is **my first post** on this blog.

## What this post is for

- Verify the blog renders new posts correctly
- Get comfortable with the Jekyll (Chirpy) post structure
- Keep a reusable template for future posts

## Post structure (Chirpy)

Each post is a Markdown file under `_posts/`, named like:

`YYYY-MM-DD-post-slug.md`

The top of the file is **front matter** (YAML between two `---` lines) where you set metadata such as:

- `title`: the display title
- `date`: publish time (include timezone, e.g. `+0700`)
- `categories`: one or more categories
- `tags`: tags
- `toc`: enable/disable the right-side table of contents

## A quick code snippet

```bash
bundle exec jekyll s -l
```

```ruby
puts "Hello from Ruby"
```

## Checklist for the next post

- [ ] Update `title` and `date`
- [ ] Pick appropriate `categories` / `tags`
- [ ] Write the content

---

If you can read this on your local site, everything is working.
