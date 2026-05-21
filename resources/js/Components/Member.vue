<template>
  <div class="members-page">

    <div class="grid-bg main-section">

      <div class="title-trigger-box" ref="titleRef" :class="{ 'is-revealed': titleIsVisible }">
        <div class="title-block">
          <div id="members" class="word-wrapper">
            <span class="word-split title-our">OUR</span>
          </div>
          <div class="title-members-wrap">
            <span class="title-members-highlight">MEMBERS.</span>
          </div>
        </div>
      </div>

      <div class="grid-area">

        <button
          class="pixel-btn pixel-btn--left"
          @click="prevPage"
          :disabled="currentPage === 0"
          aria-label="Previous page"
        >
          <svg viewBox="0 0 32 32" fill="none">
            <rect x="0"  y="0"  width="32" height="32" rx="6" fill="#ffff00" stroke="#000" stroke-width="3"/>
            <rect x="3"  y="3"  width="26" height="26" rx="3" fill="#ffff00"/>
            <rect x="18" y="8"  width="4" height="4" fill="#111"/>
            <rect x="14" y="12" width="4" height="4" fill="#111"/>
            <rect x="10" y="16" width="4" height="4" fill="#111"/>
            <rect x="14" y="20" width="4" height="4" fill="#111"/>
            <rect x="18" y="24" width="4" height="4" fill="#111"/>
            <rect x="18" y="12" width="4" height="8" fill="#111"/>
          </svg>
        </button>

        <div class="members-grid">
          <Transition :name="slideDir === 'left' ? 'page-slide-left' : 'page-slide-right'">
            <div class="grid-inner" :key="currentPage">
              <div
                v-for="(member, index) in currentPageMembers"
                :key="member.id"
                class="member-card"
                :style="{ '--card-idx': index }"
                @mouseenter="member.hovered = true"
                @mouseleave="member.hovered = false"
              >
                <div class="avatar-box" :class="{ 'avatar-box--hovered': member.hovered }">
                  <img
                    v-if="member.image"
                    :src="member.image"
                    :alt="member.name"
                    class="avatar-img"
                  />
                  <svg
                    v-else
                    class="avatar-placeholder"
                    viewBox="0 0 80 80"
                    fill="none"
                    xmlns="http://www.w3.org/2000/svg"
                  >
                    <circle cx="40" cy="28" r="18" fill="#a3a3a3"/>
                    <ellipse cx="40" cy="70" rx="28" ry="18" fill="#a3a3a3"/>
                  </svg>
                  
                  <div class="card-border-brutal"></div>
                </div>

                <div class="member-info-box">
                  <p class="member-name">{{ member.name }}</p>
                  <p v-if="member.role" class="member-role">{{ member.role }}</p>
                </div>
              </div>
            </div>
          </Transition>
        </div>

        <button
          class="pixel-btn pixel-btn--right"
          @click="nextPage"
          :disabled="currentPage >= totalPages - 1"
          aria-label="Next page"
        >
          <svg viewBox="0 0 32 32" fill="none">
            <rect x="0"  y="0"  width="32" height="32" rx="6" fill="#ffff00" stroke="#000" stroke-width="3"/>
            <rect x="3"  y="3"  width="26" height="26" rx="3" fill="#ffff00"/>
            <rect x="10" y="8"  width="4" height="4" fill="#111"/>
            <rect x="14" y="12" width="4" height="4" fill="#111"/>
            <rect x="18" y="16" width="4" height="4" fill="#111"/>
            <rect x="14" y="20" width="4" height="4" fill="#111"/>
            <rect x="10" y="24" width="4" height="4" fill="#111"/>
            <rect x="10" y="12" width="4" height="8" fill="#111"/>
          </svg>
        </button>

      </div>

      <div class="dot-row anim-dots">
        <button
          v-for="n in totalPages"
          :key="n"
          class="dot"
          :class="{ 'dot--active': currentPage === n - 1 }"
          @click="goToPage(n - 1)"
          :aria-label="`Page ${n}`"
        >
          <span class="dot-inner-number" v-if="currentPage === n - 1">{{ n }}</span>
        </button>
      </div>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, reactive, onMounted, onUnmounted } from 'vue'

const allMembers = reactive([
  { id:  1, name: 'LOREM IPSUM', role: 'Founder',      image: '', hovered: false },
  { id:  2, name: 'LOREM IPSUM', role: 'Co-Founder',    image: '', hovered: false },
  { id:  3, name: 'LOREM IPSUM', role: 'Designer',      image: '', hovered: false },
  { id:  4, name: 'LOREM IPSUM', role: 'Developer',     image: '', hovered: false },
  { id:  5, name: 'LOREM IPSUM', role: 'Photographer',  image: '', hovered: false },
  { id:  6, name: 'LOREM IPSUM', role: 'Videographer',  image: '', hovered: false },
  { id:  7, name: 'LOREM IPSUM', role: 'Writer',        image: '', hovered: false },
  { id:  8, name: 'LOREM IPSUM', role: 'Social Media',  image: '', hovered: false },
  { id:  9, name: 'LOREM IPSUM', role: 'Editor',        image: '', hovered: false },
  { id: 10, name: 'LOREM IPSUM', role: 'Manager',       image: '', hovered: false },
  { id: 11, name: 'LOREM IPSUM', role: 'Illustrator',    image: '', hovered: false },
  { id: 12, name: 'LOREM IPSUM', role: 'Copywriter',    image: '', hovered: false },
])

const itemsPerPage = ref(8) 
const currentPage  = ref(0)
const slideDir     = ref('left')
const isAnimating  = ref(false)

const titleRef = ref(null)
const titleIsVisible = ref(false)
let observer = null

// Kalkulasi halaman dinamis berdasarkan kapasitas per media layar
const totalPages = computed(() => Math.ceil(allMembers.length / itemsPerPage.value))

const currentPageMembers = computed(() => {
  const start = currentPage.value * itemsPerPage.value
  return allMembers.slice(start, start + itemsPerPage.value)
})

// Logika Breakpoint Akurat 3 Kondisi (Desktop, Tablet, Mobile)
function handleBreakpoint() {
  const width = window.innerWidth

  if (width <= 580) {
    itemsPerPage.value = 4 // Mobile: Grid 2x2 (4 item) -> Lega, proporsional, pas di layar HP
  } else if (width <= 992) {
    itemsPerPage.value = 6 // Tablet: Grid 3x2 (6 item) -> Tidak menggantung, formasi penuh!
  } else {
    itemsPerPage.value = 8 // Desktop: Grid 4x2 (8 item)
  }

  // Antisipasi index keluar jalur saat ukuran layar diubah paksa
  if (currentPage.value >= totalPages.value) {
    currentPage.value = Math.max(0, totalPages.value - 1)
  }
}

function prevPage() {
  if (currentPage.value <= 0 || isAnimating.value) return
  isAnimating.value = true
  slideDir.value    = 'right'
  currentPage.value--
  setTimeout(() => { isAnimating.value = false }, 480)
}

function nextPage() {
  if (currentPage.value >= totalPages.value - 1 || isAnimating.value) return
  isAnimating.value = true
  slideDir.value    = 'left'
  currentPage.value++
  setTimeout(() => { isAnimating.value = false }, 480)
}

function goToPage(n) {
  if (n === currentPage.value || isAnimating.value) return
  isAnimating.value = true
  slideDir.value    = n > currentPage.value ? 'left' : 'right'
  currentPage.value = n
  setTimeout(() => { isAnimating.value = false }, 480)
}

onMounted(() => {
  handleBreakpoint()
  window.addEventListener('resize', handleBreakpoint)

  observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      titleIsVisible.value = entry.isIntersecting
    })
  }, { threshold: 0.15 })

  if (titleRef.value) observer.observe(titleRef.value)
})

onUnmounted(() => {
  if (observer && titleRef.value) observer.unobserve(titleRef.value)
  window.removeEventListener('resize', handleBreakpoint)
})
</script>

<style scoped>
::selection {
  background-color: #4db8e8;
  color: #ffffff;
}

/* =============================================
   PAGE SHELL & CONTAINER
   ============================================= */
.members-page {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  overflow-x: hidden;
}

.grid-bg {
  background-color: #ffffff;
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.08) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 0, 0, 0.08) 1px, transparent 1px);
  background-size: 45px 45px;
}

.main-section {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: clamp(3rem, 7vw, 6rem) clamp(1rem, 4vw, 4rem) clamp(2.5rem, 5vw, 4.5rem);
  gap: clamp(2rem, 4vw, 3.5rem);
}

/* =============================================
   ANIMATED TITLE BLOCK
   ============================================= */
.title-trigger-box {
  width: 100%;
  max-width: 800px;
  perspective: 1000px;
}

.title-block {
  display: flex;
  flex-direction: column;
  align-items: center;
  line-height: 0.9;
  gap: 0.2rem;
}

.word-wrapper {
  display: block;
  overflow: hidden;
  padding: 0.1rem 0.5rem;
}

.word-split {
  display: block;
  transform: translateY(115%) rotateX(-30deg);
  opacity: 0;
  transition: transform 0.75s cubic-bezier(0.175, 0.885, 0.32, 1.275), opacity 0.5s ease;
}

.title-our {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(3rem, 8vw, 6.5rem);
  font-weight: 900;
  color: #111;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  text-shadow: 4px 4px 0px rgba(0,0,0,0.1);
}

.title-members-wrap {
  transform: scale(0) rotate(15deg);
  opacity: 0;
  transform-origin: center center;
  transition: transform 0.85s cubic-bezier(0.175, 0.885, 0.32, 1.35) 0.2s, opacity 0.6s ease 0.2s;
}

.title-members-highlight {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(3.5rem, 9.5vw, 8rem);
  font-weight: 900;
  color: #111;
  letter-spacing: 0.03em;
  text-transform: uppercase;
  background-color: #4db8e8;
  padding: 0.05em 0.25em;
  display: inline-block;
  border: 5px solid #000000;
  box-shadow: 8px 8px 0px #000000;
}

.is-revealed .word-split {
  transform: translateY(0) rotateX(0deg);
  opacity: 1;
}

.is-revealed .title-members-wrap {
  transform: scale(1) rotate(-3.5deg);
  opacity: 1;
}

/* =============================================
   GRID INTERACTION STRUCTURE
   ============================================= */
.grid-area {
  width: 100%;
  max-width: 1300px;
  display: flex;
  align-items: center;
  gap: clamp(0.75rem, 2.5vw, 2rem);
}

/* Base Desktop Grid Setup */
.members-grid {
  flex: 1;
  position: relative;
  overflow: hidden;
  min-height: clamp(380px, 46vw, 620px); 
}

.grid-inner {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-template-rows: repeat(2, auto);
  gap: clamp(1rem, 2.5vw, 2rem);
  padding: 0.5rem;
  position: absolute;
  inset: 0;
  align-content: start;
}

.grid-inner .member-card {
  animation: brutalPopIn 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) both;
  animation-delay: calc(var(--card-idx) * 0.045s);
}

@keyframes brutalPopIn {
  from { opacity: 0; transform: translateY(30px) scale(0.9); }
  to   { opacity: 1; transform: translateY(0) scale(1); }
}

/* =============================================
   MEMBER CARD ELEMENTS
   ============================================= */
.member-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  width: 100%;
  min-width: 0;
}

.avatar-box {
  width: 100%;
  aspect-ratio: 1 / 0.92;
  background: #eaeaea;
  border-radius: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  position: relative;
  border: 4px solid #000000;
  box-shadow: 6px 6px 0px #000000;
  transition: transform 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275), 
              box-shadow 0.25s cubic-bezier(0.175, 0.885, 0.32, 1.275),
              background-color 0.25s ease;
}

.avatar-box::after {
  content: '';
  position: absolute;
  top: 0;
  left: -150%;
  width: 40%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.5), transparent);
  transform: skewX(-20deg);
  pointer-events: none;
}

.avatar-box--hovered {
  background: #fdfdfd;
  transform: translate(-4px, -4px);
  box-shadow: 10px 10px 0px #000000;
}

.avatar-box--hovered::after {
  left: 150%;
  transition: left 0.55s ease-in-out;
}

.card-border-brutal {
  position: absolute;
  inset: -1px;
  border: 2px solid #000;
  pointer-events: none;
  border-radius: 0.5rem;
}

.avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.avatar-placeholder {
  width: 50%;
  height: 50%;
  transition: transform 0.3s ease;
}
.avatar-box--hovered .avatar-placeholder {
  transform: scale(1.08) translateY(-2px);
}

.member-info-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.1rem;
  width: 100%;
  min-width: 0;
  padding: 0 0.2rem;
}

.member-name {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.9rem, 1.8vw, 1.4rem);
  font-weight: 900;
  color: #111;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  text-align: center;
  line-height: 1.1;
  transition: color 0.2s ease;
  width: 100%;
  white-space: normal;
  overflow-wrap: break-word;
  word-wrap: break-word;
  word-break: break-word;
  hyphens: auto;
}
.member-card:hover .member-name {
  color: #4db8e8;
}

.member-role {
  font-family: 'New Amsterdam', sans-serif;
  font-size: clamp(0.7rem, 1.3vw, 1rem);
  font-weight: 700;
  color: #999;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  text-align: center;
  width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

/* =============================================
   PAGE SLIDE TRANSITIONS (ANIMATION CORE)
   ============================================= */
.page-slide-left-enter-active,
.page-slide-left-leave-active,
.page-slide-right-enter-active,
.page-slide-right-leave-active {
  transition: transform 0.5s cubic-bezier(0.4, 0, 0.2, 1),
              opacity 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}

.page-slide-left-enter-active  { z-index: 2; }
.page-slide-left-leave-active  { z-index: 1; }
.page-slide-left-enter-from    { transform: translateX(100%); opacity: 0; }
.page-slide-left-enter-to      { transform: translateX(0);    opacity: 1; }
.page-slide-left-leave-from    { transform: translateX(0);    opacity: 1; }
.page-slide-left-leave-to      { transform: scale(0.95) translateX(-20%); opacity: 0; }

.page-slide-right-enter-active { z-index: 2; }
.page-slide-right-leave-active { z-index: 1; }
.page-slide-right-enter-from   { transform: translateX(-100%); opacity: 0; }
.page-slide-right-enter-to     { transform: translateX(0);     opacity: 1; }
.page-slide-right-leave-from   { transform: translateX(0);     opacity: 1; }
.page-slide-right-leave-to     { transform: scale(0.95) translateX(20%); opacity: 0; }

/* =============================================
   NAVIGATION PIXEL BUTTONS & DOTS
   ============================================= */
.pixel-btn {
  flex-shrink: 0;
  width: clamp(46px, 6vw, 76px);
  height: clamp(46px, 6vw, 76px);
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  transition: opacity 0.2s ease;
}
.pixel-btn svg { 
  width: 100%; 
  height: 100%; 
  filter: drop-shadow(4px 4px 0px #000);
  transition: transform 0.1s ease, filter 0.1s ease;
}
.pixel-btn:hover svg { transform: scale(1.1); filter: drop-shadow(6px 6px 0px #000); }
.pixel-btn:active svg { transform: scale(0.9); filter: drop-shadow(0px 0px 0px #000); }
.pixel-btn:disabled { opacity: 0.15; cursor: default; pointer-events: none; }

.dot-row { display: flex; gap: 0.8rem; align-items: center; justify-content: center; }
.dot {
  width: 18px;
  height: 18px;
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
.dot--active { background: #ffff00; width: 36px; transform: translate(-2px, -2px); box-shadow: 5px 5px 0px #000000; }
.dot-inner-number { font-family: 'New Amsterdam', sans-serif; font-size: 0.8rem; font-weight: 900; color: #000; }

@keyframes brutalFadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
.anim-dots { animation: brutalFadeUp 0.6s 0.4s ease both; }

/* =============================================
   RESPONSIVE — TABLET BREAKPOINT FIXED (≤ 992px)
   ============================================= */
@media (max-width: 992px) {
  .members-grid { 
    min-height: auto; 
    height: auto;
    align-self: center;
    overflow: visible; 
  }

  .grid-inner { 
    position: relative; /* Izinkan pendorongan tinggi pembungkus induk secara asinkron */
    grid-template-columns: repeat(3, 1fr); 
    grid-template-rows: repeat(2, auto); /* Formasi grid dikunci rapat 3x2 */
    gap: clamp(1.2rem, 3vw, 1.8rem);
  }

  .page-slide-left-leave-active,
  .page-slide-right-leave-active {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
  }
}

/* =============================================
   RESPONSIVE — MOBILE BREAKPOINT FIXED (≤ 580px)
   ============================================= */
@media (max-width: 580px) {
  .grid-area { position: relative; gap: 0.5rem; }

  .members-grid {
    position: relative; 
    overflow: visible;
    min-height: auto; 
    width: 100%;
  }

  .grid-inner {
    position: relative;
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: repeat(2, auto); /* Formasi grid dikunci rapat 2x2 */
    gap: 1.25rem 0.85rem;
    padding: 0.25rem;
  }
  
  .page-slide-left-leave-active,
  .page-slide-right-leave-active {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
  }

  .pixel-btn { width: 42px; height: 42px; z-index: 10; position: relative; }
  .pixel-btn svg { filter: drop-shadow(2px 2px 0px #000); }
  .title-members-highlight { border-width: 4px; box-shadow: 5px 5px 0px #000; }
}

/* =============================================
   SPECIAL MOBILE COMPACT OVERRIDES (≤ 420px)
   ============================================= */
@media (max-width: 420px) {
  .main-section { padding: 2rem 0.25rem 2rem; gap: 1.5rem; }
  .grid-inner { gap: 1.1rem 0.65rem; }
  .member-name { font-size: 0.95rem; line-height: 1.1; }
  .member-role { font-size: 0.75rem; }
  .avatar-box { border-width: 3.5px; box-shadow: 4px 4px 0px #000000; }
}
</style>