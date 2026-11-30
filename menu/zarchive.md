---
layout: window
title: Blog Archive
tags: menu
window_title: "Search"
---
<html>
<style>
.dropdown {
  position: relative;
  display: inline-block;
}
.dropdown-content {
  display: none;
  position: absolute;
  background-color: #f1f1f1;
  min-width: 160px;
  box-shadow: 0px 8px 16px 0px rgba(0,0,0,0.2);
  z-index: 1;
}
/* Links inside the dropdown */
.dropdown-content a {
  color: black;
  padding: 12px 16px;
  text-decoration: none;
  display: block;
}
/* Change color of dropdown links on hover */
.dropdown-content a:hover {
  background-color: #ddd;
}
/* SHOW the dropdown menu when hovering over the container */
.dropdown:hover .dropdown-content {
  display: block;
  }
  .mark-toggle {
      padding: 6px 12px;
      margin: 4px;
      background: #black !important;
      border: 1px dotted grey !important;
      color: rgb(170, 170, 170) !important;
      cursor: pointer;
      font-family: "Palatino";
      font-weight: 300;
      letter-spacing: -1px;
      transition: border-radius 0.4s ease, background 0.4s ease, color 0.4s ease, border 0.4s ease;
    }
    .doors {
      background: rgb(255,255,255) !important;
      color: black !important;
      border: 1px dotted #8A0D10 !important;
      border-radius: 8px;
      font-weight: bold;
      transition: border-radius 0.4s ease, background 0.4s ease, color 0.4s ease, border 0.4s ease;
      }
</style>

{% for tag in site.tags %}
  <!-- Use the tag name to create a unique ID for JavaScript to target -->
  <h3>
    <button class="mark-toggle" id="butt" style="width: 100%; font-size: 1.2rem; font-weight: 300; font-family: Palatino" onclick="toggleTagList('{{ tag[0] | slugify }}')">
      {{ tag[0] }}
    </button>
  </h3>
  
  
  <!-- The list starts hidden by default using display:none -->
 <!--
  <ul id="{{ tag[0] | slugify }}" style="display: none; font-size: 0.9rem; font-weight: 300; font-family: Palatino">
    {% for post in tag[1] %}
      <li>
        <a href="{{ post.url }}">{{ post.date | date: "%B %d, %Y"}} - {{ post.title }}</a>
      </li>
    {% endfor %}
  </ul>
  -->
  <ul id="{{ tag[0] | slugify }}" style="display: none; font-size: 0.9rem; font-weight: 300; ; list-style-type: none; padding-left: 0; color: white !important; letter-spacing: -1px">
  {% assign current_month = "" %}
  
  {% for post in tag[1] %}
    {% assign post_month = post.date | date: "%B %Y" %}
    {% if post_month != current_month %}
      {% assign current_month = post_month %}
      <li style="font-weight: bold; font-family: Palatino; margin-top: 10px; margin-bottom: 5px;">{{ current_month }}</li>
    {% endif %}
    <li style="padding-left: 15px;">
    <div class="shrink-btn" ontouchstart="">
      <a href="{{ post.url }}" class="hover-link shrink-btn" ontouchstart="" style="color: #BB0000; letter-spacing: -1px; font-weight: 300; text-decoration: underline white !important">{{ post.date | date: "%B %d, %Y"}} - {{ post.title }}</a>
      </div>
    </li>
  {% endfor %}
</ul>
  <hr>
{% endfor %}
<script>
function toggleTagList(tagId) {
  var x = document.getElementById(tagId);
  const butt = document.getElementById("butt")
  if (x.style.display === "none" || x.style.display === "") {
    x.style.display = "block";
    butt.classList.add('doors')
  } else {
    x.style.display = "none";
    butt.classList.remove('doors')
  }
}
    window.addEventListener('DOMContentLoaded', () => {
    const urlParams = new URLSearchParams(window.location.search);
    if (urlParams.get('open') === 'true') {
      openWindow();
    }
  });
</script>
</html>

