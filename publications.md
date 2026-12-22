---
layout: default
title: Publications
permalink: /publications/
class: wide   # wider layout + Proxima Nova / Figtree (see style.css)
---
# First-author papers

<p class="lead">I mainly study runaway stars, especially compact stars flung out at extreme speeds when their companion explodes. I am also interested in 
high-energy physics phenomena, and machine learning applications.</p>

<!-- Papers come from _data/papers.yml; edit that file to add or change entries. -->
<ol class="papers">
{% for p in site.data.papers %}
  <li class="paper">
    <div class="paper-side">
      <div class="paper-meta">{{ p.year }}<br>{{ p.journal }}</div>
      <div class="paper-links">
        {% if p.arxiv %}<a href="https://arxiv.org/abs/{{ p.arxiv }}">arXiv</a>{% endif %}
        {% if p.ads %}<a href="{{ p.ads }}">ADS</a>{% endif %}
        <a href="https://doi.org/{{ p.doi }}">DOI</a>
        {% if p.project %}<a class="project" href="{{ p.project | relative_url }}">Project</a>{% endif %}
      </div>
    </div>
    <div class="paper-body">
    <h3><a href="https://doi.org/{{ p.doi }}">{{ p.title }}</a></h3>
    <p class="paper-authors">{{ p.authors }}</p>
    <p>{{ p.summary }}</p>
    <ul class="tags">{% for t in p.tags %}<li>{{ t }}</li>{% endfor %}</ul>
    </div>
  </li>
{% endfor %}
</ol>

<p class="paper-note">Full publication list on <a href="https://scixplorer.org/">SciX / ADS</a>.</p>
