Phile doesn't provide a good general solution for previous/next pagination (yet). This wiki shows you several workarounds to provide a previous/next pagination on your Phile site. Feel free to add another solution if you have implemented one.

## Twig's `loop.index`
```html
<ul class="pager">
  {% for page in pages if current_page == page %}
    {% if pages[loop.index0 - 1] is defined and pages[loop.index0 - 1].meta.date %}
    <li><a href="{{ pages[loop.index0 - 1].url }}">&laquo;</a></li>
    {% endif %}
    {% if pages[loop.index0 + 1] is defined and pages[loop.index0 + 1].meta.date %}
    <li><a href="{{ pages[loop.index0 + 1].url }}">&raquo;</a></li>
    {% endif %}
  {% endfor %}
</ul>
```

**Pro**
- Button is disabled when there's no previous or next page (allows you to put the button in a 'disabled' state)

**Con**
- If you have posts in different directories and want to keep them separate (e.g. project posts vs blog posts), this paginator doesn't take that into account; you'll get the previous/next page, whatever directory the page was put into.

**Credits:** [Schlaefer](https://github.com/Schlaefer)


## Directory hierarchy
This paginator relies on the directory hierarchy. For example, if your Phile site has the following hierarchy:

```
content/
|-- 404.md
|-- blog
|   |-- 1.md
|   |-- 2.md
|   |-- 3.md
|   |-- 4.md
|   `-- 5.md
|-- index.md
|-- projects
    |-- 1.md
    `-- 2.md
```

Then you can just take a look at the url of the current page and replace the number (the ID) by its predecessor/successor:

```html
<ul class="pager">
  <li><a href="{{ base_url }}/blog/{{ current_page.url | split('/') | last - 1}}">&laquo;</a></li>
  <li><a href="{{ base_url }}/blog/">More posts</a></li>
  <li><a href="{{ base_url }}/blog/{{ current_page.url | split('/') | last + 1}}">&raquo;</a></li>
</ul>
```

**Pro**
- Takes into account in which directory the posts are stored (e.g. project posts vs. blog posts).

**Cons**
- Directory hierarchy assumes the post with the highest ID is the latest post (they *are* most of the cases)
- There's no possibility to check whether the URL is valid, so the `next` button of the latest post will redirect you to the 404 page, likewise for the `previous` button for the first post.

**Credits:** [Stijn-Flipper](https://github.com/Stijn-Flipper/)