---
title: "Hello, world"
---

This is an example post so you can see how the blog looks. Edit it or delete it.

<!--more-->

## Writing a post

Create a file in `_posts/` named `YYYY-MM-DD-some-title.md`, with a title at the top:

```markdown
---
title: "My post title"
---

Your text here.
```

It appears on the homepage and on [/blog/](/blog/) automatically, newest first.

## What you can use

Normal Markdown works: **bold**, *italic*, [links](https://example.com), lists, tables, images and quotes.

> Images go in `images/` and are added with `![description](/images/file.png)`.

Code blocks are highlighted:

```python
def greet(name):
    return f"Hello, {name}!"
```

For math, add `math: true` under the title and write `$E = mc^2$` inline or `$$ ... $$` on its own line.
