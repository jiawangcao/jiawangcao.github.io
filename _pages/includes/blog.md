<h1 id="blog">Blog</h1>

{% if site.posts.size > 0 %}
<ul>
  {% for post in site.posts %}
    <li><a href="{{ post.url | relative_url }}" target="_self">{{ post.title | escape }}</a></li>
  {% endfor %}
</ul>
{% else %}
<div class="blog-placeholder">First post coming soon.</div>
{% endif %}
