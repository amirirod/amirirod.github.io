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
</style>

{% for tag in site.tags %}
  <!-- Use the tag name to create a unique ID for JavaScript to target -->
  <h3>
    <button style="width: 100%; font-size: 1.2rem; font-weight: 300; font-family: Palatino" onclick="toggleTagList('{{ tag[0] | slugify }}')">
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
      <a href="{{ post.url }}" class="shrink-btn" ontouchstart="" style="color: #BB0000; letter-spacing: -1px; font-weight: 300; text-decoration: underline white !important">{{ post.date | date: "%B %d, %Y"}} - {{ post.title }}</a>
      </div>
    </li>
  {% endfor %}
</ul>
  <hr>
{% endfor %}
<script>
function toggleTagList(tagId) {
  var x = document.getElementById(tagId);
  if (x.style.display === "none" || x.style.display === "") {
    x.style.display = "block";
  } else {
    x.style.display = "none";
  }
}
    window.addEventListener('DOMContentLoaded', () => {
  // 1. Get the mark from the URL
  const urlParams = new URLSearchParams(window.location.search);
  const incomingMark = urlParams.get('mark');
  // 2. Retrieve your existing list (e.g., from localStorage or a global array)
  let selectedMarks = JSON.parse(localStorage.getItem('selectedMarks')) || [];
  // 3. Add the new mark if it exists and isn't already in the list
  if (incomingMark && !selectedMarks.includes(incomingMark)) {
    selectedMarks.push(incomingMark);
    localStorage.setItem('selectedMarks', JSON.stringify(selectedMarks));
  }
  // 4. Call whatever function renders your selected marks UI
  console.log('Current selected marks:', selectedMarks);
  // renderSelectedMarks(selectedMarks); 
});
</script>
</html>

