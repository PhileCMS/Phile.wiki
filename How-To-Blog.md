*Disclaimer*

The following instructions are assuming you are using the default Phile installation (Twig Templates and the Markdown parser).

### Setup

For this page I will use the following Markdown content for all the examples:

```markdown
/*
Title: Fake Blog Post
Description: This post is not real
Date: 2013/11/08
Category: PHP
Keywords: PHP, CMS, Phile, Markdown, Twig
Template: post
*/

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

### Navigation And "The Loop"

To control the pages that show in the navigation, use meta tags. The following example uses the `page.meta.date` attribute. But you can really use anything. A better choice would be checking the `page.meta.template` attribute because the actual blog view will be different than the blog roll page.

```html
{# only show the pages that have no meta date #}
<ul class="nav">
    {% for page in pages %}
        {% if page.meta.date == null %}
        <li><a href="{{ page.url }}">{{ page.title }}</a></li>
        {% endif %}
    {% endfor %}
</ul>
```

You can also use this kind of loop for a blog roll. The following code would be considered "the loop" for your blog:

```html
{# only show the pages that use a template -- only posts have a template == 'post' #}
{% for page in pages %}
{% if page.meta.template %}
<article>
	<h2><a href="{{ page.url }}">{{ page.meta.title }}</a></h2>
	<span class="post-date"><em>{{ page.meta.date|date(config.date_format) }}</em></span><br>
	<span class="post-category"><em>{{ page.meta.category }}</em></span><br>
	<span class="post-keywords"><em>{{ page.meta.keywords }}</em></span><br>
	{# remove the formatting and limit the string to 10 characters #}
	<p>{{ page.content|striptags|slice(0, 100) }}...</p>
</article>
{% endif %}
{% endfor %}
```

### Organizing Content

[COMING SOON]

### Using Images

[COMING SOON]

### Splitting Content

[COMING SOON]