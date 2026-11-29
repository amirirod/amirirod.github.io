---
layout: window
title: "Search"
window_title: "Surprise Alert!"
window_text: "This text loads directly inside the window overlay."
---
<html lang="en" data-darkreader-mode="filter" data-darkreader-scheme="dark">
<head>
  <meta charset="UTF-8" />
  <style>
.scroll-grid {
  display: grid;
  grid-template-rows: repeat(2, 35px);   /* Creates 2 fixed-height rows */
  grid-auto-flow: column;                /* Fills columns top-to-bottom, adding new columns horizontally */
  grid-auto-columns: max-content;              /* Sets width for each generated column (adjust as needed) */    
  gap: 10px; /* Optional: spacing between grid items */
  overflow-x: auto;                      /* Enables horizontal scrolling */
  overscroll-behavior-inline: contain;   /* Prevents page swipe navigation on touch devices */
  /* scroll-snap-type: x mandatory;         /* Snaps cards neatly into place when scrolling */
  padding-bottom: 12px;                  /* Prevents scrollbar from overlapping card shadows */
}
    .mark-toggle {
      padding: 6px 12px;
      margin: 4px;
      background: #black !important;
      border: 1px dotted grey !important;
      color: #222;
      cursor: pointer;
      font-family: "Palatino";
      font-weight: 300;
      letter-spacing: -1px;
      transition: border-radius 0.4s ease, background 0.4s ease, border-color 0.4s ease;
    }
    #mark-buttons .mark-toggle.active {
      color: #ffffff !important;
      border-color: #ED6E69 !important;
    }
    .tag-group {
      margin-top: 1.25rem;
    }
    .tag-group ul {
      list-style: disc;
      padding-left: 1.5rem;
    }
    .post-item {
      margin: 0.25rem 0;
    }
    .doors {
      background: rgb(207, 122, 114) !important;
      text-color: #000001 !important;
      border: 1px solid #CF7A72 !important;
      border-radius: 8px;
      font-weight: bold;
      transition: border-radius 0.4s ease, background 0.4s ease, border-color 0.4s ease;
      }
.pillbox {
  width: 94%
}
@media (max-width: 500px) {
  width: 90%
}
.pillbox > div {
  color: #000000 !important;
  background-size: cover;
  font-weight: 300;
  font-family: 'Palatino';
  letter-spacing: -1px;
  border-radius: 8px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 32px;
  padding: 0 10px;
  margin: 2px;
  opacity: 1;
  transform: scale(1);
  transition: transform 0.4s ease, opacity 0.4s ease, background 0.4s ease, border-radius 0.4s ease;
  @starting-style {
    opacity: 0;
    transform: scale(0.01);
    background: rgb(0, 0, 0);
    border-radius: 0px;
  }
}
    html[data-darkreader-scheme="dark"] .pillbox > div {
background-image: url("data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAQAAAC1HAwCAAAAC0lEQVR42mP8/x8AAwMCAO+ip1sAAAAASUVORK5CYII=") !important;
  background-repeat: repeat !important;
  color: #000000 !important;
}
/* Add this rule to handle exit transitions */
.pillbox > div.is-removing {
  opacity: 0;
  transform: scale(0.01);
  background: rgb(0, 0, 0);
  border-radius: 0px;
}
    .pillbox > span {
  background: rgb(0, 256, 114) !important;
  display: inline-block;     /* Enables vertical alignment while staying inline */
  height: 5px;
}
    .X-butt {
      border: none;
      background: black;
      align-items: center;    
  justify-content: center;
      text-align-last: center;
      width: 6%;
      }
    @media (max-width: 500px) {
      width: 10%;
      padding-left: 10px
    }
    .dax {
      background: url('/imgs/X1.png');
      clip-path: circle(50% at 50% 50%);
      background-size: contain;
      background-position: center;
      background-repeat: no-repeat;
      }
  </style>
</head>
  {% assign all_marks = "" | split: "" %}
  {% for post in site.posts %}
    {% if post.mark %}
      {% assign mark_list = post.mark | join: "," | split: "," %}
      {% for m in mark_list %}
        {% assign trimmed = m | strip %}
        {% if trimmed != "" %}
          {% assign all_marks = all_marks | push: trimmed %}
        {% endif %}
      {% endfor %}
    {% endif %}
  {% endfor %}
  {% assign unique_marks = all_marks | uniq | sort %}
<div style="border: 2px solid black !important">
<div class="content-section"  style="position: sticky !important; top: -5px; background: black; z-index: 5">
  <div >
    <p style="text-align: center; font-family: Palatino;">
    <div style="text-align: center; font-family: Palatino;">
         <!-- 2. Render the selectable toggle buttons -->
  <div id="mark-buttons" class="scroll-grid">
    {% for mark in unique_marks %}
      <button type="button" ontouchstart="" class="shrink-btn mark-toggle" style="scroll-snap-align: start" data-mark="{{ mark | slugify }}">
        {{ mark }}
      </button>
    {% endfor %}
  </div>
      </div>
      <hr>
        <!-- 3. Display the list of currently selected marks -->
  <div style="border: 2px dotted #DD756E !important; padding: 1px; border-radius: 10px; background-image: url('/imgs/Back.png');">
    <div style="display: flex; width: 100%">
      <div class="pillbox" id="selected-marks-list" style="box-sizing: border-box; align-items: center; display: inline-block; padding: 5px; text-align: left; border-right: 1px solid grey !important">
      <span class="empty-msg"></span>
      </div>
      <div ontouchstart="" class="shrink-btn X-butt" style="box-sizing: border-box; display: inline-block; padding: 5px; background: transparent">
        <button id="clear-button" class="dax" style="width: 100%; height: 100%; border: none; align-items: center; font-size: 1.5rem; font-family: 'Palatino';" >
        </button>
      </div>
    </div>
  </div>
    </p>
    <div style="
    background-image: url('/imgs/Untitled15.png');
    background-repeat: repeat;
    background-size: 5%;
    position: relative;
    z-index: 100;
    width: 100%;
    height: 40px;
    border-block: 1px solid grey;"
    >
    </div>
  </div>
</div>
  <!-- 4. Render posts grouped by tag, hiding tag sections with no matching posts -->
  <div id="posts-list" >
    {% for tag in site.tags %}
      {% assign tag_name = tag[0] %}
      {% assign tag_posts = tag[1] %}
      {% assign marked_posts = "" | split: "" %}
      {% for post in tag_posts %}
        {% if post.mark %}
          {% assign raw_marks = post.mark | join: "," | split: "," %}
          {% assign has_valid_mark = false %}
          {% for m in raw_marks %}
            {% if m | strip != "" %}
              {% assign has_valid_mark = true %}
            {% endif %}
          {% endfor %}
          {% if has_valid_mark %}
            {% assign marked_posts = marked_posts | push: post %}
          {% endif %}
        {% endif %}
      {% endfor %}
      {% if marked_posts.size > 0 %}
        <section class="tag-group" data-tag="{{ tag_name | slugify }}">
          <h2>{{ tag_name }}</h2>
          <ul style="list-style-type: none;">
            {% for post in marked_posts %}
              {% assign post_marks = "" | split: "" %}
              {% assign raw_marks = post.mark | join: "," | split: "," %}
              {% for m in raw_marks %}
                {% assign trimmed = m | strip %}
                {% if trimmed != "" %}
                  {% assign slug = trimmed | slugify %}
                  {% assign post_marks = post_marks | push: slug %}
                {% endif %}
              {% endfor %}
              {% assign unique_post_marks = post_marks | uniq %}
              <li class="post-entry" data-marks="{{ unique_post_marks | join: ',' }}">
                <article ontouchstart="" class="shrink-btn post-item">
                  <a style="color: #BB0000; letter-spacing: -1px; font-weight: 300; text-decoration: underline white;" href="{{ post.url | relative_url }}">{{ post.title }}</a>
                </article>
              </li>
            {% endfor %}
          </ul>
        </section>
      {% endif %}
    {% endfor %}
  </div>

  <p id="no-matches-msg" style="display: none;">No posts match the selected marks.</p>
  
  <script>
    /*
    document.addEventListener("DOMContentLoaded", () => {
      const buttons = document.querySelectorAll(".mark-toggle");
      const selectedList = document.getElementById("selected-marks-list");
      const tagGroups = document.querySelectorAll(".tag-group");
      const noMatchesMsg = document.getElementById("no-matches-msg");
      // Store active marks: slug -> label
      const selectedMarks = new Map();

      buttons.forEach((button) => {
        button.addEventListener("click", () => {
          const slug = button.dataset.mark;
          const label = button.textContent.trim();

          if (selectedMarks.has(slug)) {
            selectedMarks.delete(slug);
            button.classList.remove("doors");
          } else {
            selectedMarks.set(slug, label);
            button.classList.add("doors");
          }

          updateSelectedList();
          filterPosts();
        });
      });
*/
    document.addEventListener('DOMContentLoaded', () => {
  const buttons = document.querySelectorAll('.mark-toggle');
  const selectedList = document.getElementById('selected-marks-list');
  const tagGroups = document.querySelectorAll('.tag-group');
  const noMatchesMsg = document.getElementById('no-matches-msg');

  // Store active marks: slug -> label
  const selectedMarks = new Map();

  // Helper: Sync selectedMarks to the URL (?marks=slug1,slug2)
  function updateURL() {
    const url = new URL(window.location);
    if (selectedMarks.size > 0) {
      url.searchParams.set('marks', Array.from(selectedMarks.keys()).join(','));
    } else {
      url.searchParams.delete('marks');
    }
    window.history.replaceState({}, '', url);
  }

  // 1. Restore state from URL on initial page load
  const initialParams = new URLSearchParams(window.location.search);
  const savedMarks = initialParams.get('marks');
  if (savedMarks) {
    const slugs = savedMarks.split(',');
    buttons.forEach((button) => {
      const slug = button.dataset.mark;
      if (slugs.includes(slug)) {
        selectedMarks.set(slug, button.textContent.trim());
        button.classList.add('doors');
      }
    });
    // Apply initial UI/filtering if marks were present in the URL
    if (selectedMarks.size > 0) {
      updateSelectedList();
      filterPosts();
    }
  }
  // the clear
  const clearbutt = document.getElementById('clear-button');
if (clearbutt) {
  clearbutt.addEventListener('click', () => {
    selectedMarks.clear();
    buttons.forEach((button) => button.classList.remove('doors'));
    updateURL();
    updateSelectedList();
    filterPosts();
  });
}
                              
  // 2. Handle button clicks
  buttons.forEach((button) => {
    button.addEventListener('click', () => {
      const slug = button.dataset.mark;
      const label = button.textContent.trim();

      if (selectedMarks.has(slug)) {
        selectedMarks.delete(slug);
        button.classList.remove('doors');
      } else {
        selectedMarks.set(slug, label);
        button.classList.add('doors');
      }

      updateURL();
      updateSelectedList();
      filterPosts();
    });
  });
      /*
      function updateSelectedList() {
        selectedList.innerHTML = "";

        if (selectedMarks.size === 0) {
          selectedList.innerHTML = '<span class="empty-msg">All</span>';
          return;
        }

        // Convert the Map values to an array to get a proper numeric index
        const labels = Array.from(selectedMarks.values());

       labels.forEach((label, index) => {
          if (index > 0) {
            const separator = document.createElement("span");
            separator.textContent = " ";
            selectedList.appendChild(separator);
          }
        
          const div = document.createElement("div");
          div.textContent = label;
          selectedList.appendChild(div);
        });
      }
      */
      // Helper function to handle smooth exit transitions
function animateOutAndRemove(pill) {
  pill.classList.add('is-removing'); // Triggers CSS fade/shrink out
  
  // Wait for the transition duration (0.4s) to finish before removing from DOM
  setTimeout(() => {
    pill.remove();
    // Restore empty message if no pills remain
    if (selectedList.querySelectorAll('div[data-slug]').length === 0) {
      if (!selectedList.querySelector('.empty-msg')) {
        selectedList.innerHTML = '<span class="empty-msg"></span>';
      }
    }
  }, 400); // Matches your 0.4s CSS transition duration
}
function updateSelectedList() {
  const emptyMsg = selectedList.querySelector(".empty-msg");

  // Handle empty state if no marks are selected
  if (selectedMarks.size === 0) {
    // If pills exist, animate them out first
    const existingPills = selectedList.querySelectorAll('div[data-slug]');
    if (existingPills.length > 0) {
      existingPills.forEach(pill => animateOutAndRemove(pill));
    } else if (!emptyMsg) {
      selectedList.innerHTML = '<span class="empty-msg"></span>';
    }
    return;
  } else if (emptyMsg) {
    emptyMsg.remove();
  }

  // Remove pills that are no longer selected with an exit transition
  selectedList.querySelectorAll("div[data-slug]").forEach((pill) => {
    const slug = pill.dataset.slug;
    if (!selectedMarks.has(slug) && !pill.classList.contains('is-removing')) {
      animateOutAndRemove(pill);
    }
  });

  // Add only new pills that don't exist in the DOM yet
  selectedMarks.forEach((label, slug) => {
    if (!selectedList.querySelector(`div[data-slug="${slug}"]`)) {
      const div = document.createElement("div");
      div.dataset.slug = slug;
      div.textContent = label;
      selectedList.appendChild(div);
    }
  });
}
      function filterPosts() {
        const activeSlugs = Array.from(selectedMarks.keys());
        let totalVisiblePosts = 0;

        tagGroups.forEach((group) => {
          const entries = group.querySelectorAll(".post-entry");
          let visibleInGroup = 0;

          entries.forEach((entry) => {
            const postMarks = entry.dataset.marks ? entry.dataset.marks.split(",") : [];

            // Show all when none selected; otherwise require every selected mark
            // (change `.every` to `.some` if you want any selected mark to match)
            const isMatch =
              activeSlugs.length === 0 ||
              activeSlugs.every((slug) => postMarks.includes(slug));

            entry.style.display = isMatch ? "" : "none";
            if (isMatch) {
              visibleInGroup += 1;
            }
          });

          // Only display the tag section if at least one post in it is visible
          group.style.display = visibleInGroup > 0 ? "" : "none";
          totalVisiblePosts += visibleInGroup;
        });

        if (noMatchesMsg) {
          noMatchesMsg.style.display = totalVisiblePosts === 0 ? "" : "none";
        }
      }
    });
    </script>
</html>
