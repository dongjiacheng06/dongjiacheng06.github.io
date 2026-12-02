---
layout: homepage
---

## About Me

I am an undergraduate student majoring in Electrical Engineering at Zhejiang University's [ZJU-UIUC Institute](https://zjui.intl.zju.edu.cn/en). I am fortunate to be advised by [Prof. Yinghao Xu](https://justimyhxu.github.io/). I currently work as a Research Intern at [RobbyAnt](https://www.robbyant.com/). Previously, I worked as a research assistant at the CVNext Lab in the ZJU-UIUC Institute, mentored by [Gaoang Wang](https://cvnext.github.io/).

My research interests lie in vision foundation models and embodied foundation models. I am interested in how visual representations can support understanding of the physical world and guide robots' actions within it. My long-term goal is to build embodied intelligence that connects perception, understanding, and action.

## News

<div class="news-board" role="region" aria-label="News" tabindex="0">
  <div class="news-item">
    <span class="news-date">Nov 2026</span>
    <div class="news-body"><a href="https://arxiv.org/abs/2611.36099"><strong>LingBot-Map 2.0</strong></a> is released! See the <a href="https://technology.robbyant.com/lingbot-map-v2">project page</a> for more details.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Nov 2026</span>
    <div class="news-body">Our paper <a href="https://arxiv.org/abs/2611.11169"><strong>Map2SLAM</strong></a> is out! See the <a href="https://robbyant-research.github.io/Map2SLAM/">project page</a> for more details.</div>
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
    <div class="news-body"><strong>MeMix</strong> is out! See our <a href="./MeMix/">project page</a> for more details.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Dec 2025</span>
    <div class="news-body">Our paper <a href="https://arxiv.org/abs/2512.18386"><strong>RecurGS</strong></a> is out!</div>
  </div>
  <div class="news-item">
    <span class="news-date">Oct 2025</span>
    <div class="news-body">Awarded the <strong>National Scholarship</strong> for academic excellence.</div>
  </div>
  <div class="news-item">
    <span class="news-date">Jan 2025</span>
    <div class="news-body">Won the <strong>Outstanding Award</strong> and <strong>SIAM Award</strong> in MCM 2025.</div>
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

- &#x1F3D3; <strong>Sports.</strong> I love table tennis and I&rsquo;m a chopper &mdash; always happy to play a game. Also into fitness and running.
- &#x1F4F7; <strong>Photography.</strong> Capturing street life and quiet corners of the city.
- &#x1F3B5; <strong>Music.</strong> Currently deep in R&amp;B and Chinese folk.
- &#x1F4DA; <strong>Reading.</strong> From philosophy and economics to online novels &mdash; all of it.

<div class="visitor-counter">
  <a href="https://www.easycounter.com/" aria-label="EasyCounter website">
    <img src="https://www.easycounter.com/counter.php?jiachengdong" alt="Unique visitor counter">
  </a>
  <small>unique visitors since December 2025</small>
</div>
