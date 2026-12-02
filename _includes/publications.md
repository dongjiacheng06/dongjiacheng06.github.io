<h2 id="publications">Publications</h2>

<div class="publication-filters" role="tablist" aria-label="Publications">
  <button id="selected-tab" type="button" role="tab" aria-selected="true" aria-controls="selected-panel" data-publication-filter="selected">Selected Publications</button>
  <button id="all-tab" type="button" role="tab" aria-selected="false" aria-controls="all-panel" tabindex="-1" data-publication-filter="all">All Publications</button>
</div>

<div id="selected-panel" class="publications section-list publication-panel" role="tabpanel" aria-labelledby="selected-tab" tabindex="0">
<ol class="bibliography">

{% for link in site.data.publications.main %}
{% if link.selected %}
{% include publication-card.html publication=link %}
{% endif %}
{% endfor %}

</ol>
</div>

<div id="all-panel" class="publication-panel" role="tabpanel" aria-labelledby="all-tab" tabindex="0" hidden>
<ol class="all-publications-list">
{% for link in site.data.publications.main %}
  <li>
    {% assign paper_url = link.arxiv | default: link.paper %}
    <div class="publication-title">{% if paper_url %}<a href="{{ paper_url }}" target="_blank" rel="noopener">{{ link.title }}</a>{% else %}{{ link.title }}{% endif %}</div>
    <div class="publication-authors">{{ link.authors }}</div>
    <div class="publication-meta">
      <span class="publication-venue">{{ link.conference | default: link.notes }}</span>
      {%- if link.arxiv or link.paper or link.code or link.page -%}
      <span class="publication-inline-links">
        {%- if link.arxiv %}<a href="{{ link.arxiv }}" target="_blank" rel="noopener">arXiv</a>{% endif -%}
        {%- if link.paper %}<a href="{{ link.paper }}" target="_blank" rel="noopener">Paper</a>{% endif -%}
        {%- if link.code %}<a href="{{ link.code }}" target="_blank" rel="noopener">Code{% if link.stars %}<span class="code-stars code-stars-inline" data-gh-repo="{{ link.github_repo }}"><svg class="star-icon" viewBox="0 0 16 16" aria-hidden="true"><path d="M8 .25a.75.75 0 0 1 .673.418l1.882 3.815 4.21.612a.75.75 0 0 1 .416 1.279l-3.046 2.97.719 4.192a.751.751 0 0 1-1.088.791L8 12.347l-3.766 1.98a.75.75 0 0 1-1.088-.79l.72-4.194L.818 6.374a.75.75 0 0 1 .416-1.28l4.21-.611L7.327.668A.75.75 0 0 1 8 .25Z"/></svg><span class="star-count">{{ link.stars }}</span></span>{% endif %}</a>{% endif -%}
        {%- if link.page %}<a href="{{ link.page }}" target="_blank" rel="noopener">Project</a>{% endif -%}
      </span>
      {%- endif -%}
    </div>
  </li>
{% endfor %}
</ol>
</div>

<script>
  (function () {
    var buttons = document.querySelectorAll('[data-publication-filter]');
    var videos = Array.prototype.slice.call(document.querySelectorAll('.teaser-video'));
    var reducedMotion = window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    var visibleVideos = new WeakSet();

    function syncVideos() {
      videos.forEach(function (video) {
        var panel = video.closest('.publication-panel');
        var hidden = panel && panel.hidden;
        if (reducedMotion || hidden || !visibleVideos.has(video)) {
          video.pause();
        } else {
          var p = video.play();
          if (p && typeof p.catch === 'function') p.catch(function () {});
        }
      });
    }

    if (videos.length) {
      if (reducedMotion) {
        videos.forEach(function (video) {
          video.removeAttribute('autoplay');
          video.pause();
          video.title = 'Click to play or pause';
          video.addEventListener('click', function () {
            if (video.paused) {
              var p = video.play();
              if (p && typeof p.catch === 'function') p.catch(function () {});
            } else {
              video.pause();
            }
          });
        });
      } else if ('IntersectionObserver' in window) {
        var observer = new IntersectionObserver(function (entries) {
          entries.forEach(function (entry) {
            if (entry.isIntersecting) visibleVideos.add(entry.target);
            else visibleVideos.delete(entry.target);
          });
          syncVideos();
        }, { threshold: 0.1 });
        videos.forEach(function (video) { observer.observe(video); });
      } else {
        videos.forEach(function (video) { visibleVideos.add(video); });
      }
    }

    function activate(button) {
      buttons.forEach(function (item) {
        var active = item === button;
        item.setAttribute('aria-selected', String(active));
        item.tabIndex = active ? 0 : -1;
        document.getElementById(item.getAttribute('aria-controls')).hidden = !active;
      });
      syncVideos();
    }
    buttons.forEach(function (button) {
      button.addEventListener('click', function () {
        activate(button);
      });
      button.addEventListener('keydown', function (event) {
        var index = Array.prototype.indexOf.call(buttons, button);
        if (event.key === 'ArrowRight') index = (index + 1) % buttons.length;
        else if (event.key === 'ArrowLeft') index = (index + buttons.length - 1) % buttons.length;
        else if (event.key === 'Home') index = 0;
        else if (event.key === 'End') index = buttons.length - 1;
        else return;
        event.preventDefault();
        activate(buttons[index]);
        buttons[index].focus();
      });
    });

    // Silently refresh GitHub stars when API is reachable; static count remains as fallback.
    (function () {
      var nodes = Array.prototype.slice.call(document.querySelectorAll('[data-gh-repo]'));
      if (!nodes.length || !window.fetch) return;
      function fmt(n) { return n >= 1000 ? (n / 1000).toFixed(1).replace(/\.0$/, '') + 'k' : String(n); }
      var repos = {};
      nodes.forEach(function (el) {
        var r = el.getAttribute('data-gh-repo');
        if (r) (repos[r] = repos[r] || []).push(el);
      });
      Object.keys(repos).forEach(function (repo) {
        var key = 'gh_stars:' + repo;
        try {
          var cached = sessionStorage.getItem(key);
          if (cached) {
            repos[repo].forEach(function (el) {
              var c = el.querySelector('.star-count');
              if (c) c.textContent = cached;
            });
            return;
          }
        } catch (e) {}
        fetch('https://api.github.com/repos/' + repo)
          .then(function (r) { return r.ok ? r.json() : null; })
          .then(function (data) {
            if (!data || typeof data.stargazers_count !== 'number') return;
            var val = fmt(data.stargazers_count);
            try { sessionStorage.setItem(key, val); } catch (e) {}
            repos[repo].forEach(function (el) {
              var c = el.querySelector('.star-count');
              if (c) c.textContent = val;
            });
          })
          .catch(function () {});
      });
    })();
  })();
</script>
