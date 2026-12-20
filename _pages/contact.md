---
layout: splash
title: "Contact"
permalink: /contact/
classes: banded
---

# Contact

<section class="home-section" markdown="1">

## Get in touch

{% capture email %}{% include email-link.html text="Email us" %}{% endcapture %}{{ email | strip }} with any questions about the facility, or to check whether we can measure your sample.

If you already know what you would like to measure, you can [request access]({{ '/request-access/' | relative_url }}) directly.

</section>

<section class="home-section" markdown="1">

## People

<ul class="people">
{%- for p in site.data.people %}
<li>{% if p.photo != "" %}<img src="{{ p.photo | relative_url }}" alt="{{ p.name }}">{% endif %}<strong>{{ p.name }}</strong><br>{{ p.role }}</li>
{%- endfor %}
</ul>

</section>

<section class="home-section" markdown="1">

## Find us

[David Brewster Building](https://www.hw.ac.uk/campuses/edinburgh/maps-directions/edinburgh-campus-map/study-academic/17-david-brewster-building) (building 17 on the campus map)<br>
Heriot-Watt University<br>
Edinburgh EH14 4AS<br>
Scotland, UK

Visits are by arrangement only. Please {% capture email %}{% include email-link.html text="email us" %}{% endcapture %}{{ email | strip }} before you come.

</section>
