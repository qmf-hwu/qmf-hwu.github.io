---
layout: splash
title: "Quantum Magnetometry Facility"
photo: ""            # e.g. /assets/images/equipment/microscope.jpg
photo_alt: ""        # describe the photo for screen readers
photo_caption: ""    # e.g. The low-temperature scanning NV microscope
youtube_id: ""       # YouTube video ID
---

<div class="home-intro">
<div markdown="1">

# Quantum Magnetometry Facility

We are a research facility at Heriot-Watt University in Edinburgh. We use diamond quantum sensors to image magnetic fields at the nanoscale.

Companies and academic groups can use [our equipment]({{ '/equipment/' | relative_url }}). To apply, [request access]({{ '/request-access/' | relative_url }}).

</div>
<figure>
{% if page.photo != "" %}<img src="{{ page.photo | relative_url }}" alt="{{ page.photo_alt }}">{% if page.photo_caption != "" %}<figcaption>{{ page.photo_caption }}</figcaption>{% endif %}{% else %}<div class="home-empty">Photo of the lab or a microscope</div>{% endif %}
</figure>
</div>

<section class="home-section" markdown="1">

## The technique

The sensor is a nitrogen-vacancy (NV) centre, an atom-sized defect in diamond. Its electron spin responds to magnetic fields, and we read that response with a laser and microwaves.

Our scanning microscope moves a single NV centre across the sample at temperatures down to 1.8 K. A separate dilution refrigerator reaches 10 mK in fields up to 9 T, and we are adding widefield imaging to it.

The technique is used to image domains in magnetic films, bits on a hard disk, currents in devices and superconductors. See [applications]({{ '/applications/' | relative_url }}).

{% if page.youtube_id != "" %}{% include video id=page.youtube_id provider="youtube" title="How NV magnetometry works" %}{% else %}<div class="home-empty home-empty--video">Video: how NV magnetometry works</div>{% endif %}

</section>
