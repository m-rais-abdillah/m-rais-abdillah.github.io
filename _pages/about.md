---
permalink: /
title: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hello! _Selamat datang!_

I am a meteorologist and climate scientist interested in understanding weather and climate processes over the Maritime Continent and their impacts on society and the environment.

My research focuses on climate variability, tropical meteorology, extreme weather, and climate change, with particular emphasis on the interactions between large-scale climate systems and regional weather over Indonesia and the surrounding Maritime Continent.

<h2>Education</h2>
* Ph.D. in Geophysics, Tohoku University, 2018
* M.S. in Geophysics, Tohoku University, 2015
* B.S. in Meteorology, Bandung Institute of Technology (ITB), 2012

<h2>Work experience</h2>
* 2026-08 to present: Associate Professor
  * Faculty of Earth Sciences and Technology, ITB

* 2020-05 to 2026-07: Assistant Professor
  * Faculty of Earth Sciences and Technology, ITB

* 2018-10 to 2020-04: Lecturer
  * Faculty of Earth Sciences and Technology, ITB
  
* 2013-01 to 2013-07: Flood Risk Analyst
  * PT. MAIPARK Reinsurance, Jakarta, Indonesia
  
<h2>Selected publications</h2>

{%- assign selected_pubs = site.publications | where: "selected", true | reverse -%}
{%- for post in selected_pubs -%}
<div class="publication-item">
<div class="publication-title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></div>
<div class="publication-authors">{{ post.author }}</div>
<div class="publication-venue"><em>{{ post.venue }}</em>, {{ post.date | date: "%Y" }}</div>
</div>
{%- endfor %}

[See all publications]({{ "/publications/" | relative_url }})
