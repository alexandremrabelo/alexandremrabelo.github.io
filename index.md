---
layout: default
title: Home
---
<section class="profile">
  {% comment %} Para pôr uma foto: salve como assets/img/profile.jpg e troque o div "photo placeholder" pela linha do img abaixo. {% endcomment %}
  {% comment %}<img class="photo" src="{{ '/assets/img/profile.jpg' | relative_url }}" alt="Alexandre Rabelo">{% endcomment %}
  <div class="photo placeholder" aria-hidden="true">AR</div>
  <div>
    <h1>Alexandre Rabelo</h1>
    <p class="role">Professor of Economics · Mackenzie Presbyterian University · FGV EESP</p>
    <p class="contact">
      <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a> · <a href="mailto:{{ site.author.email_fgv }}">{{ site.author.email_fgv }}</a>
      {% if site.links.orcid != "" %}· <a href="{{ site.links.orcid }}">ORCID</a>{% endif %}
      {% if site.links.lattes != "" %}· <a href="{{ site.links.lattes }}">Lattes</a>{% endif %}
      {% if site.links.ssrn != "" %}· <a href="{{ site.links.ssrn }}">SSRN</a>{% endif %}
      {% if site.links.scholar != "" %}· <a href="{{ site.links.scholar }}">Google Scholar</a>{% endif %}
      {% if site.links.github != "" %}· <a href="{{ site.links.github }}">GitHub</a>{% endif %}
      · <a href="{{ '/cv/' | relative_url }}">CV</a>
    </p>
  </div>
</section>

I am an applied microeconomist. I am a professor of economics at Mackenzie Presbyterian University (Universidade Presbiteriana Mackenzie) in São Paulo, and I also teach at the São Paulo School of Economics (FGV EESP), where I received my Ph.D. in Economics in 2022. From 2023 to 2025 I was a postdoctoral researcher at the Institute for Health Policy Studies (IEPS).

My research asks how political institutions and public policies shape outcomes in Brazil. One line of work studies local politics: whether electing non-white mayors changes who runs the municipal bureaucracy, and how holding office affects politicians' careers and earnings. Another studies the political economy of health, including campaign donations and meetings between firms and the health regulator. I also work on trade and local labor markets, land use, and sports economics. I rely on regression discontinuity, difference-in-differences, randomized evaluations, and new datasets built from administrative records and text. See my [research]({{ '/research/' | relative_url }}).

## News

- **Nov 2026** · "Do Black Politicians Matter?" (with Fernanda Estevan, Thiago de Lucena Coelho, and Marcos Nakaguma) is out in the *Journal of Development Economics*.
- **Sep 2026** · New working paper: "The Impacts of Mercosur on the Brazilian Labor Market."
- **Aug 2026** · New working papers on stadiums and attendance in Brazilian football, and on the US-China trade war and land use in Brazil.
