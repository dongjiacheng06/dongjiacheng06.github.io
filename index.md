---
layout: homepage
---

## About Me

I am an undergraduate student majoring in Electrical Engineering at Zhejiang University's [ZJU-UIUC Institute](https://zjui.intl.zju.edu.cn/en). I am fortunate to be advised by [Yinghao Xu](https://justimyhxu.github.io/). I currently work as a Research Intern at [RobbyAnt](https://www.robbyant.com/). Previously, I worked as a research assistant at the CVNext Lab in the ZJU-UIUC Institute, mentored by [Gaoang Wang](https://cvnext.github.io/).

My research interests lie in vision foundation models and embodied foundation models. I am interested in how visual representations can support understanding of the physical world and guide robots' actions within it. My long-term goal is to build embodied intelligence that connects perception, understanding, and action.

## News

<div class="news-board" role="region" aria-label="News" tabindex="0">
  <div class="news-item">
    <span class="news-date">Dec 2026</span>
    <div class="news-body">Two papers accepted to <strong>ICLR 2027</strong>: <a href="./MeMix/"><strong>MeMix</strong></a> and <a href="https://openreview.net/forum?id=2Yi1km4MeS"><strong>GeoAct</strong></a>.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Dec 2026</span>
    <div class="news-body">Released <a href="https://robbyant-research.github.io/VR4WAM/"><strong>VR4WAM</strong></a>, a controlled study of visual representations for world&ndash;action models, scaled to 24k hours of robot data (<a href="https://arxiv.org/abs/2612.12528">arXiv</a>, <a href="https://github.com/robbyant-research/VR4WAM">code</a>, <a href="https://huggingface.co/Robbyant-Research/VR4WAM">models</a>).</div>
  </div>
  <div class="news-item">
    <span class="news-date">Nov 2026</span>
    <div class="news-body"><a href="https://technology.robbyant.com/lingbot-map-v2"><strong>LingBot-Map 2.0</strong></a> is open-sourced for long-horizon streaming 3D reconstruction (<a href="https://arxiv.org/abs/2611.36099">report</a>, <a href="https://github.com/Robbyant/lingbot-map-v2">code</a>).</div>
  </div>
  <div class="news-item">
    <span class="news-date">Nov 2026</span>
    <div class="news-body">Preprint on turning streaming map predictors into real-time SLAM: <a href="https://robbyant-research.github.io/Map2SLAM/"><strong>Map2SLAM</strong></a> (<a href="https://arxiv.org/abs/2611.11169">arXiv</a>).</div>
  </div>
  <div class="news-item">
    <span class="news-date">Sep 2026</span>
    <div class="news-body">New blog post (in Chinese): <a href="/blog/2026/paper-inflation/"><strong>How to Evaluate a Researcher After Paper Inflation?</strong></a></div>
  </div>
  <div class="news-item">
    <span class="news-date">May 2026</span>
    <div class="news-body">Won <strong>Gold</strong> at the Zhejiang Provincial &ldquo;Challenge Cup&rdquo;.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Mar 2026</span>
    <div class="news-body">Introduced <a href="./MeMix/"><strong>MeMix</strong></a>, training-free selective memory updates for streaming 3D reconstruction (<a href="https://arxiv.org/abs/2603.15330">arXiv</a>, <a href="https://github.com/dongjiacheng06/MeMix">code</a>).</div>
  </div>
  <div class="news-item">
    <span class="news-date">Dec 2025</span>
    <div class="news-body">First preprint on arXiv: <a href="https://arxiv.org/abs/2512.18386"><strong>RecurGS</strong></a>, recurrent Gaussian fusion for interactive scene modeling.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Oct 2025</span>
    <div class="news-body">Awarded the <strong>National Scholarship</strong> for academic excellence.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Jan 2025</span>
    <div class="news-body">Won the <strong>Outstanding Winner</strong> and <strong>SIAM Award</strong> in MCM 2025.</div>
  </div>
</div>

<script>
  // Fade the News box's bottom edge until it is scrolled to the end, so the last items are discoverable.
  (function () {
    var board = document.querySelector('.news-board');
    if (!board) return;
    function update() {
      board.classList.toggle('has-more', board.scrollTop + board.clientHeight < board.scrollHeight - 4);
    }
    board.addEventListener('scroll', update, { passive: true });
    window.addEventListener('resize', update);
    update();
  })();
</script>

{% include_relative _includes/publications.md %}

{% include_relative _includes/education.html %}

{% include_relative _includes/selected_awards.html %}

{% include home_life.html %}

## Beyond Research

- <span class="br-emoji" aria-hidden="true">&#x1F3D3;</span><strong>Sports.</strong> I love table tennis and I&rsquo;m a chopper &mdash; always happy to play a game. Also into fitness and running.
- <span class="br-emoji" aria-hidden="true">&#x1F4F7;</span><strong>Photography.</strong> Capturing street life and quiet corners of the city.
- <span class="br-emoji" aria-hidden="true">&#x1F3B5;</span><strong>Music.</strong> Currently deep in R&amp;B and Chinese folk.
- <span class="br-emoji" aria-hidden="true">&#x1F4DA;</span><strong>Reading.</strong> From philosophy and economics to online novels &mdash; all of it.

<div class="bottom-bar">
  <div class="visitor-counter">
    <a href="https://www.easycounter.com/" aria-label="EasyCounter website">
      <img src="https://www.easycounter.com/counter.php?jiachengdong" alt="Unique visitor counter">
    </a>
    <small>unique visitors since December 2025</small>
  </div>
  {% if site.data.friends and site.data.friends.size > 0 %}
  <a
    href="{{ site.data.friends.first.url }}"
    id="random-friend-btn"
    class="random-friend-btn"
    target="_blank"
    rel="noopener"
    title="Jump to a random friend's homepage"
  >
    <svg viewBox="0 0 16 16" width="12" height="12" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <polyline points="11 2 14 2 14 5"></polyline>
      <line x1="2" y1="14" x2="14" y2="2"></line>
      <polyline points="14 11 14 14 11 14"></polyline>
      <line x1="9.5" y1="9.5" x2="14" y2="14"></line>
      <line x1="2" y1="2" x2="6.5" y2="6.5"></line>
    </svg>
    <span>Visit a friend</span>
  </a>
  <script>
    (function () {
      var btn = document.getElementById('random-friend-btn');
      var friends = {{ site.data.friends | map: 'url' | jsonify }};
      if (!btn || !friends || !friends.length) return;
      var bag = [];
      var last = null;
      function nextUrl() {
        if (!bag.length) {
          bag = friends.slice();
          for (var i = bag.length - 1; i > 0; i--) {
            var j = Math.floor(Math.random() * (i + 1));
            var tmp = bag[i]; bag[i] = bag[j]; bag[j] = tmp;
          }
          if (bag.length > 1 && bag[bag.length - 1] === last) {
            var swap = bag[0]; bag[0] = bag[bag.length - 1]; bag[bag.length - 1] = swap;
          }
        }
        last = bag.pop();
        return last;
      }
      btn.href = nextUrl();
      btn.addEventListener('click', function () {
        setTimeout(function () { btn.href = nextUrl(); }, 0);
      });
    })();
  </script>
  {% endif %}
</div>
