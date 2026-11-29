---
layout: homepage
og_image: https://dongjiacheng06.github.io/assets/images/photos/thumbs/20261024-guitarist.jpg
title: Life
description: Photographs by Jiacheng Dong.
---

<a class="life-back" href="/">&larr; Home</a>

## Life

<div class="photo-grid">
{% for photo in site.data.photos %}
  <figure class="photo-item" id="photo-{{ forloop.index0 }}">
    <a href="/assets/images/photos/full/{{ photo.file }}" target="_blank" rel="noopener">
      <img src="/assets/images/photos/thumbs/{{ photo.file }}" alt="{{ photo.alt }}" loading="lazy" decoding="async">
    </a>
    <figcaption>
      <span class="photo-date">{{ photo.date | date: "%b %-d, %Y" }}</span>
      <span class="photo-place">{{ photo.place }}</span>
    </figcaption>
  </figure>
{% endfor %}
</div>

<div class="photo-lightbox" id="photo-lightbox" role="dialog" aria-modal="true" aria-label="Photo viewer" hidden>
  <button type="button" class="photo-lightbox-close" aria-label="Close">&times;</button>
  <button type="button" class="photo-lightbox-nav photo-lightbox-prev" aria-label="Previous photo">&lsaquo;</button>
  <figure>
    <img alt="">
    <figcaption></figcaption>
  </figure>
  <button type="button" class="photo-lightbox-nav photo-lightbox-next" aria-label="Next photo">&rsaquo;</button>
</div>

<script>
  // Open photos in an overlay instead of a new tab. Without JS the links still open the full image.
  (function () {
    var box = document.getElementById('photo-lightbox');
    var links = Array.prototype.slice.call(document.querySelectorAll('.photo-item > a'));
    if (!box || !links.length) return;
    var img = box.querySelector('img'), cap = box.querySelector('figcaption'), idx = 0;
    var closeBtn = box.querySelector('.photo-lightbox-close');
    var prevBtn = box.querySelector('.photo-lightbox-prev');
    var nextBtn = box.querySelector('.photo-lightbox-next');
    var previouslyFocused = null;
    var touchStartX = null, touchStartY = null;

    function show(i) {
      idx = (i + links.length) % links.length;
      var a = links[idx], fig = a.parentNode;
      img.src = a.getAttribute('href');
      img.alt = a.querySelector('img').alt;
      cap.textContent = fig.querySelector('.photo-date').textContent + ' \u00b7 ' + fig.querySelector('.photo-place').textContent;
    }
    function open(i) {
      previouslyFocused = document.activeElement;
      show(i);
      box.hidden = false;
      document.body.classList.add('photo-lightbox-open');
      if (closeBtn) closeBtn.focus();
    }
    function close() {
      if (box.hidden) return;
      box.hidden = true;
      img.removeAttribute('src');
      document.body.classList.remove('photo-lightbox-open');
      if (/^#photo-\d+$/.test(window.location.hash) && window.history && history.replaceState) {
        history.replaceState(null, '', window.location.pathname + window.location.search);
      }
      if (previouslyFocused && typeof previouslyFocused.focus === 'function') {
        previouslyFocused.focus();
      }
    }
    links.forEach(function (a, i) {
      a.addEventListener('click', function (e) {
        if (e.metaKey || e.ctrlKey || e.shiftKey) return;  // let modified clicks open a tab
        e.preventDefault(); open(i);
      });
    });
    closeBtn.addEventListener('click', close);
    prevBtn.addEventListener('click', function () { show(idx - 1); });
    nextBtn.addEventListener('click', function () { show(idx + 1); });
    box.addEventListener('click', function (e) { if (e.target === box) close(); });
    box.addEventListener('touchstart', function (e) {
      if (e.touches.length !== 1) return;
      touchStartX = e.touches[0].clientX;
      touchStartY = e.touches[0].clientY;
    }, { passive: true });
    box.addEventListener('touchend', function (e) {
      if (touchStartX === null || e.changedTouches.length !== 1) return;
      var dx = e.changedTouches[0].clientX - touchStartX;
      var dy = e.changedTouches[0].clientY - touchStartY;
      touchStartX = touchStartY = null;
      if (Math.abs(dx) > 45 && Math.abs(dx) > Math.abs(dy) * 1.2) {
        show(dx < 0 ? idx + 1 : idx - 1);
      }
    }, { passive: true });
    document.addEventListener('keydown', function (e) {
      if (box.hidden) return;
      if (e.key === 'Escape') close();
      else if (e.key === 'ArrowLeft') show(idx - 1);
      else if (e.key === 'ArrowRight') show(idx + 1);
      else if (e.key === 'Tab') {
        var focusables = [closeBtn, prevBtn, nextBtn].filter(function (el) {
          return el && el.offsetParent !== null;
        });
        if (!focusables.length) return;
        var current = focusables.indexOf(document.activeElement);
        e.preventDefault();
        var nextIndex = e.shiftKey
          ? (current <= 0 ? focusables.length - 1 : current - 1)
          : (current + 1) % focusables.length;
        focusables[nextIndex].focus();
      }
    });

    var hashMatch = /^#photo-(\d+)$/.exec(window.location.hash);
    if (hashMatch) {
      var targetIndex = parseInt(hashMatch[1], 10);
      if (targetIndex >= 0 && targetIndex < links.length) {
        open(targetIndex);
      }
    }
  })();
</script>
