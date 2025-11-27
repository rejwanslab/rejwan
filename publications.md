---
layout: page
title: "Publications"
permalink: /publications/
---
## Publications

Below is a selected list of publications. Edit `_data/publications.yml` to change this list.

<ul>
{% for p in site.data.publications %}
  <li>
    <strong>{{ p.year }}</strong> — {{ p.title }} <em>{{ p.venue }}</em>
    {% if p.link %} — <a href="{{ p.link }}" target="_blank">PDF</a>{% endif %}
  </li>
{% endfor %}
</ul>

For the full list, visit my [Google Scholar]({{ site.google_scholar }}).
