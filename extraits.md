---
layout: default
schema_tortok: true
image: /images/cover_tortok.jpg
title: Extraits gratuits
description: "Extraits gratuits des livres et histoires des Éditions Coquerelle, dont Tortok, roman de Simon Lévesque : un dude de Laval piégé dans un cauchemar éveillé aux allures de jeu vidéo."
permalink: /extraits/
---
{%- comment -%}
  Extraits pris dans les fiches des livres et des histoires (champ « extraits » : liste de { texte }),
  avec la couverture, le résumé (champ « resume ») et le lien de l'œuvre (_includes/lien-oeuvre.html).
  Un bloc par extrait ; tous cachés sauf un. Le bouton en affiche un autre au hasard
  (initExtraitAleatoire dans assets/js/main.js). Sans JavaScript : le premier reste visible.
{%- endcomment -%}
{%- comment -%} Extraits vides (élément ajouté puis laissé blanc dans l'interface) : ignorés. {%- endcomment -%}
{%- include trier-oeuvres.html docs=site.livres liste="livres" -%}
{%- assign livres = oeuvres_triees -%}
{%- include trier-oeuvres.html docs=site.histoires liste="histoires" -%}
{%- assign histoires = oeuvres_triees -%}
{%- assign oeuvres = livres | concat: histoires -%}
{%- assign premier = true -%}

<div class="page-content">

<h1>Extraits gratuits</h1>

<div class="extraits" aria-live="polite">
{%- for oeuvre in oeuvres %}
  {%- if oeuvre.extraits and oeuvre.extraits.size > 0 %}
  {%- include lien-oeuvre.html item=oeuvre -%}
  {%- assign src = oeuvre.image -%}
  {%- if src and src != "" -%}
    {%- assign debut = src | slice: 0 -%}
    {%- unless debut == "/" -%}{%- assign src = "/images/" | append: src -%}{%- endunless -%}
  {%- endif -%}
  {%- for extrait in oeuvre.extraits %}
  {%- assign texte_extrait = extrait.texte | strip -%}
  {%- if texte_extrait == "" %}{% continue %}{% endif %}
  <article class="extrait-oeuvre"{% unless premier %} hidden{% endunless %}>
    {%- assign premier = false %}
    {% if src and src != "" %}<img class="cover-image" src="{{ src | relative_url }}" alt="Couverture de {{ oeuvre.title }}{% if oeuvre.auteur and oeuvre.auteur != '' %}, de {{ oeuvre.auteur }}{% endif %}">{% endif %}
    {%- if oeuvre.resume and oeuvre.resume != "" %}
    <div class="resume">
    {%- assign paragraphes = oeuvre.resume | split: "

" -%}
    {%- for para in paragraphes %}
      <p>{{ para | strip | newline_to_br }}</p>
    {%- endfor %}
    </div>
    {%- endif %}
    <p class="extract-source">Extrait de :
      {% if oeuvre_lien != "" -%}
      <a href="{{ oeuvre_lien }}"{% if oeuvre_externe %} target="_blank" rel="noopener"{% endif %}>{{ oeuvre.title }}</a>
      {%- if oeuvre_externe %} (en vente sur Amazon<span class="visually-hidden">, nouvel onglet</span>){% else %} (à lire gratuitement au complet){% endif %}
      {%- else -%}
      {{ oeuvre.title }}{% if oeuvre.a_venir %} (à venir){% endif %}
      {%- endif %}</p>
    <blockquote class="extrait-box extrait">
      {{ extrait.texte | markdownify }}
    </blockquote>
  </article>
  {%- endfor %}
  {%- endif %}
{%- endfor %}
</div>

<button class="button" type="button" id="extrait-aleatoire" hidden>Générer un nouvel extrait aléatoire</button>

</div>
