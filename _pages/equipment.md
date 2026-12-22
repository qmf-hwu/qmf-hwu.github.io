---
layout: splash
title: "Equipment"
permalink: /equipment/
classes: banded
# Example maps for the scanning NV microscope. The section appears once one is added.
# - image: /assets/images/equipment/example-1.jpg
#   caption: "Sample, temperature"
examples: []
---

# Equipment

<section class="home-section" markdown="1">

## Scanning NV microscope

An attoNVM from attocube and QZabre. A single nitrogen-vacancy (NV) centre in a diamond tip maps the magnetic field of a sample at the nanoscale, together with its topography. Full specifications and a white paper are on the [attoNVM page](https://www.qzabre.com/attonvm).

<div class="home-empty eq-photo">Photo: scanning NV microscope</div>

### Measurements

| Static fields: domains, stray fields, current flow | cw-ODMR, iso-B, quench |
| Fields at a set frequency | Rabi, Ramsey, spin echo, CPMG, XY4, XY8 |

{% if page.examples.size > 0 %}
### Examples

<div class="eq-examples">
{%- for e in page.examples %}
<figure><img src="{{ e.image | relative_url }}" alt="{{ e.caption }}"><figcaption>{{ e.caption }}</figcaption></figure>
{%- endfor %}
</div>
{% endif %}

### How it works

<div class="eq-how" markdown="1">
<div class="home-empty">Diagram</div>
<div markdown="1">

A green laser makes the NV centre glow red and sets its spin. Microwaves are swept in frequency, and at the spin's resonance the glow dims. A magnetic field shifts the resonance by 28 GHz per tesla, so the field is measured directly, without calibration.

The tip is held a few tens of nanometres above the sample by an atomic force microscope, and the sample is scanned beneath it.

</div>
</div>

### Specifications

| Temperature | 1.8 to 300 K |
| Magnetic field | To confirm |
| Scan area | 18 × 18 µm at 4 K, 30 × 30 µm at room temperature |
| Sensitivity | To confirm |
| Spatial resolution | To confirm |
| Typical measurement time | To confirm |
| Sample size | To confirm |
| Surface roughness | To confirm |

Open to users. [Request access]({{ '/request-access/' | relative_url }})

</section>

<section class="home-section" markdown="1">

## Widefield NV microscope and TR-MOKE

<div class="eq-row" markdown="1">
<div markdown="1">

| Temperature | To confirm |
| Magnetic field | To confirm |

### How it works

A diamond chip with a thin layer of NV centres is placed on the sample. A camera records the NV glow across the whole field of view, giving a magnetic field value at every pixel.

In time-resolved magneto-optic Kerr effect (TR-MOKE) measurements, the polarisation of a reflected laser pulse rotates in proportion to the sample's magnetisation. One pulse excites the sample and a delayed pulse probes it, and changing the delay follows the magnetisation in time.

Not yet open to users.

</div>
<div class="home-empty eq-photo">Photo</div>
</div>

</section>

<section class="home-section" markdown="1">

## Dilution refrigerator

<div class="eq-row" markdown="1">
<div markdown="1">

A Bluefors dilution refrigerator with optical access. Widefield NV imaging is being added.

| Temperature | Down to 10 mK |
| Magnetic field | Up to 9 T out of plane, 1 T in plane |

Not yet open to users.

</div>
<div class="home-empty eq-photo">Photo</div>
</div>

</section>

<section class="home-section" markdown="1">

## Microdiamond placement

<div class="eq-row" markdown="1">
<div markdown="1">

We place microdiamonds containing NV centres at chosen positions on a sample or device, for use as local magnetic field sensors.

Not yet open to users.

</div>
<div class="home-empty eq-photo">Photo</div>
</div>

</section>
