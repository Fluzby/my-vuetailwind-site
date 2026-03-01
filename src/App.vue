<script setup lang="ts">
import bmw1 from '../Images/bmw1.jpg'
import bmw2 from '../Images/bmw2.jpg'
import bmw3 from '../Images/bmw3.jpg'
import bmw4 from '../Images/bmw4.jpg'
</script>

<template>
  <div class="g80-editorial">
    <section class="intro panel">
      <p class="intro-copy">
        The G80 Acquisition Initiative is a focused campaign to secure a BMW G80 M3 and document
        the process with full budget discipline, milestone reporting, and brand-quality media.
      </p>

      <div class="intro-lower">
        <div>
          <p class="mini-title">Campaign objective</p>
          <a class="action" href="#support">Support Initiative</a>
        </div>

        <nav class="quick-nav" aria-label="Section navigation">
          <a href="#hero">Overview <span>↗</span></a>
          <a href="#gallery">Vehicle Gallery <span>↗</span></a>
          <a href="#support">Support Framework <span>↗</span></a>
        </nav>
      </div>
    </section>

    <section id="hero" class="hero panel">
      <img :src="bmw3" alt="BMW G80 M3 featured profile" />
      <div class="hero-overlay"></div>
      <h1>BMW G80 M3</h1>
      <p class="hero-note">
        A modern M benchmark combining track-level dynamics, executive usability, and long-term
        enthusiast value.
      </p>
    </section>

    <section id="gallery" class="gallery panel">
      <div class="gallery-head">
        <h2>g80.</h2>
        <p>04</p>
      </div>

      <div class="gallery-grid">
        <figure>
          <img :src="bmw2" alt="BMW G80 M3 side angle" />
        </figure>
        <figure>
          <img :src="bmw4" alt="BMW G80 M3 rear angle" />
        </figure>
      </div>

      <ul class="spec-list">
        <li>3.0L twin-turbo inline-6 with high-output M performance tuning</li>
        <li>Balanced chassis engineering for street use and circuit capability</li>
        <li>Wide-track design language with premium aero and cooling architecture</li>
        <li>Digital-first cockpit optimized for precision driving and data visibility</li>
      </ul>
    </section>

    <section id="support" class="statement panel">
      <p class="index">01</p>
      <h2>
        support a
        <br />
        serious g80
        <br />
        project.
      </h2>
      <p>
        Contributions accelerate acquisition, compliance, insurance, and production of structured
        build documentation. The result is a transparent, professionally managed G80 program.
      </p>
      <ul class="donation-reasons">
        <li>Help achieve the BMW G80 goal at age 19 through disciplined milestone funding.</li>
        <li>Support a documented journey focused on financial responsibility and execution.</li>
        <li>Enable high-quality media production that tracks every stage of the build.</li>
        <li>Back a long-term automotive project built on consistency, not hype.</li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Archivo+Black&family=IBM+Plex+Mono:wght@400;500;700&display=swap');

:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  background: #d8d5cc;
  color: #151515;
  font-family: 'IBM Plex Mono', monospace;
}

.g80-editorial {
  width: min(1120px, 94vw);
  margin: 0 auto;
  background: #d8d5cc;
}

.panel {
  border-top: 1px solid rgba(24, 24, 24, 0.28);
  padding: clamp(1.2rem, 2.8vw, 2.3rem);
}

.intro {
  min-height: 52vh;
  display: grid;
  grid-template-rows: 1fr auto;
}

.intro-copy {
  margin: 0;
  max-width: 82ch;
  font-size: clamp(0.92rem, 1.25vw, 1.05rem);
  line-height: 1.45;
}

.intro-lower {
  display: flex;
  justify-content: space-between;
  align-items: end;
  gap: 2rem;
}

.mini-title {
  margin: 0 0 0.7rem;
  font-size: 0.8rem;
}

.action {
  display: inline-block;
  min-width: 172px;
  text-align: center;
  padding: 0.52rem 0.8rem;
  border: 2px solid #cc3f32;
  color: #cc3f32;
  text-decoration: none;
  font-weight: 700;
}

.quick-nav {
  min-width: 320px;
}

.quick-nav a {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  color: #151515;
  text-decoration: none;
  text-transform: uppercase;
  font-weight: 700;
  font-size: 0.79rem;
  letter-spacing: 0.05em;
  padding: 0.68rem 0;
  border-bottom: 1px solid rgba(21, 21, 21, 0.3);
}

.quick-nav span {
  color: #cc3f32;
  font-size: 1.25rem;
  line-height: 0.8;
}

.hero {
  position: relative;
  min-height: 68vh;
  overflow: hidden;
  isolation: isolate;
}

.hero img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: saturate(0.85) contrast(1.08);
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background:
    linear-gradient(130deg, rgba(167, 59, 42, 0.55) 0%, rgba(167, 59, 42, 0.2) 40%, rgba(167, 59, 42, 0.72) 100%),
    linear-gradient(180deg, rgba(17, 11, 10, 0.2) 0%, rgba(17, 11, 10, 0.7) 100%);
}

h1,
h2 {
  margin: 0;
  position: relative;
  z-index: 2;
  font-family: 'Archivo Black', sans-serif;
  letter-spacing: -0.02em;
  line-height: 0.88;
}

h1 {
  margin-top: 1rem;
  color: #f5eee5;
  font-size: clamp(2.3rem, 8.6vw, 7rem);
}

.hero-note {
  position: absolute;
  left: clamp(1.2rem, 2.8vw, 2.3rem);
  bottom: clamp(1.2rem, 2.8vw, 2.3rem);
  z-index: 2;
  margin: 0;
  max-width: 56ch;
  color: #f4ece1;
  font-size: 0.83rem;
  font-weight: 500;
}

.gallery-head {
  display: flex;
  justify-content: space-between;
  align-items: start;
  margin-bottom: 1rem;
}

.gallery-head h2,
.statement h2 {
  color: #c93b2e;
}

.gallery-head h2 {
  font-size: clamp(3rem, 10vw, 7rem);
}

.gallery-head p {
  margin: 0.45rem 0 0;
  font-size: 1.7rem;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 0.9rem;
}

.gallery-grid figure {
  margin: 0;
}

.gallery-grid .wide {
  grid-column: span 2;
}

.gallery-grid img {
  width: 100%;
  height: 280px;
  object-fit: cover;
  filter: saturate(0.9) contrast(1.05);
}

.gallery-grid .wide img {
  height: 360px;
}

.spec-list {
  margin: 1rem 0 0;
  padding-left: 1.1rem;
  line-height: 1.6;
  font-size: 0.92rem;
}

.statement {
  min-height: 44vh;
}

.index {
  margin: 0;
  font-size: 1.9rem;
}

.statement h2 {
  margin-top: 1rem;
  font-size: clamp(2.2rem, 8vw, 5.5rem);
}

.statement p {
  margin: 1rem 0 0;
  max-width: 56ch;
}

.donation-reasons {
  margin: 1rem 0 0;
  padding-left: 1.1rem;
  max-width: 70ch;
  line-height: 1.65;
  font-size: 0.9rem;
}

@media (max-width: 900px) {
  .intro-lower {
    align-items: stretch;
    flex-direction: column;
  }

  .quick-nav {
    min-width: 0;
  }

  .gallery-grid {
    grid-template-columns: 1fr;
  }

  .gallery-grid .wide {
    grid-column: auto;
  }

  .gallery-grid img,
  .gallery-grid .wide img {
    height: 240px;
  }
}

@media (max-width: 640px) {
  .g80-editorial {
    width: 100%;
  }

  .hero-note {
    font-size: 0.76rem;
  }
}
</style>
