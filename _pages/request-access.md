---
layout: splash
title: "Request access"
permalink: /request-access/
classes: banded
form_url: "https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=8l9CbGVo30Kk245q9jSBPTrksV-_tiNLglHt9n-kMFlUQVhVOTYwU1JHMlNLSklGWEdJQ0dOUUo2NC4u"   # Microsoft Forms link
---

# Request access

<section class="home-section" markdown="1">

## Before you apply

Companies and academic groups can apply. You don't need to know the technique: if you are unsure about a question, choose or write "I don't know".

Sample size and surface roughness matter most to us, so please have both to hand if you can. The temperatures and fields we offer are on the [equipment]({{ '/equipment/' | relative_url }}) page.

We cannot accept loose powders, toxic samples or air-sensitive samples.

</section>

<section class="home-section" markdown="1">

## Your request

Please don't include confidential details. If you need a non-disclosure agreement first, say so in the form.

{% if page.form_url != "" %}<iframe class="request-form" src="{{ page.form_url }}{% if page.form_url contains '?' %}&amp;{% else %}?{% endif %}embed=true" title="Access request form"></iframe>

[Open the form in a new window]({{ page.form_url }}){:target="_blank" rel="noopener"}{% else %}<div class="home-empty home-empty--form">Access request form (Microsoft Forms)</div>{% endif %}

</section>

<section class="home-section" markdown="1">

## What happens next

We read every request and aim to reply within 10 working days. We may ask for more detail about your sample before we can say whether the measurement is possible.

If you have a question first, {% capture email %}{% include email-link.html text="email us" %}{% endcapture %}{{ email | strip }}.

</section>
