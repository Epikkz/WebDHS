<template>
  <div class="portfolio-page">

    <div class="pixel-top" aria-hidden="true">
      <svg class="pixel-wave-top" xmlns="http://www.w3.org/2000/svg"
           viewBox="0 0 1440 120" preserveAspectRatio="none">
        <rect x="0" y="0" width="1440" height="120" fill="#4db8e8"/>
        <rect x="32"   y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="80"   y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="160"  y="0" width="32" height="16" fill="#ffffff"/>
        <rect x="224"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="288"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="368"  y="0" width="32" height="16" fill="#ffffff"/>
        <rect x="448"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="528"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="608"  y="0" width="32" height="16" fill="#ffffff"/>
        <rect x="672"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="752"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="832"  y="0" width="32" height="16" fill="#ffffff"/>
        <rect x="912"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="992"  y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="1072" y="0" width="32" height="16" fill="#ffffff"/>
        <rect x="1152" y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="1232" y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="1312" y="0" width="32" height="16" fill="#ffffff"/>
        <rect x="1392" y="0" width="16" height="16" fill="#ffffff"/>
        <rect x="0"    y="16" width="32"  height="16" fill="#ffffff"/>
        <rect x="48"   y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="112"  y="16" width="64"  height="16" fill="#ffffff"/>
        <rect x="192"  y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="256"  y="16" width="32"  height="16" fill="#ffffff"/>
        <rect x="320"  y="16" width="64"  height="16" fill="#ffffff"/>
        <rect x="400"  y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="464"  y="16" width="80"  height="16" fill="#ffffff"/>
        <rect x="560"  y="16" width="64"  height="16" fill="#ffffff"/>
        <rect x="640"  y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="704"  y="16" width="64"  height="16" fill="#ffffff"/>
        <rect x="784"  y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="848"  y="16" width="80"  height="16" fill="#ffffff"/>
        <rect x="944"  y="16" width="64"  height="16" fill="#ffffff"/>
        <rect x="1024" y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="1088" y="16" width="80"  height="16" fill="#ffffff"/>
        <rect x="1184" y="16" width="64"  height="16" fill="#ffffff"/>
        <rect x="1264" y="16" width="48"  height="16" fill="#ffffff"/>
        <rect x="1344" y="16" width="80"  height="16" fill="#ffffff"/>
        <rect x="0"    y="32" width="144" height="16" fill="#ffffff"/>
        <rect x="160"  y="32" width="96"  height="16" fill="#ffffff"/>
        <rect x="272"  y="32" width="112" height="16" fill="#ffffff"/>
        <rect x="400"  y="32" width="128" height="16" fill="#ffffff"/>
        <rect x="544"  y="32" width="96"  height="16" fill="#ffffff"/>
        <rect x="656"  y="32" width="112" height="16" fill="#ffffff"/>
        <rect x="784"  y="32" width="128" height="16" fill="#ffffff"/>
        <rect x="928"  y="32" width="96"  height="16" fill="#ffffff"/>
        <rect x="1040" y="32" width="112" height="16" fill="#ffffff"/>
        <rect x="1168" y="32" width="128" height="16" fill="#ffffff"/>
        <rect x="1312" y="32" width="128" height="16" fill="#ffffff"/>
      </svg>
    </div>

    <div class="blue-section">

      <div id="portfolio" class="title-trigger-box" ref="titleRef" :class="{ 'is-revealed': titleIsVisible }">
        <h1 class="portfolio-title">
          <span class="word-wrapper"><span class="word-split text-white">PORTFOLIO</span></span>
          <span class="word-wrapper"><span class="word-split text-yellow">PROJECTS.</span></span>
        </h1>
      </div>

      <div class="carousel-stage">

        <div class="floating-tags tag-1">CREATIVE LAB</div>
        <div class="floating-tags tag-2">GACORR CIKK RAWR</div>
        <div class="floating-tags tag-3">CODE SHREDDER</div>

        <div class="side-panel side-panel--left" @click="prev">
          <div class="side-card side-card--left">
            <Transition :name="slideDir === 'left' ? 'slide-side-left' : 'slide-side-right'">
              <img
                :key="prevItem.image"
                :src="prevItem.image"
                :alt="prevItem.title"
                class="card-img card-img--abs"
              />
            </Transition>
            <div class="card-border-brutal"></div>
          </div>
          <button class="pixel-btn pixel-btn--left" @click.stop="prev" aria-label="Previous">
            <svg viewBox="0 0 32 32" fill="none">
              <rect x="0"  y="0"  width="32" height="32" rx="6" fill="#ffff00" stroke="#000" stroke-width="3"/>
              <rect x="3"  y="3"  width="26" height="26" rx="3" fill="#ffff00"/>
              <rect x="18" y="8"  width="4"  height="4"  fill="#111"/>
              <rect x="14" y="12" width="4"  height="4"  fill="#111"/>
              <rect x="10" y="16" width="4"  height="4"  fill="#111"/>
              <rect x="14" y="20" width="4"  height="4"  fill="#111"/>
              <rect x="18" y="24" width="4"  height="4"  fill="#111"/>
              <rect x="18" y="12" width="4"  height="8"  fill="#111"/>
            </svg>
          </button>
        </div>

        <div
          class="center-card"
          :class="{ 'is-hovered': isHovered || showMobileOverlay }"
          @mouseenter="isHovered = true"
          @mouseleave="isHovered = false"
          @click="toggleOverlay"
        >
          <Transition :name="slideDir === 'left' ? 'slide-left' : 'slide-right'">
            <img
              :key="currentItem.image"
              :src="currentItem.image"
              :alt="currentItem.title"
              class="card-img card-img--abs"
              :class="{ 'img-dimmed': isHovered || showMobileOverlay }"
            />
          </Transition>

          <div class="brutal-index-badge">NO. 0{{ current + 1 }}</div>

          <Transition name="slide-overlay">
            <div v-if="isHovered || showMobileOverlay" class="card-overlay">
              <div class="overlay-badge">LIVE MODULE</div>
              <h2 class="overlay-title">{{ currentItem.title }}</h2>
              <div class="brutal-divider"></div>
              <p  class="overlay-sub">{{ currentItem.subtitle }}</p>
            </div>
          </Transition>
        </div>

        <div class="side-panel side-panel--right" @click="next">
          <div class="side-card side-card--right">
            <Transition :name="slideDir === 'left' ? 'slide-side-left' : 'slide-side-right'">
              <img
                :key="nextItem.image"
                :src="nextItem.image"
                :alt="nextItem.title"
                class="card-img card-img--abs"
              />
            </Transition>
            <div class="card-border-brutal"></div>
          </div>
          <button class="pixel-btn pixel-btn--right" @click.stop="next" aria-label="Next">
            <svg viewBox="0 0 32 32" fill="none">
              <rect x="0"  y="0"  width="32" height="32" rx="6" fill="#ffff00" stroke="#000" stroke-width="3"/>
              <rect x="3"  y="3"  width="26" height="26" rx="3" fill="#ffff00"/>
              <rect x="10" y="8"  width="4"  height="4"  fill="#111"/>
              <rect x="14" y="12" width="4"  height="4"  fill="#111"/>
              <rect x="18" y="16" width="4"  height="4"  fill="#111"/>
              <rect x="14" y="20" width="4"  height="4"  fill="#111"/>
              <rect x="10" y="24" width="4"  height="4"  fill="#111"/>
              <rect x="10" y="12" width="4"  height="8"  fill="#111"/>
            </svg>
          </button>
        </div>

      </div><div class="dot-row anim-2">
        <button
          v-for="(item, i) in projects"
          :key="i"
          class="dot"
          :class="{ 'dot--active': i === current }"
          @click="goTo(i)"
          :aria-label="`Go to project ${i + 1}`"
        >
          <span class="dot-inner-number" v-if="i === current">{{ i + 1 }}</span>
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const projects = [
  { title: 'PROJECT ALPHA',   subtitle: 'Branding & Visual Identity',  image: '/assets/MYKISAH.jpg'   },
  { title: 'PROJECT BETA',    subtitle: 'Web Design & Development',    image: '/assets/MYKISAH2.jpg'  },
  { title: 'PROJECT GAMMA',   subtitle: 'Social Media Campaign',        image: '/assets/MEME.jpg'      },
  { title: 'PROJECT DELTA',   subtitle: 'Photography & Editing',       image: '/assets/MEME2.jpg'     },
  { title: 'PROJECT EPSILON', subtitle: 'Motion Graphics',              image: '/assets/NGAKAK.jpg'    },
]

const current           = ref(0)
const isHovered         = ref(false)
const showMobileOverlay = ref(false) // State penanda aktif sentuhan/klik
const slideDir          = ref('left')
const isAnimating       = ref(false)
const total             = projects.length

// Scroll reveal control
const titleRef = ref(null)
const titleIsVisible = ref(false)
let observer = null

const currentItem = computed(() => projects[current.value])
const prevItem    = computed(() => projects[(current.value - 1 + total) % total])
const nextItem    = computed(() => projects[(current.value + 1) % total])

// Fungsi toggle deskripsi saat gambar diklik/ditap
function toggleOverlay() {
  showMobileOverlay.value = !showMobileOverlay.value
}

function prev() {
  if (isAnimating.value) return
  isAnimating.value = true
  isHovered.value   = false
  showMobileOverlay.value = false // Sembunyikan deskripsi otomatis saat ganti slide
  slideDir.value    = 'right'
  current.value     = (current.value - 1 + total) % total
  setTimeout(() => { isAnimating.value = false }, 550)
}

function next() {
  if (isAnimating.value) return
  isAnimating.value = true
  isHovered.value   = false
  showMobileOverlay.value = false // Sembunyikan deskripsi otomatis saat ganti slide
  slideDir.value    = 'left'
  current.value     = (current.value + 1) % total
  setTimeout(() => { isAnimating.value = false }, 550)
}

function goTo(i) {
  if (i === current.value || isAnimating.value) return
  isAnimating.value = true
  isHovered.value   = false
  showMobileOverlay.value = false // Sembunyikan deskripsi otomatis saat ganti slide
  slideDir.value    = i > current.value ? 'left' : 'right'
  current.value     = i
  setTimeout(() => { isAnimating.value = false }, 550)
}

onMounted(() => {
  // IntersectionObserver untuk memicu animasi teks waktu scroll masuk layar
  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        titleIsVisible.value = true
      } else {
        titleIsVisible.value = false // Reset animasi jika di-scroll menjauh
      }
    })
  }, { threshold: 0.2 })

  if (titleRef.value) observer.observe(titleRef.value)
})

onUnmounted(() => {
  if (observer && titleRef.value) observer.unobserve(titleRef.value)
})
</script>

<style scoped>
/* Custom Selection */
::selection {
  background-color: #ffff00;
  color: #000000;
}

/* =============================================
   PAGE SHELL
   ============================================= */
.portfolio-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  overflow-x: hidden;
}

/* =============================================
   PIXEL WAVE TOP
   ============================================= */
.pixel-top {
  line-height: 0;
  margin-bottom: -2px;
  background: #ffffff;
}
.pixel-wave-top {
  display: block;
  width: 100%;
  height: clamp(48px, 6vw, 80px);
}

/* =============================================
   BLUE SECTION (INDUSTRIAL GEOMETRIC GRID)
   ============================================= */
.blue-section {
  flex: 1;
  background-color: #4db8e8;
  background-image: 
    linear-gradient(rgba(0,0,0,0.15) 2px, transparent 2px),
    linear-gradient(90deg, rgba(0,0,0,0.15) 2px, transparent 2px);
  background-size: 50px 50px;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: clamp(2.5rem, 6vw, 5rem) 0 clamp(2rem, 5vw, 4rem);
  gap: clamp(2rem, 4vw, 3.5rem);
  position: relative;
}

/* =============================================
   ✨ SCROLL REVEAL TITLE (SPEKTAKULER)
   ============================================= */
.title-trigger-box {
  width: 100%;
  max-width: 1000px;
  perspective: 1000px;
}

.portfolio-title {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(3rem, 9vw, 7.5rem);
  font-weight: 900;
  text-align: center;
  line-height: 0.95;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.word-wrapper {
  display: block;
  overflow: hidden;
  padding: 0.2rem 0.6rem;
}

.word-split {
  display: block;
  transform: translateY(110%) rotateX(-40deg);
  transform-origin: top center;
  opacity: 0;
  transition: transform 0.8s cubic-bezier(0.175, 0.885, 0.32, 1.275), 
              opacity 0.6s ease;
  text-shadow: 5px 5px 0px #000000;
}

.text-black { color: #111111; }
.text-yellow { color: #ffff00; }

/* Triggered State via JavaScript Scroll */
.is-revealed .word-split {
  transform: translateY(0) rotateX(0deg);
  opacity: 1;
}
.is-revealed .word-wrapper:nth-child(2) .word-split {
  transition-delay: 0.15s;
}

/* =============================================
   BRUTAL FLOATING TAGS (GANTI MARQUEE)
   ============================================= */
.floating-tags {
  position: absolute;
  background-color: #ffffff;
  color: #000;
  border: 4px solid #000;
  box-shadow: 4px 4px 0px #000;
  padding: 0.4rem 1rem;
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.9rem, 1.8vw, 1.3rem);
  font-weight: 900;
  letter-spacing: 0.05em;
  pointer-events: none;
  z-index: 5;
  display: inline-block;
}
.tag-1 { top: 12%; left: 4%; transform: rotate(-6deg); background-color: #ffff00;}
.tag-2 { bottom: 15%; left: 3%; transform: rotate(8deg); }
.tag-3 { top: 40%; right: 4%; transform: rotate(-10deg); background-color: #c026d3; color: #fff;}

/* =============================================
   CAROUSEL STAGE
   ============================================= */
.carousel-stage {
  width: 100%;
  max-width: 1400px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 clamp(1rem, 3vw, 3rem);
  position: relative;
}

/* =============================================
   SIDE PANELS
   ============================================= */
.side-panel {
  flex: 0 0 clamp(110px, 16vw, 260px);
  position: relative;
  display: flex;
  align-items: center;
  cursor: pointer;
  height: clamp(220px, 34vw, 460px);
}
.side-panel--left  { justify-content: flex-start; }
.side-panel--right { justify-content: flex-end; }

.side-card {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: visible;
  background: #000;
  border: 4px solid #000;
  transition: transform 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
}

.card-border-brutal {
  position: absolute;
  inset: -4px;
  border: 4px solid #000;
  pointer-events: none;
  z-index: 4;
}

.side-card--left {
  border-radius: 0.5rem;
  transform: perspective(800px) rotateY(24deg) scale(0.9);
  transform-origin: right center;
  box-shadow: -6px 6px 0px #000;
}
.side-card--right {
  border-radius: 0.5rem;
  transform: perspective(800px) rotateY(-24deg) scale(0.9);
  transform-origin: left center;
  box-shadow: 6px 6px 0px #000;
}

.side-panel:hover .side-card--left {
  transform: perspective(800px) rotateY(14deg) scale(0.94) translate(-4px);
}
.side-panel:hover .side-card--right {
  transform: perspective(800px) rotateY(-14deg) scale(0.94) translate(4px);
}

/* =============================================
   CENTER CARD (NEO-BRUTAL ELONGATED)
   ============================================= */
.center-card {
  flex: 0 0 clamp(290px, 52vw, 740px);
  height: clamp(200px, 32vw, 440px);
  border: 5px solid #000000;
  border-radius: 1rem;
  overflow: hidden;
  position: relative;
  cursor: pointer;
  background: #111;
  box-shadow: 12px 12px 0px #000000;
  z-index: 10;
  transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275), 
              box-shadow 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

/* Chrome/Glint Reflective Hover Shine effect */
.center-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -150%;
  width: 50%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.45), transparent);
  transform: skewX(-25deg);
  pointer-events: none;
  z-index: 8;
}

.center-card:hover {
  transform: translate(-4px, -4px);
  box-shadow: 16px 16px 0px #000000;
}

.center-card:hover::before {
  left: 150%;
  transition: left 0.7s ease-in-out;
}

.center-card:active {
  transform: translate(8px, 8px);
  box-shadow: 0px 0px 0px #000000;
}

/* Index Badge inside Main Card */
.brutal-index-badge {
  position: absolute;
  top: 1rem;
  left: 1rem;
  background: #ffff00;
  color: #000;
  border: 3px solid #000;
  font-family: 'New Amsterdam', sans-serif;
  font-weight: 900;
  padding: 0.2rem 0.6rem;
  font-size: 1.1rem;
  z-index: 7;
  box-shadow: 3px 3px 0px #000;
}

/* =============================================
   CARD IMAGES
   ============================================= */
.card-img {
  object-fit: cover;
  display: block;
  transition: filter 0.4s ease;
}

.card-img--abs {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}

.img-dimmed { 
  filter: brightness(0.3) blur(2px) contrast(1.1); 
}

/* =============================================
   BRUTAL CARD OVERLAY
   ============================================= */
.card-overlay {
  position: absolute;
  inset: 0;
  z-index: 6;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  text-align: center;
  pointer-events: none;
}

.overlay-badge {
  background: #c026d3;
  color: white;
  border: 2px solid #000;
  font-family: 'New Amsterdam', sans-serif;
  padding: 0.1rem 0.7rem;
  font-size: 0.9rem;
  letter-spacing: 0.05em;
  margin-bottom: 0.8rem;
  box-shadow: 2px 2px 0px #000;
}

.overlay-title {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(1.8rem, 4.5vw, 4rem);
  font-weight: 900;
  color: #fff;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  line-height: 1;
  text-shadow: 3px 3px 0px #000;
}

.brutal-divider {
  width: 80px;
  height: 5px;
  background: #ffff00;
  border: 2px solid #000;
  margin: 0.8rem 0;
}

.overlay-sub {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.9rem, 2.2vw, 1.5rem);
  font-weight: 700;
  color: #ffff00;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  text-shadow: 2px 2px 0px #000;
}

/* =============================================
   HIGH-END SPRING CENTER TRANSITIONS
   ============================================= */
.slide-left-enter-active,
.slide-left-leave-active,
.slide-right-enter-active,
.slide-right-leave-active {
  transition: transform 0.55s cubic-bezier(0.68, -0.55, 0.265, 1.55),
              opacity 0.55s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.slide-left-enter-from  { transform: scale(0.85) translateX(100%); opacity: 0; }
.slide-left-enter-to    { transform: scale(1) translateX(0%); opacity: 1; }
.slide-left-leave-from  { transform: translateX(0%); z-index: 0; }
.slide-left-leave-to    { transform: scale(0.9) translateX(-40%); z-index: 0; opacity: 0; }

.slide-right-enter-from { transform: scale(0.85) translateX(-100%); opacity: 0; }
.slide-right-enter-to   { transform: scale(1) translateX(0%); opacity: 1; }
.slide-right-leave-from { transform: translateX(0%); z-index: 0; }
.slide-right-leave-to   { transform: scale(0.9) translateX(40%); z-index: 0; opacity: 0; }

.slide-left-enter-active  { z-index: 3; }
.slide-right-enter-active { z-index: 3; }
.slide-left-leave-active  { z-index: 1; }
.slide-right-leave-active { z-index: 1; }

/* SIDE CARD TRANSITIONS */
.slide-side-left-enter-active,
.slide-side-left-leave-active,
.slide-side-right-enter-active,
.slide-side-right-leave-active {
  transition: opacity 0.45s cubic-bezier(0.19, 1, 0.22, 1), 
              transform 0.45s cubic-bezier(0.19, 1, 0.22, 1);
}
.slide-side-left-enter-from  { opacity: 0; transform: scale(0.8) translateX(30px); }
.slide-side-left-leave-to    { opacity: 0; transform: scale(0.8) translateX(-30px); }
.slide-side-right-enter-from { opacity: 0; transform: scale(0.8) translateX(-30px); }
.slide-side-right-leave-to   { opacity: 0; transform: scale(0.8) translateX(30px); }

/* SLIDE OVERLAY UP ANIMATION ON HOVER/CLICK */
.slide-overlay-enter-active {
  transition: transform 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275), opacity 0.25s ease;
}
.slide-overlay-leave-active {
  transition: transform 0.2s ease, opacity 0.2s ease;
}
.slide-overlay-enter-from { transform: translateY(30px); opacity: 0; }
.slide-overlay-leave-to   { transform: translateY(-20px); opacity: 0; }

/* =============================================
   PIXEL ARROW BUTTONS (BOUNCING PHYSICALITY)
   ============================================= */
.pixel-btn {
  position: absolute;
  width: clamp(46px, 6vw, 76px);
  height: clamp(46px, 6vw, 76px);
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  z-index: 25;
}
.pixel-btn svg { 
  width: 100%; 
  height: 100%;
  filter: drop-shadow(3px 3px 0px #000);
  transition: filter 0.1s ease;
}

.pixel-btn--left  { left: -1rem; top: 50%; transform: translateY(-50%); }
.pixel-btn--right { right: -1rem; top: 50%; transform: translateY(-50%); }

.pixel-btn:hover svg {
  transform: scale(1.1);
  filter: drop-shadow(5px 5px 0px #000);
}
.pixel-btn:active svg {
  transform: scale(0.9);
  filter: drop-shadow(0px 0px 0px #000);
}

/* =============================================
   DOT INDICATORS (BRUTAL SQUARE DESIGN)
   ============================================= */
.dot-row {
  display: flex;
  gap: 0.8rem;
  align-items: center;
  justify-content: center;
}
.dot {
  width: 20px;
  height: 20px;
  background: #ffffff;
  border: 3px solid #000000;
  box-shadow: 3px 3px 0px #000000;
  cursor: pointer;
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}
.dot--active {
  background: #ffff00;
  width: 38px;
  transform: translate(-2px, -2px);
  box-shadow: 5px 5px 0px #000000;
}
.dot-inner-number {
  font-family: 'New Amsterdam', sans-serif;
  font-size: 0.85rem;
  font-weight: 900;
  color: #000;
}

/* =============================================
   RESPONSIVE DESIGN MODIFICATIONS
   ============================================= */
@media (max-width: 992px) {
  .floating-tags { display: none; }
}

@media (max-width: 768px) {
  .side-panel  { flex: 0 0 clamp(60px, 12vw, 120px); }
  .center-card { height: clamp(170px, 36vw, 320px); }
  .pixel-btn--left  { left: -0.4rem; }
  .pixel-btn--right { right: -0.4rem; }
}

@media (max-width: 480px) {
  .blue-section {
    background-size: 40px 40px;
    padding: 3rem 0 2.5rem;
  }
  .side-panel  { flex: 0 0 42px; }
  .center-card {
    flex: 0 0 clamp(230px, 68vw, 340px);
    height: clamp(150px, 44vw, 220px);
    border-width: 4px;
    box-shadow: 6px 6px 0px #000;
  }
  .side-card--left, .side-card--right {
    transform: none !important;
    border-width: 3px;
  }
  .pixel-btn { width: 38px; height: 38px; }
  .pixel-btn--left  { left: -0.2rem; }
  .pixel-btn--right { right: -0.2rem; }
  .portfolio-title { font-size: 2.5rem; }
  .word-split { text-shadow: 3px 3px 0px #000; }
  .pixel-wave-top  { height: 48px; }
  .brutal-index-badge { top: 0.5rem; left: 0.5rem; font-size: 0.8rem; padding: 0.1rem 0.4rem;}
}
</style>